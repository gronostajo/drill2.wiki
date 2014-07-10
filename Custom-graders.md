`grading` property in [[&lt;options&gt; block|<options> block]] can be used to define custom method for grading answers, for example to replicate real scoring systems used on actual exam. Custom graders aren't affected by `ptsPerQuestion` and `radical` properties.

## Syntax

Custom grader is defined by setting `grading` property to a string starting with `custom:` and followed by a chain of ternary operators that evaluates to question score. The chain is executed as JavaScript code in a sandbox environment. Only four variables are available in the chain:

- `correct` - Number of checked answers that are correct.
- `incorrect` - Number of checked answers that are incorrect.
- `missed` - Number of not checked answers that are correct.
- `total` - Total number of correct answers to that question.

Presented below is an example of custom grader that awards 3 points for completely correct answer, 1 point if one correct answer was missed (and it wasn't the only correct answer) and 0 points in all other cases.

    "grading": "custom: incorrect ? 0 : (missed == 0) ? 3 : (missed == 1 && correct) ? 1 : 0"

Rough equivalents of default graders: (Provided only as an example, there's no reason to actually use them instead of built-in graders.)

- Radical per answer grader:

        custom: incorrect ? 0 : correct

- Forgiving per answer grader:

        custom: (correct - incorrect > 0) ? correct - incorrect : 0

- Radical per question grader, 5 points per question:

        custom: incorrect ? 0 : 5 * current / total

- Forgiving per question grader, 5 point per question:

        custom: (correct - incorrect > 0) ? 5 * (correct - incorrect) / total : 0

## Internal mechanics

Before accepting a custom grader Drill 2 tests it by providing dummy data. If any error is encountered a message is outputted to the JavaScript console and Drill 2 falls back to `perAnswer` grader.

Grader is evaluated twice for each question. First time it's fed with real data and user's score is returned. Then the grader is used again to determine how many points would be scored if all correct answers and no incorrect ones were checked.

Any unrecognized variables in a grader are substituted with 0 if found.