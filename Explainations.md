Drill 2 supports adding explainations for questions. These explainations won't be available in PDS, but Drill 2 will let user show them.

Explainations can be added to questions and answers. Question explainations can be reused between questions and answer explainations can be reused if they belong to questions sharing identifiers.

Adding explainations includes alterations to `<options>` block which has strict syntax. You should try loading the file into Drill 2 after completing each step to be sure you don't have any syntax problems. Any problems with `<options>` block are reported in JavaScript console. Proper indentation will help you avoid mistakes.

## Adding explainations to existing question bank

### Step 1. Adding identifiers

Questions have to have identifiers if you want to assign them or their answers explainations.

Identifiers are added by preceding question body with a hash-prefixed number sorrounded with square brackets. This example question has an identifier `1` assigned:

    [#1] Two correct answers here:
    A) Incorrect answer
    >>>B) Correct answer 1
    >>>C) Correct answer 2

After assigning question an identifier, you can add explaination to it. To add explainations to specific answers, you have to adjust their identifiers too.

Answer's identifier is the letter that precedes closing bracket, `A` in this case:

    A) Incorrect answer

Both kinds of identifiers can be reused.

### Step 2. Adding `<options>` block

If the question bank doesn't have an [[&lt;options&gt; block|<options> block]] yet, you'll have to add it. The block is always located at the end of the file and can be easily recognizable by the `<options>` tag that starts it.

Add following text at the end of the question bank. Make sure it's preceded by an empty line.

    <options> {
        "format": "2"
    }

There is one property defined in this block. It informs Drill 2 that the file may support features that weren't available in PDS, including explainations.

### Step 3. Adding explainations object

Add a comma after last property in the `<options>` block and add a new property called `explainations`. Add another pair of curly brackets as its contents.

    <options> {
        "format": "2",
        "explainations": {
        }
    }

### Step 4. Adding a new identifier to the `<options>` block

Add a new line between curly brackets and type in question's identifier in double quotes. Then add a colon and another pair of curly brackets.

    <options> {
        "format": "2",
        "explainations": {
            "1": {
                }
            }
        }
    }

### Step 5. Adding explaination to question body

Add a new line between curly braces. Type in `"general":` and add the explaination in double quotes.

    <options> {
        "format": "2",
        "explainations": {
            "1": {
                "general": "This question's purpose is testing if explainations work."
            }
        }
    }

### Step 6. Adding explainations to answers

If there's already a question explaination, add a comma. Type in `"answers":` in a new line and add next pair of curly brackets. Add double-quoted answer identifiers, colons and double-quoted explainations specific for answers. Note the comma at the end the line that starts with `"A"`.

    <options> {
        "format": "2",
        "explainations": {
            "1": {
                "general": "This question's purpose is testing if explainations work.",
                "answers": {
                    "A": "Explaination for answer A.",
                    "B": "Explaination for answer B."
                }
            }
        }
    }

### Step 7. Adding explainations for next identifiers

Adding next explainations is straightforward, but you have to remember about adding commas where they are required.

Presented below is a two-question bank with general explainations attached to both, explainations for answers A and B of first question and for answer C of second question.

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
            "1": {
                "general": "Test of explainations.",
                "answers": {
                    "A": "Explaination for answer A.",
                    "B": "Explaination for answer B."
                }
            },
            "2": {
                "general": "Another test.",
                "answers": {
                    "C": "Explaination for answer C."
                }
            }
        }
    }

## Common pitfalls

When reusing question identifiers, be careful not to accidentally reuse answer identifier. In the following example the answer explaination will be attached to one answer of each question:

    [#1] Two correct answers below:
    A) Incorrect answer
    >>>B) Correct answer

    [#1] Two correct answers below:
    A) Incorrect answer
    >>>B) This one will have explaination assigned by accident

    <options> {
        "format": "2",
        "explainations": {
            "1": {
                "answers": {
                    "B": "Explaination!"
                }
            }
        }
    }
