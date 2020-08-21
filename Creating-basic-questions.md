A question typically consists of several sections marked by a `[block]` of some sort. It is possible to create multiple choice, short answer, and matching questions.

## Multiple Choice

The multiple choice question consists of the following three sections:

* Question — preceded by `[multiple_choice]`, this section is where the question text is put down. It can span multiple lines.

* Answer — preceded by `[answer]`, this section is where the answers are put down, one per line. The first line has to be the correct answer.

* Feedback — preceded by `[feedback]`, this section is where the feedback for each answer is put down. This is mandatory due to how the program reads in questions, so leave a generic message if feedback isn't needed.

```
[multiple_choice]
Given the following program, what is outputted?

#include <stdio.h>

int main(void)
{
    printf("Hello world!\n");
    return 0;
}
[answers]
Hello world!
Hello!
printf Hello world!
hello there
[feedback]
This is the correct answer.
This is not the correct answer.
This is not the correct answer.
This is not the correct answer.
```

Here, this question asks the student what the program outputs, followed by a code snippet. There are four answers: "Hello world!", "Hello!", "printf Hello world!", and "hello there", and the correct answer is the first one. As there are four answers, there are four feedback lines, "This is the correct answer", "This is not the correct answer", "This is not the correct answer", and "This is not the correct answer".