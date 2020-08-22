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

## Creating and Using Tokens

Examine the question `What's wrong with this program? int x = "The cat ran away";`. The error is that a string is being assigned to the `int` `x`, which doesn't support strings. Because the answer doesn't change regardless of the string, we can abstract away and randomize the string. What you can abstract away depends entirely on your questions, but for this example, it would be a good idea to create a token file that can abstract away the string.

The file name must only consist of characters, though the actual file's contents can consist of anything.

Assuming we continue the earlier example and create the file `string` inside `my_tokens`, if we wanted to create 10 random strings to choose from, we would put this in the file:

```
Tiggers don't like honey.
It's sort of my job to feel good.
I would like to direct.
I'd like to do a romantic comedy.
I'd like to do more family dramas.
Better to be disliked than pitied.
His ignorance is encyclopedic.
I'm about my characters.
Loneliness is the ultimate poverty.
I was a great dreamer of day dreams.
``` 

### Calling a Random Token

Every time you want to substitute a random token, you include the name of the token file (from your tokens folder) in square brackets `{` `}`.

Let's make this question a little more cheat-proof:
```
[multiple_choice]
What is wrong with this program?

#include <stdio.h>

int main(void)
{
    int x = "Hello world!";
    return 0;
}
[answer]
The programmer attempts to assign a string to an integer, which isn't allowed.
The integer should be named something else.
The programmer forgot to #include <assert.h>
There is nothing wrong with this program.
[feedback]
Correct. `int`s can only accept `int`s.
Variable name doesn't matter here.
assert.h isn't needed here.
There is something wrong with this program.

```

Now, looking back, recall that we made the file `string` located in `my_tokens`, containing this:
```
Tiggers don't like honey.
It's sort of my job to feel good.
I would like to direct.
I'd like to do a romantic comedy.
I'd like to do more family dramas.
Better to be disliked than pitied.
His ignorance is encyclopedic.
I'm about my characters.
Loneliness is the ultimate poverty.
I was a great dreamer of day dreams.
```

In order to abstract away the string using the file `string`, we would have to rewrite the question as follows:

```
[multiple_choice]
What is wrong with this program?

#include <stdio.h>

int main(void)
{
    int x = "{string}";
    return 0;
}
[answer]
The programmer attempts to assign a string to an integer, which isn't allowed.
The integer should be named something else.
The programmer forgot to #include <assert.h>
There is nothing wrong with this program.
[feedback]
Correct. `int`s can only accept `int`s.
Variable name doesn't matter here.
assert.h isn't needed here.
There is something wrong with this program.

```

Because there is a token file `string`, every time quizmake is run, it will pull in a random string from that file and substitute `{string}` with it.

### Calling a Token and Storing it

Sometimes it's important to keep track of something random that we called. Take for example:

```
[multiple_choice]
What string is being stored in the variable x?

char x[] = "{string}";
char y[] = "{string}";
[answer]
{string}
{string}
[feedback]
Correct
Incorrect

```

Running this would result in three random strings. To store your random tokens, affix a number to the end of the token call:

```
[multiple_choice]
What string is being stored in the variable x?

char x[] = "{string1}";
char y[] = "{string2}";
[answer]
{string1}
{string2}
[feedback]
Correct
Incorrect

```
When `{string1}` is first called, a string is created and stored under index `1`. So when you call `{string1}` again, it will just give you that stored string. Likewise with `{string2}. Numbers don't have to be consecutive.

Do note that while replacement occurs when you don't use numbers, replacement does not occur when you store the tokens using a number. When a token is not "replaced", it does not occur more than one after it is substituted. This is to make questions deterministic as some questions that rely on storing tokens would break if you could get the same string when using multiple numbers. This means for a 3 line file, calling `{string4}`, `{string234}`, `{string23}`, and `{string70}' would cause a program exception (crash) as there are no more lines in the file to substitute (it doesn't matter what the numbers are — just the fact that four token substitutions were attempted).

These means of replacement only operate on the lines of the file themselves though. Not the content. So, to bypass this partially, one could just make duplicate identical lines within a token file.

Another example. Assume we have a token file `string` (same as above) and a token file `var` (which is just random variable names).
```
[multiple_choice]
What is assigned to variable {var1}?

#include <stdio.h>

int main(void)
{
    int {var1} = 10;
    char c = 'C';
    return 0;
}
[answer]
10
'C'
[feedback]
Correct.
Wrong variable.

```