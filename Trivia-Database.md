# Overview
As I proceed further down the path with this trivia app, certain warts with the backend database are becoming clear:
1. The database is not actively maintained. There is a risk that it will just disappear some day.
2. There are more unreviewed questions outstanding than reviewed ones.
3. There is an unbalanced % of questions that are gaming or anime related, making it less generally appealing and less fun.
4. Although I appreciate the opentdb.com site and it's API very much, having a dependency on a 3rd party database is dangerous to the longevity of this project.

All of these concerns lead me to want to create my own trivia database. I've chosen MongoDB to try this out. My reasons are: 
* The document format looks suitable for a question data store
* It looks straight forward to implement
* Portable solution
* Free hosting is available for toy projects

I will seed this database with the opentdb.com questions.  There are 3706 curated questions in that database and  it will be a good start. I will write a scraper to pull questions repeatedly using a session token so as not to get question repeats and will get 50 at a time (the max results returned).  It will take 75 queries (3706 / 50) to pull all of the questions. 

# Extraction Details
* I will write a node script that will get a session token and use that to repeatedly get the questions until they are exhausted (response code 1). 
* For each question, I will write a question ID, category ID, an inserted timestamp, and a hash on the question text to ensure no duplicates. 

These additional data elements will be stored with the existing question elements:
* category - string
* type - string [multiple | boolean]
* difficulty - string [easy | medium | hard]
* question - string
* correct_answer - string
* incorrect_answers - array of strings

Questions will be stored in a MongoDB hosted on Atlas (for free :)
