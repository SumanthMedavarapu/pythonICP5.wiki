1)
I have used Z-Score function to find out Outlier Values in dataset. 99% of values have a Z-score between -3 and 3 i.e., three standard deviations from the mean. So I have taken threshold value as 3. And, plotting the data where Z < 3. By using matplotlib.pyplot I am plotting a scatter plot with garbage area on x – axis and sales prices on y axis, and got the below outputs as shown in below screenshots.

 chart Before removing outlier values as show below

![]( https://github.com/SumanthMedavarapu/pythonICP5/blob/master/output/5_1.JPG)

we can see the below screenshot after removing outlier values

![](https://github.com/SumanthMedavarapu/pythonICP5/blob/master/output/5_1(2).JPG)

2)
Here I am finding the correlation of quality with respective to all column fields and printing the top 3 and least 3 of correlated values. And, taken 67% data for training and 33% data for testing and fit into linear regression model and found out R2 and RMSE values.

R2 = regression score function defines how your independent and dependent varibales are dependent on each other

RSME = ROOT MEAN SQUARE ERROR

It represents standard deviation of the differences between predicted values and observed values


![](https://github.com/SumanthMedavarapu/pythonICP5/blob/master/output/5_2.JPG)
