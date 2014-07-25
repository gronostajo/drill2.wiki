Drill 2 supports adding explainations for questions. These explainations won't be available in PDS, but Drill 2 will let user show them. Explainations can be reused between questions.

Adding explainations includes alterations to `<options>` block which has strict syntax and is very sensitive to mistakes. You should try loading the file into Drill 2 after completing each step to be sure you don't have any syntax problems. Any problems with `<options>` block are reported in JavaScript console. Proper indentation will help you avoid mistakes.

## Adding explainations to existing question bank

### Step 1. Adding identifiers

Questions have to have identifiers if you want to assign them explainations.

Identifiers are added by preceding question body with a hash-prefixed string sorrounded with square brackets. This example question has an identifier `1` assigned:

    [#1] Two correct answers here:
    A) Incorrect answer
    >>>B) Correct answer 1
    >>>C) Correct answer 2

Identifiers can only consist of letters, digits, `-`, `+` and `_`.

After assigning question an identifier, you can add explaination to it. Such identifiers can be reused.

### Step 2. Adding `<options>` block

If the question bank doesn't have an [[&lt;options&gt; block|options- block]] yet, you'll have to add it. The block is always located at the end of the file and can be easily recognizable by the `<options>` tag that starts it.

Add following text at the end of the question bank. Make sure it's preceded by an empty line.

    <options> {
        "format": "2"
    }

There is one property defined in this block. It informs Drill 2 that the file may support features that weren't available in PDS, including explainations. Consult [[&lt;options&gt; block page|options- block#format-1]] to choose appropriate format version for your file.

### Step 3. Adding explainations object

Add a comma after last property in the `<options>` block and add a new property called `explainations`. Add another pair of curly brackets as its contents.

    <options> {
        "format": "2",
        "explainations": {
        }
    }

### Step 4. Adding a new identifier to the `<options>` block

Add a new line between curly brackets and type in question's identifier in double quotes. Then add a colon and an explaination in double quotes. `\n` digraphs will be converted to line breaks.

    <options> {
        "format": "2",
        "explainations": {
            "1": "This question's purpose is testing if explainations work."
        }
    }

### Step 5. Adding explainations for next identifiers

Adding next explainations is straightforward, but you have to remember about adding commas where they are required.

Presented below is a two-question bank with explainations attached to both of them.

    [#1] Two correct answers below:
    A) Incorrect answer
    >>>B) Correct answer
    >>>C) Another correct answer

    [#2] Three correct answers below:
    >>>A) One of three correct answers
    >>>B) One more
    >>>C) And the third one

    <options> {
        "format": "2",
        "explainations": {
            "1": "Test of explainations.",
            "2": "Another test."
        }
    }
