One way to tighten our patterns is to define a pattern that describes both the _start and the end of the line_ using the special `^` (_hat_) and `$` (_dollar sign_) metacharacters. In the example above, we can use the pattern _^success_ to match _only_ a line that begins with the word "success",

Note that this is different than the hat used inside a set of bracket `[^...]`  for excluding characters, which can be confusing when reading regular expressions.

![[Pasted image 20261207165628.png]]

In my previous solution:

```Regex
$successful
```

doesn't work because `$` **has a special meaning in regex**.

 `^` matches the **beginning** of a line.
 `$` matches the **end** of a line.

So `$successful` means: match the end of a line, followed by the literal word `successful`.

That is impossible because nothing can follow the end of a line.

Instead use:
```Regex
^Mission: successful
```
`^` ensures the line starts at the beginning.
`Mission: successful` matches the exact text that follows.