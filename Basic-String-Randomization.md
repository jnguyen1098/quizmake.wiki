Some questions involving strings don't take into account the string itself, but rather its existence as a whole. Take this question for example:

```
What gets printed?

#include <stdio.h>

int main(void)
{
    int x = 10;
    int y = 11;

    if (x > y) {
        printf("Hello world!");
    } else {
        printf("Goodbye world!");
    }

    return 0;
}
```

It doesn't matter what the second string ("Goodbye world!" in this case) is. Just the fact that the x is not greater than y means that the second string will always be printed. This means it would be possible to randomize the second string, and as long as keep track of _what_ it randomizes to, we can create questions based off of it. Rather than use a free token (completely random), we'd have to use a fixed one.

```
[multiple_choice]
What gets printed?

#include <stdio.h>

int main(void)
{
    int x = 10;
    int y = 11;

    if (x > y) {
        printf("Hello world!");
    } else {
        printf("{string1}");
    }

    return 0;
}
[answer]
{string1}
Hello world!
[feedback]
Correct.
No. x is not bigger than y.

```

Some questions involving a string don't actually take into account the string itself. This means we can abstract the string away and randomize it. In the below example, two fixed tokens are created, `{var1}` and `{var2}` to represent two different variable names, both pulled from the file `var`. The second one is created so that it is always larger than the first. See [[Creating a Number and Then a Larger One]] for an explanation why.

In the second part of the program, two fixed string tokens are created, `{string1}` and `{string2}`. The first one, `{string1}` is printed if `{var1}` is bigger than `{var2}`; otherwise, the second string `{string2}` is printed. Because `{var2}` will always be larger than `{var1}`, `{string2}` will always be printed. 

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