One should understand this before moving onto tokens.

A question typically consists of several sections marked by a `[block]` of some sort. It is possible to create multiple choice, short answer, and matching questions.

## Multiple Choice

The multiple choice question consists of the following three sections:

* `[question]` — this section is where the question text is put down. It can span multiple lines.

* `[answer]` — this section is where the answers are put down, one per line. The first line has to be the correct answer.

* `[feedback]` — this section is where the feedback for each answer is put down. This is mandatory due to how the program reads in questions, so leave a generic message if feedback isn't needed.

For example:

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

### Notes

* All multiple-choice questions must have the required sections (`[multiple_choice]`, `[answer]`, and `[feedback]`).

* The first line in `[answer]` is always the correct answer

* Feedback lines match up with lines in the same order as the answer lines (first feedback line -> first answer line, second -> second, etc.)

* (BUG) There must not be a blank line before `[answer]`. This will be fixed in the future.

* (BUG) Lines cannot start with the left-square bracket `[`. This will be fixed.

* (BUG) You must put a blank line at the end of the file. This will be fixed.

## Short Answer

The short answer question consists of two sections:

* `[short_answer]` — used for the question text. Can span multiple lines.

* `[answer]` — the answer

For example:

```
[short_answer]
In which school would one find Prof. Dan Gillis?
[answer]
University of Guelph

```

The question asks where Dan Gillis teaches, and the only accepted answer is "University of Guelph".

### Notes

* The two sections are mandatory

* (BUG) There must not be a blank line before `[answer]`. This will be fixed in the future.

* (BUG) Lines cannot start with the left-square bracket `[`. This will be fixed.

* (BUG) You must put a blank line at the end of the file. This will be fixed.

## Matching

Matching questions consist of the following three sections:

* `[matching]` — the question text

* `[left_match]` — left-hand side choices

* `[right_match]` — right-hand side choices

For example, say you had this question:

```
Match up the following standard library functions with their standard header.

printf        stdlib.h
assert        stdio.h
malloc        math.h
pow           assert.h
```

The suitable quizmake representation would be the following below. You supply the right matchings, and Moodle will randomize the student's choices.

```
[matching]
Match up the following standard library functions with their standard header.
[left_match]
printf
assert
malloc
pow
[right_match]
stdio.h
assert.h
stdlib.h
math.h

```

The question asks where Dan Gillis teaches, and the only accepted answer is "University of Guelph".

### Notes

* The three sections are mandatory

* The number of `[left_match]` and `[right_match]` must be equal

* (BUG) There must not be a blank line before `[left_match]` or `[right_match]`. This will be fixed in the future.

* (BUG) Lines cannot start with the left-square bracket `[`. This will be fixed.

* (BUG) You must put a blank line at the end of the file. This will be fixed.
