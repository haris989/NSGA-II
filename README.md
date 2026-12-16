# NSGA-II
NSGA is a popular non-domination based genetic algorithm for multi-objective optimization. 
It is a very effective algorithm but has been generally criticized for its computational complexity, lack of elitism and for choosing the optimal parameter value for sharing parameter σshare. 
A modified version, NSGA II  was developed, which has a better sorting algorithm , incorporates elitism and no sharing parameter needs to be chosen a priori. 
This is a python implementation of NSGA-II algorithm

## Objective values in the plot

The dominance comparison prefers larger objective values. The example maximizes `-x**2` and `-(x - 2)**2` to minimize the squared distances from 0 and 2. The scatter plot negates the objective values before drawing them, so its axes show the nonnegative quantities `x**2` and `(x - 2)**2`.
