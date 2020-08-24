There are pages explaining everything on this page in more detail.

## How the Program is Run

You will need a questions folder and a tokens folder (explained below).

* The **questions** folder contains your questions, each file representing a single question to be randomized. Currently multiple-question generation is not implemented, so to create multiple questions, one should duplicate the question files as a temporary workaround.

* The **tokens** folder contains your tokens, which are the variables you are randomly substituting within the questions. Each file within the tokens folder must have an alphabetic name (i.e. `string`, `var`, `digit`).

## Example Execution

quizmake expects the first argument to be the tokens folder, and the second argument to be the questions folder. If your questions folder was `quiz2_questions` and your tokens folder was `my_tokens`, execution would be:

```
>>> python3 -m quizmake my_tokens quiz2_questions
```

Doing this command parses all questions and outputs a preview of every file to the command-line. To actually export a moodle GIFT file, there is an export option. For example, to output a GIFT file called `output.txt` using the same set of questions and tokens, execution would be:

```
>>> python3 -m quizmake my_tokens quiz2_questions --export-gift output.txt
```

## Question Types

Before randomization is discussed, it is important to derive an understanding of the three fundamental question types:

### Multiple Choice (by example)
Here is an example multiple-choice question.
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

The correct answer is a.). Now, to convert it to a quizmake question, we would have to represent this question in a slightly different format and put it in the questions folder. If we go by the example just given, we would put in `quiz2_questions` and it would look like this:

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

* All multiple-choice questions must have the required sections/headers (`[multiple_choice]`, `[answer]`, and `[feedback]`).

* The first line in the `[answer]` section is the correct answer.

* Each feedback line is matched up with the corresponding answer line above it (first feedback line is matched with the first answer line, etc.)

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

* You need the required sections (`[short_answer]` and `[answer]`)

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

* You need all sections (`[matching]`, `[left_match]`, `[right_match]`)

* The number of `[left_match]` must (obviously) match the number of `[right_match]`

* There must not be a blank line before `[left_match]` or `[right_match]` (but, will be fixed)

* Lines cannot start with the left square bracket `[` (parser bug, will be fixed).

* You must put a blank line at the end of the file (bug, will be fixed).

