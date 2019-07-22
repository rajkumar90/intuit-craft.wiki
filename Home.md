# CALCULATION AUDIT SERVICE
***
## API Contracts
Sample Request:
```
{
  "FirstName": "John",
  "LastName": "Smith",
  "T4Income": 40000,
  "T4TaxesPaid": 0,
  "RRSPContribution": 300000,
  "Input01": 100,
  "Input02": 200,
  "Input03": 350
}
```

Sample Success Response:
```
{
  "status": "OK" 
}
```

Sample Failure Response:
```
{
  "status": "ERROR",
  "failedValidations": [
    {
      "fieldName": "firstName",
      "errors": [
        {
          "errorCode": "ERR101",
          "errorDescription": "firstName should not be empty"
          "warningMessage": "Please ensure the first name is not blank"
        }
      ]
    },
    {
      "fieldName": "RRSPContribution",
      "errors": [
        {
          "errorCode": "ERR102",
          "errorDescription": "RRSPContribution cannot exceed 18% of T4Incom"
          "warningMessage": "Please double check RRSPContribution and T4Incom"
        }
      ]
    }
  ]
}
```

***
## HIGH LEVEL DESIGN
### SECTION 1: How application fetches rules

_1. Initial Approach -> Use Spring REST API validation_

**Pros:**
* Easy setup/coding due to the framework's capabilities | built-in annotations to check null, empty, length, datatype, etc

**Cons:** 
* Rules are defined as part of code/classes at compile time, and hard to change at run time
* Hard to implement cross-field validations (value of one field dependent on other) - This needs custom validator classes, which cannot be changed at runtime

_2. Use a datastore to store rules, so that they can be changed dynamically in real-time, without the need for any code change_

The following are some ways in which the validator service can fetch the rules:

a. **PULL**: PULL rules from datastore synchronously for every validate API call
(Pro: Strong consistency, the changes in rules will take effect from the next API call. Con: Higher latency since a DB lookup is done every time)

![](https://github.com/rajkumar90/intuit-craft/blob/master/Initial%20-%20Pull.png)

b. **POLL**: Have a tool like cfg4j as part of the application which polls the datastore at specified intervals and binds changes to rule objects in the application
(Pro: No need to perform DB lookup synchronously for every API call, hence much better latency. Cons: During the polling interval, the apps will not have updated rules from DB)

![](https://github.com/rajkumar90/intuit-craft/blob/master/Initial%20-%20Poll.png)

c. **PUSH**: Upon any modification to a rule, push changes from datastore to each instance of running application
(Pro: No need to perform DB lookup synchronously for every API call, hence much better latency. Also, the lag from DB to APP will be relatively lesser. Con: Relatively hard to implement - May need to introduce async message queue between db and app. Needs additional messaging infra)

**Preferred Approach: (b)**

### SECTION 2: Datastore
A key-value store can be used to solve for this use case. Should evaluate based Durability (on-disk vs. in memory)
_1. Redis_
**Pro:** Speed since it is in-memory

**Con:** Although redis can persist to disk, there are scenarios where writes can be lost

_2. Riak (a disk-based key-value store)_
**Pro**: Durable, writes will not be lost

**Con**: relatively slow, since it's disk based (But should not impact the latency of Validator API, since rule config is polled asysnchronously)

_3. Github itself can be used as a datastore (Github has APIs that lets you read files - we can specify rules in a json format and read via github API)_
Will explain the benefits in section 3

Preferred approach: (2) Disk-based key value store

### SECTION 3: How to maintain rules (create, modify, delete)
Question: Who will be modifying rules? Will this be the engieering team or business/product team?
_1. Expose CRUD APIs for reading, modifying rules persisted in REDIS/RIAK - The APIs can be consumed by a UI which can be used by an admin to change rules_
Pros: API can be made as robust as we need it (ability to toggle rules on and off, create, delete, etc)
Cons: Need to build a custom UI for easy modification of rules by a non-engineering person (who may not have access to APIs)

![](https://github.com/rajkumar90/intuit-craft/blob/master/With%20kv%20store.png)

_2. Use github to create, edit rules_
Pros: Built-in UI with which one can easily modify rules, easy to audit changes (commit history)
Cons: May not be extensible, and json rule configs/Github UI may be hard to understand for a non-engineering individual

![](https://github.com/rajkumar90/intuit-craft/blob/master/With%20github.png)


# Final Architecture

![](https://github.com/rajkumar90/intuit-craft/blob/master/Final%20Architecture.png)

***
## LOW LEVEL DESIGN
How rules are defined/stored, Rule class structure, How rules are bound to objects, and how rules are evaluated against input payload
The datastore(Riak/github) can store the all the rules defined in a single JSON document. A sample document may look like the following:
```
{
    "T4Incom": "gt 0 | Error Message | Warning Message",
    "Input2": "gt 100 AND lt 10 | Error Message | Warning Message"
}
```
This structure of this JSON is based on the structure of the Tax Calculation audit request payload. Multiple rules can be chained with AND/OR operators.
The sample payload shared in the requirements doc has a flat structure (no arrys or nested objects). It can be hierarchical as well, which means that the Rule Config json will also be hierarchical
Once the rule json is fetched from the datastore, the json tree needs to be parsed in order to prepare a map with the jsonPath of each attribute as key, and a Predicate object(which needs to be built from it's string representation in the json) as value
If the attribute name is kept as key, it will not work for cases where the same name appears at different levels in the json.
```
// key - jsonPath, value - predicate(s)
Map<String, RuleCondition> ruleRegistry;
```

Each attribute can have multiple rules - The Predicate object stored in the map comprises of all such rules tied together with 'and'/'or'/negation operators
The Predicate class in java.util.fuction has methods like 'and', 'or' which can be used to combine the many rules defined for the many attributes.

![](https://github.com/rajkumar90/intuit-craft/blob/master/Class%20Diagram.png)


The following is a very rough draft for the Predicate/Rule class:
```
abstract class AuditRule<T> extends java.util.function.Predicate<T> {
    // fieldName
    String attribute;

    // ==, >, < or 'eq', 'gt', 'lt', etc
    String operator;

    // expectedValue
    String expectedValue;

    String errorCode;

    String errorDescription;

    String warningMessage;

    @Overide
    Predicate and(Predicate<T> other);

    @Overide
    Predicate or(Predicate<T> other);
}
```

Once the tax Calculation audit API is called with a JSON string, it needs to be parsed with a Json parser like Jackson. 
For each attribute, use its jsonPath, fetch the rule/predicate from the map, and evaluate it against the actual value.

## Rule Fetcher Logic (Pseudocode):
```
1. Fetch the rule json from datastore
2. Parse the rule json with Jackson json parser
3. For each attribute in the root jsonNode: 
    a. get the json path 
    b. parse string representation of rule to Predicate object 
    c. store in map (rulesRegistry) with key: jsonPath :: value: Predicate
    d. For each child of current jsonNode, recursively call step #3
[Step 3.d can be implemented with a stack/queue instead of recursion]
```

## Rule Executor Logic (Pseudocode):
```
1. Get request json from API
2. Parse the rule json with Jackson json parser
3. For each attribute in the root JsonNode: 
    a. get the jsonPath 
    b. Fetch rule from the rules registry with the jsonPath as key
    c. Evaluate rule against the actual value in request json - In case of mismatch, stamp the error in the response payload
    d. For each child of current jsonNode, recursively call step #3
[Step 3.d can be implemented with a stack/queue instead of recursion]
```

## APIs:
For tax calculation audit:
```
POST /service/audit
```

CRUD APIs for Rules:
```
GET: /service/rules
GET: /service/rules/{ruleId}
POST: /service/rules
POST: /service/rules/{ruleId}
PUT: /service/rules
PUT: /service/rules/{ruleId}
DELETE: /service/rules
DELETE: /service/rules/{ruleId}
```

## STEPS to Productionize the Service
* Have multiple replicated nodes at the datastore layer
* Have multiple instances of the application server
* Have a load-balancer that routes incoming requests to the underlying application server instances
* Implement authentication with JWT so that only subscribed/authenticated users can invoke the API
* Have proper logging, monitoring, alerting, dashboards set up