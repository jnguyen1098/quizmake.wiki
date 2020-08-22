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