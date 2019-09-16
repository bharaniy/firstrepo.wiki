# Ionic Application Development and Testing 

By NagaBabu Chilkuri(class id = 4) and Bharani Yellanki(class id = 27)

Table of Contents:

* Introduction
* Tabs
* Output
* Unit Testing

## Introduction :
The aim is to create an ionic application where a user can register, login and search for top 10 tweets of a specify hashtag and perform sentiment analysis on those tweets. The url of the twitter page is given as the input.

## Tabs :
The Ionic app consists of 3 tabs which are 
* Register
* Login
* Tweets Sentiment Analysis

![](https://github.com/bharaniy/firstrepo/blob/master/Tutorial-4/Documentation/mainpage.PNG)

Register:
Under the register tab, a new user can create a profile by providing details such as first name, last name and email id. 

![](https://github.com/bharaniy/firstrepo/blob/master/Tutorial-4/Documentation/registration.PNG)

Login:
An user may login with the credentials provided during registration. Once logged in, user can access the tweet sentiment analysis component of the app.

https://github.com/bharaniy/firstrepo/blob/master/Tutorial-4/Documentation/login-successful.PNG

Basic validations are put in place in order to verify the user. 

https://github.com/bharaniy/firstrepo/blob/master/Tutorial-4/Documentation/login-failed.PNG

## Tweets Sentiment Analysis
An URL to the twitter page where the discussions happen is given as the input into the textbox field. The tweets to be extracted are present in this web page. Upon clicking a button, the top 10 tweets are extracted from the web page and displayed on the UI along with few details about the hashtag such as the number of tweets and languages the tweets are in.
Upon clicking on Analysis button, sentiment analysis is performed on the top 10 tweets and the score is reported. 

![](https://github.com/bharaniy/firstrepo/blob/master/Tutorial-4/Documentation/tweets.PNG) 

![](https://github.com/bharaniy/firstrepo/blob/master/Tutorial-4/Documentation/tweets1.PNG)

![](https://github.com/bharaniy/firstrepo/blob/master/Tutorial-4/Documentation/analysis.PNG)

## Unit testing

![](https://github.com/bharaniy/firstrepo/blob/master/Tutorial-4/Documentation/testcase.PNG)
![](https://github.com/bharaniy/firstrepo/blob/master/Tutorial-4/Documentation/testcase1.PNG)
