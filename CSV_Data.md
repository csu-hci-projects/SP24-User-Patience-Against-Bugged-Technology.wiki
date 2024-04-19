### Introduction
Because we had limited time and limited experience with databases, we decided to record the data from our participants using a CSV file. We do this by using POST with our HTML forms. 

### How To Use
With our setup, you need a blank CSV file, and you need to replace our filenames for that filename in the following files:  
> * surveyPage1.php through surveyPage10.php
> * startSurvey.php
> * endSurvey.php
This way, when someone visits the page and selects through the questions, the output will be saved to your file.   
  
To change questions and ensure they make it onto the CSV, make sure that you update the saveMyInput() function in both startSurvey.php and endSurvey.php to include that question's POST request. 

### How It Functions
When the participant submits(clicks the "Submit" buttons) after selecting answers to the questions on the afterSurvey.php or demographics.php page, a POST is made with the form that sends their answers to startSurvey and endSurvey respectively. Within those files, the saveMyInput() function is called, which writes to a .csv or .txt file. After checking that the POST array includes values that correspond to the question's name, the php function then appends the values to a file, separated by commas, and closes the file.

The timestamp is saved when the participant clicks the "Proceed" button on the start survey page, and when they click the quit button on any of the surveyPage(1-10). This way, the time they spend in the bugged quiz is recorded.   