# KU Polls Domain Class Diagram

Author:  Teerapat Trepopsakulsin     
Revised: 28-8-2024

## Initial Domain Model
### Diagram
![image](https://github.com/user-attachments/assets/90aefb1b-2ff7-4ab3-bc11-18a9394cd0bc)

### Description
Question: The Polls question in the app.   
Choice: A single choice that is a response to the specific question. Many choices can be a response to the same question.

## Iteration 3 Domain Model
### Diagram
![image](https://github.com/user-attachments/assets/e6a5b563-8b2e-492f-b342-d141ef195ff8)


### Description
Question: The Polls question in the app.   
Choice: A single choice that is a response to the specific question. Many choices can be a response to the same question.
Vote: Represent vote for each choice.        
User: User can vote as they want. A User can have more than 1 vote up to how many questions have they voted on.

How to count the votes for a given choice
```
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return self.objects.filter(choice=choice).count()
```
    
