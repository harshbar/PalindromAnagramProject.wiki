

Assignment / Task: Palindrome Anagram Project
08.05.2021
----------

Your Name : Harshbardhan. (Linkedin: https://www.linkedin.com/in/harshbardhan-bharadwaj-08b68171/)

Company from where task came: Virtusa

Company website: https://www.virtusa.com/ 

Address: Sarjapura, Bangalore, India.

Task / Assignment:

URL of the website: - http://xndev.com/palindrome

Exercise 1:

Candidate to write half to one page with his/her thoughts on the testing approach of a website (link is above). What we are looking for is a general high level test approach, focus on the most important areas, apply principles of Exploratory testing  (candidate may want to list test charters, or make a list of things he would test). 
Important : If you find some interesting bugs while testing this website, list the bugs with screenshots.

Exercise 2:

Please use the programming language relevant for this role and provide us with Page Objects for the "The Palindrome Exercise" web page. 
NOTE: Kindly attach the screenshots of your source code and the outputs and the word document of the source codes of both the assignments in reply to this email..

Solutions/Testing Approach:

Exercise 1:

First I would like to run Exploratory testing and then Functional testing(Smoke, Sanity, Regression). Exploratory Testing is widely used in Agile models and is all about discovery, investigation, and finding the maximum bugs in the software product/application. As a QA perspective, the motto of test execution is to find the maximum bug and deliver the software product/application to delight the customer.
Why, I am preferring the Exploratory testing at the very beginning of test execution? Answer is very simple, Exploratory testing allows us to browse anywhere without following any rule. This is the opportunity to get familiar with the application/product and finding the bug. Exploratory testing doesn't require any test case. 

Test Approach:
1. If Input provided as String then the test scenario will be as below:

Empty String / Null  : It should not return positive result i.e. Yes! reversed is. Issue : refer image 1
Space and Punctuation should be considered and should return positive results as expected.  

Ex.  -p-a-p- , Yes! -p-a-p- reversed is -p-a-p-
No! -p-a-p reserved is p-a-p-

Special characters should be considered and return the positive result as expected. 

Ex.  Yes! @aba@ reversed is @aba@
No! @aba @ reserved is @ aba@

2. If input is provided as a numeric then the test scenario will be as below.

Space should be considerable and should return positive results as expected.
Ex.  No! 12 1 reserved is 1 21
Yes! 121 reversed is 121

Special characters should be considered and return the positive result as expected.  
Ex. Yes! @121@ reversed is @121@
No! @121 reserved is 121@

For Anagram:

An anagram is a word or phrase formed by rearranging the letters in another word or phrase. It is important to note that the word or phrases that an anagram creates must be actual words or phrases, otherwise it is just gibberish.

Should return a meaningful combination of words with respect to the given word. i.e. given word is “split” and expected word should be “spilt, slipt” 

Repetition of words should not appear. Issue: refer image 2
Same rule applied for the numeric.


Issues screenshot: 
Image 1:
![Issue1](file:///Users/harshbardahn/Desktop/Screenshot-1.png)

Image 2: 

Image 3:

Source code & Output Screenshot: 
Exercise 2: 
We could see the source code on GitHub (https://github.com/harshbar/PalindromAnagramProject/tree/master )
Test Framework structure :

Source code:
AnagramTest.java:
 
PalindromTest.java

BaseClass.java

Data.properties



Output after code run: 



Thanks & Regards
Harshbardhan
Mob: 7204596454.


