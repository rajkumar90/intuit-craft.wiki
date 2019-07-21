### CALCULATION AUDIT SERVICE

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

Sample Success Response:
```
{
  "status": "ERROR",
  "failedValidations": [
    {
      "fieldName": "firstName",
      "errors": [
        {
          "errorCode": "ERR101",
          "errorMessage": "firstName should not be empty"
        }
      ]
    }
  ]
}
```

