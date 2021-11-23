The following methods are the ones that can/will be included in your username generation process. The ones you want to use can be explicitly specified when filling the `prioritizeBy` **property** in the **JSON request**.
<br></br>
## prefixedID
This application has been implemented to be fully utilized by Academic Institutions. With that in mind, a commonly found technique of Username generating 
in Greek Universities is by the concatenation of a distinct and unique prefix (allocated to each university) and a Person's Academic ID.

The manner of concatenation is simple:
1. If the Academic ID contains a delimiter, then the prefix shall replace the substring before the delimiter, including the delimiter. For example:
```
{prefix:= sdi, AcademicID:= YYYY-XXXX}
prefixedID:= sdiXXXX
```
2. If the Academic ID contains the Person's inscription Year, then the prefix shall replace the substring until the first 2 digits of the inscriptionYear are found.
```
{prefix:= sdi, InscriptionYear:= VVZZ, AcademicID:= YYYYVVZZXXXX}
prefixedID:= sdiZZXXXX
```
3. If neither of 1,2 are satisfied, the prefix will replace the first sizeOf(prefix) characters of the AcademicID.
```
{prefix:= sdi, AcademicID:= YYYXXXXX}
prefixedID:= sdiXXXXX
```

## prefixedNames
This technique shall concatenate the previous prefix with some combinations of the Person's Name. For example, for the following call
```
{prefix:= sdi, first:= XXXX, last:= YYYY}
```
prefixedNames will return:
```
sdiXXXX
sdiYYYY
sdiXXXXYYYY
sdiYYYYXXXX
```

## fullNames
The method will return combinations of your Firstname with your Lastname along with your chosen separators.

```
{first:= XXXX, last:= YYYY, Separators:= [ "-", "*" ]}
```
fullNames will return:
```
XXXX-YYYY
YYYY-XXXX
XXXX*YYYY
YYYY*XXXX
```

<br></br>
Furthermore you can specifically state the **position** of the **first** and **last** in your proposed userNames, by assigning a value to the `firstName.placement` and `lastName.placement` properties inside the **JSON Request**. For example:
```
{first:= XXXX, last:= YYYY, Separators:= [ "*" ], firstName.placement:= "end", lastName.placement:= "start"  }
```
fullNames will return:
```
YYYY*XXX
```
***Important:*** This rule also applies to each of the following techniques:
- `partOfNames`
- `percentOfNames`

(Note: Semantically incorrect pairs such as `firstName.placement="start"` and `lastName.placement="start"` will be ignored and defaulted to returning 
every possible combination)
<br></br>

## partOfNames
The method will return combinations of substrings of your Firstname with your Lastname along with your chosen separators. This method is enabled if the `firstName.usePart` and/or the `lastName.usePart` objects are referenced in the **JSON Request**. For example:
```
{first:= ZZZXX, last:=YYYY, firstName.usePart.amountOfChars:=2, firstName.usePart.takeCharsFrom:="end", Separators:= [ "*" ]}
```
partOfNames will return:
```
XX*YYYY
YYYY*XX
```

## percentOfNames
The method will return (approximate) percent-based combinations of substrings of your Firstname with your Lastname along with your chosen separators. This method is enabled if the `firstName.usePercent` and/or the `lastName.usePercent` objects are referenced in the **JSON Request**. For example:
```
{first:= XXXXX, last:=YYZZZ, lastName.usePercent.percentageOfNames:=0.4, lastName.usePercent.takeCharsFrom:="start", Separators:= [ "*" ]}
```
percentOfNames will return:
```
XXXXX*YY
YY*XXXXX
```

## randomNames
Method that is called **at the end** of execution. This will create userNames based on randomly picked substrings of the firstName and the lastName and all available Separators.  It will generate **5 random userNames** if the property `upperAmountOfNamesSuggested` is not defined, or else it will create `(upperAmountOfNamesSuggested-userNamesSoFar)` suggestions.