This only serves as a reminder/quick start. There are pages explaining everything on this page in more detail.

## How the Program is Run

You will need a questions folder and a tokens folder (explained below).

* The **questions** folder contains your questions, each file representing a single question to be randomized.

* The **tokens** folder contains your tokens, which are the variables you are randomly substituting within the questions.

## Example Execution

quizmake expects the first argument to be the tokens folder, and the second argument to be the questions folder. If your questions folder was `quiz2_questions` and your tokens folder was `my_tokens`, execution would be:

```
>>> python3 -m quizmake my_tokens quiz2_questions
```

and to export a Moodle GIFT file called `output.txt` using the same set of questions and tokens, execution would be:

```
>>> python3 -m quizmake my_tokens quiz2_questions --export-gift output.txt
```

## Question Types

There are three types of questions supported by quizmake so far. Here is a quick rundown of the format for each (without randomization):

### Multiple Choice
Take this question for example:
```
What is missing from this program?

    #include <stdlib.h>

    int main(void)
    {
        malloc(1);
        printf("Leaked memory!\n");
        return 0;
    }

a.) The programmer needs to #include <stdio.h>
b.) The programmer should use calloc() instead of malloc()
c.) The programmer should use mmap() or sbrk() instead of malloc()
d.) Nothing is wrong
```

The correct answer is a.). Now, to convert it to a quizmake question, we would create this text file and put it in the questions folder. If we go by the earlier example, we would put in `quiz2_questions`.

```
[multiple_choice]
What is missing from this program?

#include <stdlib.h>

int main(void)
{
    malloc(1);
    printf("Leaked memory!\n");
    return 0;
}
[answer]
The programmer needs to #include <stdio.h>
The programmer should use calloc() instead of malloc()
The programmer should use mmap() or sbrk() instead of malloc()
Nothing is wrong
[feedback]
That is correct. <stdlib> only contains the definition for malloc().
No, that does not have anything to do with it.
No. Those functions are esoteric anyways.
There is something wrong.

```
Notes:

* All multiple-choice questions must have `[multiple_choice]`, `[answer]`, and `[feedback]` headers.

* The first line in the `[answer]` section is the correct answer.

* Each feedback line corresponds to the answer line above it (first feedback line = first answer line, second = second, etc.)

* There must not be be a blank line before `[answer]` (bug, will be fixed).

* Lines cannot start with the left square bracket `[` (parser bug, will be fixed).

* You must put a blank line at the end of the file (bug, will be fixed).

### Short Answer
Take this question for example:
```
In which school would one find Prof. Dan Gillis?
```

Let's say the correct answer is `University of Guelph`. Now, to convert it to a quizmake question, we would create this text file and put it in the questions folder. If we go by the earlier example, we would put in `quiz2_questions`.

```
[short_answer]
In which school would one find Prof. Dan Gillis?
[answer]
University of Guelph

```
Notes:

* You need the `[short_answer]` and `[answer]` sections

* Moodle disallows feedback for short answer questions

* There must not be a blank line before `[answer]` (bug, will be fixed).

* Lines cannot start with the left square bracket `[` (parser bug, will be fixed).

* You must put a blank line at the end of the file (bug, will be fixed).

### Matching

Take this question for example:
```
Match up the following standard library functions with their standard header.

printf        stdlib.h
assert        stdio.h
malloc        math.h
pow           assert.h
```

The correct answers are `printf -> stdio.h>`, `assert -> assert.h`, `malloc -> stdlib.h`, and `pow -> math.h`. Following the same steps as earlier, we write the correct answers in the question, aligning up line-by-line:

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
Notes:

* You need all sections, and the number of `[left_match]` must (obviously) match the number of `[right_match]`

* Moodle disallows feedback for this type of question

* There must not be a blank line before `[left_match]` or `[right_match]`

* Lines cannot start with the left square bracket `[` (parser bug, will be fixed).

* You must put a blank line at the end of the file (bug, will be fixed).

