Examine the question

```
What's wrong with this?

int x = "The cat ran away";
```

The error is that a string is being assigned to the `int` `x`, which doesn't support strings. Because the answer doesn't change regardless of the string, we can abstract away and randomize the string. What you can abstract away depends entirely on your questions, but for this example, it would be a good idea to create a token file that can abstract away the string.

Token files are put into their own folder (recalling that in order to execute quizmake, one needs a questions and tokens folder). Each token file must only consist of alphabetic characters. Each potential token must only exist on a line.

For example, one could create a token file for:

* variables — where the name of a variable doesn't matter in a question

* numbers — where the numeric value of something doesn't matter

* strings — where the contents of a string don't matter (this example)

Going back to our example, let's abstract away the string and create a file that's just called `string`. Within this file, on each line, will be random quotes. For example:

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

Every time you want to substitute a random token from the token file, you include the name of the token file (from your tokens folder) in square brackets `{` `}`.

Let's make the earlier question a little more cheat-proof. Recall:

```
What's wrong with this?

int x = "The cat ran away";
```

we can convert this to a multiple-choice question as follows:

```
[multiple_choice]
What's wrong with this?

int x = "The cat ran away";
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

In order to replace any instance of a string with any line from the `string` file, one would need to modify the question to replace `The cat ran away` with `{string}`:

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

Because there is a token file `string`, every time quizmake is run, it will pull in a random string from that file and substitute `{string}` with it, and the answer stays the same as the string itself doesn't matter.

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

Running this would result in four random strings: two in the question section and two in the answer section. In order to keep track of what random string is actually chosen, affix a number to the end of the token.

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
When `{string1}` is first called, a string is created and stored internally under index `1`. So when you call `{string1}` again, it will just give you that stored string rather than pulling another random string. Likewise with `{string2}. Numbers don't have to be consecutive.

Do note that while replacement occurs when you do `{string}`, it doesn't occur when you store the result by using a number (e.g. `{string1}`, `{string20}`, etc.). What this means is you can call `{string}` an infinite amount of times and it will continually give you a random string in the file, but you can't create more than 10 unique fixed tokens (`{string1}`, `{string2}`, ... `{string10}`, `{string11}`), as every time you do this, it takes it away from the file for good (just for runtime. The files aren't changed). This is to reduce inconsistencies in questions.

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