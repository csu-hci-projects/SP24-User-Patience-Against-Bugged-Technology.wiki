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
 