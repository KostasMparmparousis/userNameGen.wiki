Pay attention to each property's **description**.

- ***Name*** (schema used by properties **firstName**/**lastName**)

```json
"Name": {
    "type": "object",
    "description": "All the options for substring generating for either the firstName or the lastName",
    "properties":{
        "usePart": {
            "type": "object",
            "description": "By including this property, the API will generate substrings of the Name to create possible suggestions based on the amount given.",
            "properties": {
                "amountOfChars": {
                    "type": "integer",
                    "description" : "Value between [ 0,sizeOf(Name)-1 ]. The size of the substring will be equal to 'amountOfChars'.",
                    "examples": [ 4 ]
                },
                "takeCharsFrom": {
                    "type": "string",
                    "description" : "Position from within the string you want the substring to be taken from.",
                    "enum": [ "start", "end", "random" ]
                }
            }
        },
        "usePercent": {
            "type": "object",
            "description": "By including this property, the API will (approximately) create substrings for possible suggestions based on the percentage given.",
            "properties": {
                "percentageOfName": {
                    "type": "number",
                    "description" : " Value between (0.0,1.0). Size of the substring created:= sizeOf(Name)*percentageOfName.",
                    "examples": [ 0.3 ]
                },
                "takeCharsFrom": {
                    "type": "string",
                    "description" : "Position from within the string you want the substring created to be taken from.",
                    "enum": [ "start", "end", "random" ]
                }
            }
        },
        "placement": {
            "description": "Which part of the suggestions you want the Name and its substrings to occupy (beginning, end).",
            "type" : "string",
            "enum": [ "start", "end"]
        }
    }
}
```
- ***prefix***

```json
"prefix": {
    "description" : "A prefix that is placed in front of some userNames created.",
    "type" : "string",
    "examples" : [ "sdi" ]
}
```

- ***separators***
```json
"separators": {
    "description" : "Separators/delimiters used by the userNames.",
    "type" : "array",
    "items" : {
        "type" : "string"
    },
    "examples " : [ ".", "-" ]
}
```

- ***upperAmountOfNamesSuggested***
```json
"upperAmountOfNamesSuggested": {
    "description" : "An upper limit of the amount of userNames the API suggests. Depending on the call it might not be possible for it to be reached.",
    "type" : "integer",
    "examples" : [ 10 ]
}
```

- ***characterLimits***
```json
"characterLimits": {
    "description" : "Confines how many characters long you want your suggested userNames to be.",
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
```
- ***orderBy***
```json
"orderBy": {
    "description" : "Based on which criteria your userNames are ordered.",
    "type" : "string",
    "enum" : [ "alphabetically" , "size" ]
}
```

- ***order***
```json
"order": {
    "description" : "Choose between ascending or descending.",
    "type" : "string",
    "enum" : [ "ascending" , "descending" ]
}
```

- ***prioritizeBy***
```json
"prioritizeBy": {
    "description" : "Prioritize the userNames suggested based on the method they were created by.",
    "type" : "array",
    "items" : {
        "type" : "string"
    },
    "examples " : [ "prefixedIDs", "percentNames", "fullNames", "randomNames" ]
}
```

