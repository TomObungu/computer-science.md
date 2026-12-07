![[Pasted image 20261207163930.png]]

One way to express such a pattern would be to use what is known as the _Kleene Star_ `*` and the _Kleene Plus_ `+`, which essentially represents either _0 or more_ or _1 or more_ of the character that it follows (it always follows a character or group)

to match the donations above, we can use the pattern `\d*` to match any number of digits, but a tighter regular expression would be `\d+`

for example `a+` (one or more a's),  `[abc]+` (one or more of any a, b, or c character) and `*` (zero or more of _any_ character).
