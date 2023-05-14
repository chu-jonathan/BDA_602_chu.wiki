Dependent variable: Home Team win from team results
Independent variables: 
streak - win streak
home_line - betting odds on home team. Note that there were multiple home_lines as the odds changed. I grabbed the earliest one for this variable. 
month - month game occurred
ground out / fly outs - ratio of ground outs to fly outs
walk / 9 - walk rate per game
strike outs / 9 - strikeout rate per game
strike outs / pitches thrown - measurement of strikeouts as a function of pitch load
strike outs / days since last pitch - measurement of strikeouts as a function of prior rest
days since last game - for each team, number of days since the previous game played. measurement of rest.

When assessing the violin plots, I see fairly normal distributions for most. I see first_home_line divided into 5 bulbs - won as expected, lost as expected, won as unexpected, lost as unexpected and see that the won as expected and lost as unexpected bulbs are roughly equivalent. I see a very wide distribution for ground outs / fly outs suggesting there is not much spread to it. Streaks has a near perfect distribution of wins to losses, flagging it as a Nostradamus variable.
NOTE: plots found in the plots folder after running the python file to generate them. I couldn't figure out how to upload the htmls with the pre-commit while passing the 'prettier' hook

I assessed them with the p/t vals, mean of response, and gini importance from random forest. Two things immediately pop out - separation and singular matrices. Streaks and first_home_line fail to separation, meaning that the outcome can be perfectly predicted from these variables. This is an immediate flag for cheating. Strike outs / pitch thrown and strike outs / days and strike outs / 9 since last pitch fail to a singular matrix. As these two variables are linearly dependent on each other the matrix cannot be solved. Note that this only occurs in the combined matrix ie home_wins = strikeout / days since last pitch + strikeouts / pitches thrown. The logit will fit perfectly fine on each individual variable. This is why it is important to think about what models you will use when feature engineering. 

From mean of response, streak, first_home_line, and all the strikeout variables are the best. But as noted above, while these may predict well they are most likely fake variables.

This pattern is mimicked again from the gini importance. Here, streaks has a 0.97 gini importance so it is most certainly cheating. But the other bad variables also lead the way. 

The remaining variables are thus ground out fly out, walks per game, month, days_since_last_game. From all the above metrics I expect these to be fairly poor predictors. 

Running on a logistic regression with a 70/30 split, I have an accuracy of 0.55, barely better than random. The remaining predictors are not very good. 

