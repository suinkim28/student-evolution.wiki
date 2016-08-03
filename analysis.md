## Feature Candidates 

* Tokens
    * Token type distribution / entropy
        * Keyword
        * String
        * Comments
        * Number
        * Operator
        * else
    * Keyword distribution / entropy
* Session
    * Num. sessions per exercise
    * Num. continuous typing groups (sessions?)
* Error & Output
    * Error type distribution
        * `TypeError`
        * `NameError`
        * ...
    * Types of errors as a standalone feature
        * `IndentationError` is likely to negatively correlated with student's latent coding ability
    * Number of consecutive submissions/runnings until same type of error is fixed
* Code Style
    * Lint score

## Metric validation

Features should have no or small correlation between exercises

* Recruit code experts
* CS101 TAs