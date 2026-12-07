**Question 1:**

1. The mean is the average value among all the values, it gives an overall measure, while the median is the middle value of a data set when the numbers are arranged in order,
while the mode is the most frequent value in a data set, it's better to use the median than the mean when there are unusually high or low numbers as the mean can be affected
by extreme values, while the median isn't easily influenced 

2. Both variance and standard deviation are statistical measures, the variance measures how far each data point deviates from the average value, while the standard deviation
measures how far a group of numbers is from the mean
the variance is the average of the squared differences from the mean 
the standard deviation is the square root of variance so the standard deviation is in the same units as the data while the variance is in squared units

3. The main difference is what the tail is pointing at that (the direction of the tail) for the right skewed distribution its long tail stretches toward high values and the mean 
is usually greater than the median, while for the left skewed distribution its long tail stretches toward the low values and the mean is usually less than the median

4. correlation is the measure of the relationship between two things as if one thing goes up does the other thing goes up or down, while causation means that changes in one
thing causes the other thing to change 

5. Lists store elements in ordered sequence and access them with their indexes that start from 0, while dictionaries stores data as key-value pairs and doesn't use indexes, 
however, are accessed using keys, therefore keys must be unique and hashable

6. A missing value is a point that should exist but doesn't and instead of a value, we are left with an empty space or a placeholder like NA or NULL, one way to handle them is 
deletion in which we drop any row with missing values, another way to handle them is single imputation in which we fill the gaps with estimated values (we impute missing values)

7. the break statement is used to exit a loop entirely when a certain condition is met, while the continue statement allows you to skip the current iteration into the next one
, while the pass statement is a null operation that is used as a placeholder in loops, functions, classes or conditionals it's used when a line of code is required but there's 
nothing to execute

8. By using the slicing method [::-1] which creates a new list in which the items of the list is reversed or by using the reverse() function where the original list is modified
there is also the reversed() function which works as an iterator which yields elements in the reversed order without modifying the original list either

9. using max()
```python
numbers = [2, 7, 3, 9, 5]
print(max(numbers))
```
without using max()
```python
numbers = [2, 7, 3, 9, 5]
MaximumNumber = numbers[0]
for n in numbers:
  if n > MaximumNumber:
    MaximumNumber = n
print(MaximumNumber)
```

10. Outliers are data points that differ significantly from the rest of the dataset and don't follow the general pattern, they can be detected using the visualization techniques 
such as using Box Plots or Scatter Plots or through using the statistical methods 

**Question 2:**

1. The mean number of customers at Branch A is : (48 + 50 + 52 + 49 + 51)/5 = 50
   The mean number of customers at Branch B is : (20 + 30 + 40 + 70 + 90)/5 = 50
   The mean number of customers at Branch C is : (35 + 45 + 50 + 55 + 65)/5 = 50

2. The median number of customers at Branch A is : 50
   The median number of customers at Branch B is : 40
   The median number of customers at Branch C is : 50

3. To rank the branches from the most consistent to the least we've to calculate the variance since it measures the spread of data from the average :
   the variance for branch A is : (-2, 0, 2, -1, 1) , squared : (4, 0, 4, 1, 1) , sum : 10, variance = 10/5 = 2
   *we subtract each value from the mean*
   the variance for branch B is : (-30, -20, -10, 20, 40) , squared : (900, 400, 100, 400, 1600) , sum : 3400, variance = 3400/5 = 680
   the variance for branch C is : (-15, -5, 0, 5, 15) , squared : (225, 25, 0, 25, 225) , sum : 500, variance = 500/5 = 100
   so :
         Variance for branch A = 2, standard deviation = 1.41
         Variance for branch B = 680, standard deviation = 26.07
         Variance for branch C = 100, standard deviation = 10
   *the standard deviation is the square root of the variance*
   since branch A has the smallest value for variance and the standard deviation it's the most consistent as a small standard deviation means that all the values (daily costumers)
   are closer to the average value
   so the rank is : A, B, C

**PS Problems:**

Codeforces problem A: Bear and Big Brother:

```python
a, b = map(int, input().split())   #we take each weight from the user and this format is to be able to take both weights with the space between them
years = 0        #creating an integer and assigning it to 0
while a <= b:     #as long as the weight of Limak is not bigger than his brother's Bob weight
  a *= 3            #Limak's weight triples
  b *= 2            #Bob's weight doubles
  years +=1         #one more year passes 

print(years)        #it prints the number of years it takes Limak's weight to be bigger than Bob's 
```   

Leetcode 217:

```python
class Solution(object):
    def containsDuplicate(self, nums):    
        seen = set()            #creating an empty set to hold the number we've already seen
        for n in nums:          
            if n in seen:       #checks whether we've already seen this number in the set or not 
                return True     #if it was there before it returns True
            seen.add(n)         #since we haven't seen it before add it to the set seen 
        return False            #returns False as long as each number is distinct 
```

**Bonus:**

Codeforces problem A: plus on the subset:
```python
t = int(input())

for _ in range(t):
    n = int(input())
    a = list(map(int, input().split()))
    print(max(a) - min(a))
```
