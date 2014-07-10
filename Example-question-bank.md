Presented below is an example of question bank that can be used to test most features of Drill 2.

    **1** correct answers below:
    A) A
    B) B
    >>>C) Correct

    [#1] **2** correct answers below:
    A) A
    >>>B) Borrect
    >>>C) Correct

    **3** correct answers below:
    >>>A) Aorrect
    >>>B) Borrect
    >>>C) Correct

    <options> {
        "format": "2",
        "markdown": true,
        "grading": "custom: incorrect ? 0 : (missed == 0) ? 3 : (missed == 1 && correct) ? 1 : 0",
        "radical": true,
        "ptsPerQuestion": 1,
        "timeLimit": 90,
        "repeatIncorrect": true,
        "explain": "always",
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