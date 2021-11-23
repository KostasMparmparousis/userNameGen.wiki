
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
{prefix:= sdi, InscriptionYear:= ZZZZ, AcademicID:= YYYYZZZXXXX}
prefixedID:= sdiZZXXXX
```
3. If neither of 1,2 are satisfied, the prefix will replace the first sizeOf(prefix) characters of the AcademicID
```
{prefix:= sdi, AcademicID:= YYYXXXXX}
prefixedID:= sdiXXXXX
```
