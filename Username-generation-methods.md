The following methods are the ones that can/will be included in your username generation process.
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
{prefix:= sdi, InscriptionYear:= VVZZ, AcademicID:= YYYYZZZXXXX}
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
{first:= XXXX, last:= YYYY, Separators= [ "-", "*" ]}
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
{first:= XXXX, last:= YYYY, Separators= [ "*" ], firstName.placement:= "end", lastName.placement:= "start"  }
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
