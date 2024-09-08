# KU Polls Domain Model

## Iteration 1 Domain Model

<img width="463" alt="Screen Shot 2567-09-03 at 13 47 53" src="https://github.com/user-attachments/assets/71168977-b1f0-47a0-875f-6feacbb327b3">

* Question : A poll question, contains the text of that question.
* Choice : A choice from a question, contains the text of that choice.

## Iteration 3 Domain Model

<img width="620" alt="Screen Shot 2567-09-03 at 14 04 47" src="https://github.com/user-attachments/assets/5a888cf6-7a73-45ac-ae01-e29c4c7f0afc">

* Question : A poll question, contains the text of that question.
* Choice : A choice from a question, contains the text of that choice.
* Vote: Records a user’s vote for a specific choice in a poll. Links a user to a choice.
* User: Represents users who can vote in polls. Includes authentication information.

### Counting Votes for Choice
To efficiently count votes for a specific choice in Django, use the following ORM method:
```py
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return Vote.objects.filter(choice=choice).count()
```
This approach queries the database directly, making it significantly faster and more efficient than iterating through all vote objects in Python.


