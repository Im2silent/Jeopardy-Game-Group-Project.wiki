###  **Test Summary**

***

# **CSVQuestionAdapterTest**

### **testLoadQuestions()**

The test ensures CSVQuestionAdapter correctly reads the CSV file and then converts the row into a valid Question object. It first checks the number of questions that have been loaded then ensures that all fields are parsed correctly then lastly confirms the adapter handles the CSV format.
> Expected: The list is non-empty and each Question has valid fields

***

# **GameEventLoggerTest**

### **testLogMethods()**
The test confirms that the logger method executes without exceptions.
> Expected: All method calls complete.
***

# **GameServiceTest**

### **testGetCurrentPlayerAndTurnRotation()**
This checks if  the current player selected is the first one added and that after answering a question the current player advances. 
> Expected: The first player's name matches then the next player becomes current after call.

### **testAnswerQuestionCorrect()**
This validates behavior for a correct answer.


### **testAnswerQuestionIncorrect()**
This validates behavior for an incorrect answer

### **testGameOverDetection()**
This makes sure isGameOver() is false and becomes true after all questions are answered. 
> Expected: False before answering, true after all questions are used.

### **testGetAvailableCategories()**
This makes sure the service returns the available categories from the question list. 
> Expected: Categories list contains exactly the two expected categories.

***

# **QuestionTest**

### **testCheckAnswerWithOptions()**
testCheckAnswerWithOptions() — This tests a multiple-choice Question where the correct answer is one of the option letter. 
> Expected: Uppercase and lowercase letter answers are accepted as correct; an incorrect letter returns false; null returns false.

### **testCheckAnswerWithoutOptions()**
Tests a free-text Question. 
> Expected results: exact and text matches are accepted and a wrong answer is rejected.

### **testSetUsed()**

Verifies isUsed



