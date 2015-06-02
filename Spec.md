> This document is a WIP and should not be trusted!

# poetry.js

*poetry.js* is a set of a markup language and an interpreter. The markup language
will be described it it own section.

*poetry.js* is intended to be used to add syntax highlight to compiled poetry,
but can also be used in all kinds of syntax highlight where it is too time
consuming to write a grammar. Another use would be to be used as prototyping tool
for quick highlight.

The *poetry.js* interpreter can be called to interpret code for any element of a
webpage, by using the `poetryjs.process(element)` method.

On page load, *poetry.js* will also automatically process all elements in which
the class `poetry` can be found.

## Language

The intend of the language is to colorize the code, and it does so by painting
it with different colors. The pieces of language that change the painting colors
are called **commands**.

> A command is a code that changes the paiting color

The source is parsed until a **`|`** is found at a **line beginning**, then this line
is interpreted as a command and the parsing resumes:

```
This is normal text
| a command
a color
| another command
another color
```

When **two `|` characters** are found together at a **line beginning**, the line is discarded as comment.

```
This is a text
|| This is a comment
Some more text
```

### The color command

The color command is simply putting a valid CSS color after the `|`:

```
text
| red
red text
| #0000ff
blue text
```

### Importing color themes

A color theme define a set of color names.

To import a color theme, simply put its name after the `|` with `<>` wrapped
around.

For example, to import the `monokai` theme.

```
| <monokai>
| tag
Text in monokai's tag color
```

### Exception color

Usually, one wants to use colors other than the one set to other symbols, for example:

```
function () {
}
```

one may want to put `function` in one color, `()` in another and `{}` in even another color.

To accomplish this, we use **exceptions**.

Exceptions are added after the color command (or right at the beginning of the line), and have `{}` wrapped around them. They take the form:

```  
<color> <expression1> <expression2> <expressionN>
```

and can span over multiple lines. Using the previous example:

```
| red {
	green ( )
	blue { }
}

function () {
}
```

### Matching long words

In the former example, if one wants to put color in `function` but finds it too
annoying to re-type the entire word, this could be done:

```
| {
	blue func*
}

function () {
}
```

`*` matches all alphanumeric characters.

### Indexing words

Sometimes, one wants to put different colors to words that look the same. For example:

```
i = invariable();
```

if we want to colorize just the first i, we could try:

```
| {
	blue i
}
i = invariable();
```

but this would colorize all three `i`s in the line!

to solve this, we do:

```
| {
	blue i'0
}

i = invariable();
```
