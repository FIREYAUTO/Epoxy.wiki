This page will go over the various versions of Epoxy, only listing the changes made to the language.

# Version 1.4
```diff
# Added
+ MCall operator "|", which allows you to call a function multiple times with different sets of arguments
+ Try/Catch statement, for error catching
+ A complex "do" keyword expression.
# Fixed
! Nothing
# Removed
- Nothing
```
***
# Version 1.3
```diff
# Added
+ Expressional if statements for expressions, which allows you to do conditions for variable values.
+ New operator "=", the complex assignment operator. Read more about it in the readme.md file.
# Fixed
! Error regarding "Unexpected identifier =". "=" is not an identifier.
# Removed
- Nothing
```
***
# Version 1.2
```diff
# Added
+ Range operator ".."
# Fixed
! Issue with the operation type-checking function saying "argument 0" or "argument 1" instead of "argument 1" or "argument 2"
# Removed
- Nothing
```
***
# Version 1.1
```diff
# Added
+ Constant variables; can be declared using the "const" keyword. They cannot be modified or deleted using the "del" keyword
+ Switch statement
# Fixed
! Issue with line numbers starting at 0. This could confuse some people
# Removed
- Nothing
```
***
# Version 1.0
```diff
# Added
+ Entire language
# Fixed
! Nothing
# Removed
- Nothing
```