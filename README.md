Movie Studio Business Strategy Analysis
Introduction
This project focuses on exploratory data analysis to uncover key insights that will inform the strategy of a newly established movie studio. By analyzing film industry data, the goal is to identify trends that contribute to success in the film industry. The findings will provide data-driven recommendations to help the studio make informed decisions about the types of films to produce, increasing the likelihood of financial success.

Data
To ensure comprehensive analysis of the business problem, we retrieved data from the IMDB website (https://www.imdb.com/). The IMDB dataset has eight tables, and for this particular project, we will focus on three tables, namely 'movie_basics', 'movie_ratings', and 'movie_akas'. These three tables share a column 'movie_id' which will be our Primary Key. From the 'movie_basics' table, we focus on 'Genres' and 'Runtime in Minutes'. From 'movie_ratings', we focus on 'average ratings' and 'number of votes'. From the 'movie_akas', we focus on 'region' and 'language'.

The data is loaded from the file movies (1).csv.

Key Business Questions
Which Movie Genres have the highest average rating?
Which Movie Genres have the highest Number of votes?
What impact does the runtime in minutes have on the average rating and votes?
How does language influence the average rating and total number of voters of movies?
How does region influence the number of votes and average ratings of movies?
Analysis
The project involves the following steps:

Loading the necessary libraries (pandas, numpy, matplotlib, seaborn).
Loading and inspecting the dataset (movies (1).csv).
Performing exploratory data analysis to answer the key business questions, including analyzing:
Movie genres vs. average rating and number of votes.
Movie runtime vs. average rating and number of votes.
Language vs. average rating and total number of voters.
Region vs. number of votes and average ratings.
Visualizing the findings.
Conclusion and Recommendations
Based on the analysis, recommendations will be provided to inform the movie studio's production strategy.
