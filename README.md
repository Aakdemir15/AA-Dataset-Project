Visualization

<img width="1200" height="840" alt="sleep_plot" src="https://github.com/user-attachments/assets/4348e48c-b14f-43f2-b3d9-881cb37a7fb6" />

Hours slept by type of day

Each dot is one night of sleep. The black line is the average for each group. School nights are Monday to Friday and weekend nights are Saturday and Sunday. I chose a dot plot instead of a bar chart because I only have 14 nights, and a dot plot shows every night instead of hiding them inside an average. It shows that my school night sleep is more spread out, from about 7 to 10 hours, while my weekend sleep is bunched near 8 hours with one low night of 6.9 hours.


Analysis

Five number summary (Tukey), in hours slept
<img width="1047" height="348" alt="five_number_table" src="https://github.com/user-attachments/assets/fccb13a1-661f-4200-9f4f-9e5dff5bddc4" />
The median is 8.57 hours on school nights and 8.09 hours on weekends, a gap of about 0.5 hours, which is smaller than the gap in the averages. School nights have a much wider spread, with an interquartile range (Q3 minus Q1) of 1.65 hours compared with 0.67 hours on weekends. The best night, 10.15 hours, was a Friday night (October 23), and the worst night, 6.90 hours, was a weekend night (Saturday, October 31).

Technique: Simple linear regression. I predicted hours slept from a weekend variable that equals 0 for school nights and 1 for weekend days. The slope of this line equals the difference between the two averages.
<img width="1419" height="271" alt="regression_table" src="https://github.com/user-attachments/assets/e53747bb-c4ba-4ef6-aff6-947591801686" />
R squared = 0.170.

Interpretation: I slept an average of 8.65 hours on school nights and 7.82 hours on weekend days, so on average I slept about 0.84 hours (50 minutes) less on weekends. This is the opposite of what I expected. However, the p value of 0.143 is above 0.05, so this difference is not statistically significant. The weekend variable explains only 17% of the variation in my sleep. With only 14 nights and 4 weekend days, a gap this size could easily be chance. The low weekend average is also pulled down by one night, October 31 (6.9 hours), which was Halloween.

Limits: The sample is small and covers only two weeks. Collecting a few more weeks of data would give a clearer answer.


Data note
Dates come from my Fitbit Air's sleep tracker, and I assigned each date to the day of the week it shows. sleep_hours.csv has the columns Date, Day, Hours (in decimal hours) and Weekend (1 for Saturday and Sunday, 0 otherwise).
