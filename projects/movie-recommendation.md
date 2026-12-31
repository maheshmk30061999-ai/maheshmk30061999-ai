# Movie Recommendation System

[Back to my portfolio](https://github.com/maheshmk30061999-ai/maheshmk30061999-ai)

**Python, pandas, NumPy and scikit-learn**

How can a recommendation system rank films a viewer has never rated? In this practice project, I used collaborative filtering to predict ratings from patterns shared across viewers and films.

## Method

1. I kept ratings between 0.5 and 5 stars and averaged duplicate ratings for the same viewer and film. The practice dataset contained 4,000 ratings from 160 viewers across 100 films.
2. I split each viewer’s ratings into training and test sets using a fixed random seed of 42. This left 3,200 ratings for training and 800 for testing.
3. I trained a matrix factorisation model (Funk SVD) with 12 latent factors for 35 passes through the training data. The score combines the overall average, each viewer’s rating tendency, each film’s rating tendency and the match between the viewer and film.
4. I clipped each score to the rating scale, excluded films the viewer had rated in the training set and ranked the rest by predicted score.

## Results

| Model | Root mean squared error | Mean absolute error |
| --- | ---: | ---: |
| Training-set average | 1.0213 | — |
| Funk SVD | 0.7569 | 0.5850 |

On the same 800 test ratings, the personalised model reduced root mean squared error by **25.9%** compared with predicting the same average for everyone. Its predictions were off by about **0.59 stars** on average.

## What the test tells us

The split tests rating predictions for viewers with a rating history. It leaves two questions open. How useful are the first ten recommendations, and what should a new viewer see before they have rated any films?

A follow-up evaluation could compare the top ten recommendations with a popularity-based list and measure how often each list contains a film the viewer rated highly. The metrics above come from the saved practice notebook. This page summarises the experiment without publishing the ratings or individual recommendation lists.
