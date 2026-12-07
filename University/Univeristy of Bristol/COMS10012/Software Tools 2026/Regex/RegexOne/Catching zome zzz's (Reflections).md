 For example, `a{3}` will match the a character exactly three times. `\d\d\d` which would match exactly three digits. `a{1,3}` will match the a character no more than 3 times, but no less than once for example. 
 
This quantifier can be used with any character, or special metacharacters, for example `w{3}` (three w's). 

`[wxy]{5}` (five characters, each of which can be a w, x, or y)

`.{2,6}` (between two and six of _any_ character). 

![[Pasted image 20261207161231.png]]

In the example below `{2,}` means at least two repetitions. The `{2,}` means the upper bound is unbounded. 
