Recall that `\W` is any non alphanumerical character also. 
`\d` is any digit. `\D` is any non-digit character. 
Recall that `\S` is any non whitespace character also. 

`\D` represents any _non-digit_ character, `\S` any _non-whitespace_ character, and `\W` any _non-alphanumeric_ character (such as punctuation). Depending on how you compose your regular expression, it may be easier to use one or the other.

One concept that we will not explore in great detail in these lessons is _back referencing_, mostly because it varies depending on the implementation. However, many systems allow you to reference your captured groups by using `\0` (usually the full matched text), `\1` (group 1), `\2` (group 2), etc. This is useful for example when you are in a text editor and doing a search and replace using regular expressions to swap two numbers, you can search for "(\d+)-(\d+)" and replace it with "\2-\1"

