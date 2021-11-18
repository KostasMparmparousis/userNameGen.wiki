Below we will dive into the semantics and the usage for every property defined in the [JSON request schema](https://github.com/KostasMparmparousis/userNameGen/wiki/JSON-request-schema-validator). But first let's examine the ***concept*** behind it's usage.

```json
{
    "$schema": "http://json-schema.org/draft-07/schema",
    "type": "object",
    "minProperties": 2,
    "maxProperties": 10,
    "required": [
        "firstName",
        "lastName"
    ]
  }
  ```
  
The API follows a simple pricipal: While the only properties that are ***required*** are a person's _firstName_ and _lastName_, ***by adding properties*** to the schema you will essentially enable it
to ***construct userNames*** based on a plethora of ***different techniques*** (i.e. prefixedIDs, fullNames, prefixedNames, partOfNames, etc.). Then you will be able to also define how the 
names are ***ordered and prioritized***. 

Now let's take a closer look to each ***property***. (Pay attention to each property's **description**).

- ***firstName/lastName***

```json
"firstName": {
      "type": "object",
      "required" : [
          "name"
      ],
      "properties":{
          "name": {
              "type" : "string",
              "description" : "The firstName of the user", 
              "examples": [ "Bill"]
          },
          "usePart": {
              "type": "object",
              "description": "By including this property, the API shall also create userNames that contain combinations with a specific amount of characters, that can also be taken from a specific position."
              ,
              "properties": {
                  "amountOfChars": {
                      "type": "integer",
                      "examples": [ 4 ]
                  },
                  "takeCharsFrom": {
                      "type": "string",
                      "enum": [ "start", "end", "random" ]
                  }
              }
          },
          "usePercent": {
              "type": "object",
              "description": "By including this property, the API shall also create userNames based on how much percent (approximately) of the Name you want to use",
              "properties": {
                  "percentageOfName": {
                      "type": "number",
                      "examples": [ 0.3 ]
                  },
                  "takeCharsFrom": {
                      "type": "string",
                      "enum": [ "start", "end", "random" ]
                  }
              }
          },
          "placement": {
              "description": "Which part of the userName you want the Name combinations to be in (beggining, end)",
              "type" : "string",
              "enum": [ "start", "end"]
          },
          "caseSensitive": {
              "description": "Defines whether the algorithm will only suggest combinations of the Name with the same Capitalization as given or not.",
              "type": "boolean"
          }
      }
}
```
