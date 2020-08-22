You can assert that a random number is bigger than another random number by creating `digit_non_zero`, a token that consists of every non-zero digit:
```
1
2
3
4
5
6
7
8
9
```

Now we can assert that `{digit_non_zero}` is smaller than `{digit_non_zero}{digit_non_zero}` because in the latter, the smallest possible number is 11 and in the former, it's 1. 

Here we have a question that teaches students about integer truncation — an positive integer divided by a positive integer bigger than it will yield zero, as fractional values are truncated (1/2 = 0.5 => 0).

```
[multiple_choice]
What does {var1} resolve to?

int {var1} = {digit_non_zero} / {digit_non_zero}{digit_non_zero} + {digit_non_zero} / {digit_non_zero}{digit_non_zero};
[answer]
0
1
2
3
[feedback]
Correct. Integers truncate.
Incorrect.
Incorrect.
Incorrect.

```
File `var` contains random variable names. Because we use the name of the variable in the question's first line and the actual variable declaration, we must save it using a number. In this case, I used `{var1}`.

An example of `var` that uses common dummy variable names:
```
foo
bar
baz
quux
```