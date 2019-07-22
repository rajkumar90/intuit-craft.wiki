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

b. **POLL**: Have a tool like cfg4j as part of the application which POLLS the datastore at specified intervals and binds changes to rule objects in the application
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
