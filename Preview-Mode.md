The default behaviour of quizmake is to preview every question in the question folder. This is done without any extra options/flags (i.g. `python3 -m quizmake tokens_folder questions_folder`).

Each question is printed along with its correct answer. This is useful for debugging your tokens and seeing if your randomization/logic is consistent.

Example output:

```
==================================================
example01.txt: What string is being stored in the variable x?

char x[] = "Loneliness is the ultimate poverty.";
char y[] = "I would like to direct.";


1. Loneliness is the ultimate poverty. (correct)
(Feedback: Correct)

2. I would like to direct.
(Feedback: Incorrect)

==================================================
example02.txt: What is assigned to variable baz?

#include <stdio.h>

int main(void)
{
    int baz = 10;
    char c = 'C';
    return 0;
}


1. 10 (correct)
(Feedback: Correct.)

2. 'C'
(Feedback: Wrong variable.)

==================================================
```