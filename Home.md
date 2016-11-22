# Welcome to the Springboard-Capstone wiki!

## Add to Data Story

[Link](http://lamastex.org/lmse/mep/fighting-hate/extremist-files/ideology/islamic-state/tweetsIsis.html)

## Domain Knowledge
The Arabic abbreviation for ISIS is considered insulting by the group itself.
That word is DAESH (al-Dawlah al-Islamīyah fī al-ʻIrāq wa-al-Shām) - it sounds like the Arabic words Daes "crushes something underfoot" and Dahes "sows discord". So if you want to insult ISIS, because you oppose it, you call it by its Arabic acronym.

## ISIS Hashtags
\#AllEyesonISIS
\#CalamityWillBefallUS
\#AMessageFromISIStoUS

## Questions For Instructor
* What does "clustering analysis" on terms mean?
* Database of ISIS/ISIL attacks I've found is up-to 2015, however I only have 853 tweets in 2015, and 16,557 in 2016. Is that enough data for Machine Learning and Time Series analysis?
* ​What would be the data points for our data? How can I group the words into clusters?

## Questions To Answer Through Analysis
* Do successful or unsuccessful attacks affect sentiment?
* What can I learn from ISIS #hashtag campaigns?
* My hypothesis is that ISIS sentiment becomes more aggressive as the possibility of Trump to become president becomes higher.
* I want to do a cross-sentiment analysis between data sets on GOP Debate Twitter Sentiment AND ISIS Twitter, to see how ISIS reacts to the possibility of Trump being elected.
* ​Do successful or unsuccessful attacks affect the sentiment. Build a time series around time of attacks.

## What I've Learned On The Way
* Scikit-learn is machine learning in Python, efficient tool for data mining and analysis.
* This is what a feature vector looks like:  

>Your vocabulary size is 5. So the vector will have 5 dimensions...  
>-------------------------------------------------
>| - cat - | - dog - | - hate - | - mat - | - sat - |
>-------------------------------------------------
>
>Let's fit our documents in the transform:-
>D1 : [ 1, 0, 0, 1, 1]
>D2 : [ 1, 1, 1, 0, 0]

## Further Reading/Learning
* GitHub proper use of "forking"
​ *https://www.khanacademy.org/math/statistics-probability/displaying-describing-data
* Levinstein
* Polarity of a word
* Network of words
* Clustering analysis on terms
* Levenshtein - I do not understand how it would be helpful since from what I understand it measures the distance of how similar the words are based on the string, without taking meaning into consideration.
* Jacobian - from a brief search seems to be rooted in derivative transformation, which as well doesn't take the meaning of the word into consideration.
* ​Hiercha - amount of clusters.
* ​Dendrogram - appear very dense. need to cut the roots of the tree, to get a better visualization
* What is "k-means"

## The Plan
1. Calculate sentiment for each tweet
    a. Keywords from dictionaries for positive/neutral/negative words.
2. Add up sentiment over a time
3. Plot time series - build a time series around time of attacks.

## Sentiment Analysis
* Simple example on Sentiment Analysis w/ Machine Learning in R: https://www.r-bloggers.com/sentiment-analysis-with-machine-learning-in-r/


# Top 5 future ISIS supporter hashtags (translated)
* #remembrance (One of the relatively-few religion-related terms used by future ISIS supporters)
* #the_free_25 (a reference to the January 25th 2011 Egyptian uprising)
* #Gaddafi (opposition to the Libyan dictator)
* #Qassam (Hammas military wing)
* #incarceration (civil rights violations by existing regimes)
* The top 50 hashtags that predict ISIS support were mostly about support for the Arab Spring, opposition to Middle-Eastern regimes, concern about civil rights violations.

## Ideas
* Create list of all words which need to be standardized.
* Figure out how to apply the dictionaries which already exist.
* Is there a list of twitter/internet jargon which can be converted to dictionary text?
* Figure out if I can get the Google Jigsaw (http://www.refinery29.com/2016/09/122793/google-jigsaw-isis)

## Links
<br />https://www.kaggle.com/thills/d/kzaman/how-isis-uses-twitter/isis-keywords/code
<br />https://datascienceprojects.wordpress.com/2016/07/31/using-statistics-to-detect-isis-sympathizers-on-twitter/
<br />https://cran.r-project.org/web/packages/tm/index.html
<br />https://regex101.com/
<br />http://regexr.com/