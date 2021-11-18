The following schema describes the request format the API is expecting to recieve. It also can be intepreted as a ***_validator_*** of the request.


```json
{
    "$schema": "http://json-schema.org/draft-07/schema",
    "type": "object",
    "minProperties": 2,
    "maxProperties": 10,
    "required": [
        "firstName",
        "lastName"
    ],
    "properties": {
        "firstName": {
              "type": "object",
              "required" : [
                  "name"
              ],
              "properties":{
                  "name": {
                      "type" : "string",
                      "description" : " ", 
                      "examples": [ "kostas"]
                  },
                  "usePart": {
                      "type": "object",
                      "properties": {
                          "amountOfChars": {
                              "type": "integer",
                              "examples": [ 4 ]
                          },
                          "takeCharsFrom": {
                              "type": "string",
                              "enum": [ "start", "end", "random" ]
                          },
                      }
                  },
                  "usePercent": {
                      "type": "object",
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
                      "type" : "string",
                      "enum": [ "start", "end"]
                  },
                  "caseSensitive": {
                      "type": "boolean"
                  }
              }
        },
        "lastName": {
              "type": "object",
              "required" : [
                  "name"
              ],
              "properties":{
                  "name": {
                      "type" : "string",
                      "description" : " ", 
                      "examples": [ "kostas"]
                  },
                  "usePart": {
                      "type": "object",
                      "properties": {
                          "amountOfChars": {
                              "type": "integer",
                              "examples": [ 4 ]
                          },
                          "takeCharsFrom": {
                              "type": "string",
                              "enum": [ "start", "end", "random" ]
                          },
                      }
                  },
                  "usePercent": {
                      "type": "object",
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
                      "type" : "string",
                      "enum": [ "start", "end"]
                  },
                  "caseSensitive": {
                      "type": "boolean"
                  }
              }
        },
        "prefix": {
            "type" : "string"
        },
        "academicID": {
            "type" : "string"
        },
        "separators": {
            "type" : "array",
            "items" : {
                "type" : "string"
            }
        },
        "upperAmountOfNamesSuggested": {
            "type" : "integer"
        },
        "orderBy": {
            "type" : "string",
            "enum" : [ "alphabetically" , "size" ]
        },
        "order": {
            "type" : "string",
            "enum" : [ "ascending" , "descending" ]
        },
        "prioritizeBy": {
            "type" : "array",
            "items" : {
                "type" : "string"
            }
        },
        "characterLimits": {
            "type" : "object",
            "properties" : {
                "lower" : {
                    "type" : "integer",
                    "examples" : [5]
                },
                "upper" : {
                    "type" : "integer",
                    "examples" : [12]
                }
            }
        }
    }
}
```
