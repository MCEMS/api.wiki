* Tables names are singular, title cased. Word breaks become underscores. Like: `Member_Person`.
* Primary keys are named `id`
* Foreign keys are the lower-cased foreign table name concatenated with `_id`. Like: `member_person_id`.
* Columns are lower-, snake-cased. Like: `first_name`.
* Column names should be as short as possible, but not to the point where it is confusing. E.g., pick `unit` over `unit_number`, but `unit` is a better choice that `unum`.
* Issue/expiration date columns should be called `issued` and `expiry` respectively. E.g., `cert_issued`, `cert_expiry`. Presumably, we will not be tracking items issued in the future, lending the past tense. But we need to have a tense-ambiguous term for the expiration date, as it may be in the past or future.