Some questions involving a string don't actually take into account the string itself. This means we can abstract the string away and randomize it.

```
[multiple_choice]
What gets printed?

int {var1} = {digit_non_zero};
int {var2} = {digit_non_zero}{digit_non_zero};

if ({var1} > {var2}) {
    printf("{string1}\n");
} else {
    printf("{string2}\n");
}
[answer]
{string2}
{string1}
[feedback]
Correct.
No. {var1} is not bigger than {var2}.

```

Where 

* `var` is just random variable names,
* `string` is just random strings, and
* `digit_non_zero` is just the digits (one per line) 1, 2, 3, 4, 5, 6, 7, 8, 9

We see that `var2` is always larger than `var1`, so the second branch in the if statement will always execute. This means we can create a stored token `{string2}` that is recalled in the answer. As you can see, `{string2}` is first stored in the second half of the if statement, and is recalled in the first `[answer]` line, keeping in mind that the first `[answer]` line is always the right answer.

See [[Creating a Number and Then a Larger One]] for an explanation why the second variable will always be bigger than the first one.
