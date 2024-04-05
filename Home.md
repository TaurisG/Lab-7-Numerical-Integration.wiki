# Goal
The goal of this lab is to use the various methods of integration available in Python, including built-in methods.

# Background
In this lab, we'll depend on the trapezoid integration method. The trapezoid method, or trapezoidal rule, is an integration method used to calculate the region's area under the graph of a function by approximating the region as a trapezoid.

## Overview
To use the trapezoidal rule, we need a function to take in the x and y values and return the integral. For the sake of this lab, we will also create a function to calculate the area of a half-circle.

## Important Functions
In this lab, we have our trapezoidal rule function which will be used to calculate the integral of each of the functions used in this lab. This function simply takes in the x and y values and returns the integral of the function.
```python
def trap(y,x):
  area = 0
  for i in range(1,len(x)):
    trap = 0.5 * ((y[i] + y[i-1]) * (x[i] - x[i-1]))
    area += trap
  return area
```

The next function we require is a function that will calculate the area of a half-circle. This function takes in the x-value and radius to return the y value.
```python
def mycircle(x,r=2):
  y = np.sqrt(r**2 - x**2)
  return y
```

## Gaussian Distribution
To test our functions, we attempt to integrate a Gaussian function, to do so we need to create a new function that calculates the Gaussian function.
```python
def mygauss(x,mean,sigma):
  fofx = (1/(np.sqrt(2*np.pi)*sigma))*np.e**((-1/2)*((x-mean)/sigma)**2)
  return fofx
```

Below, we calculate the integral of -3*sigma <= x <= 3*sigma to test our trapezoidal rule function.
```python
sigma = 1
mean = 0
x = np.linspace(-3*sigma,3*sigma,100)
y = mygauss(x,mean,sigma)
gaussint = trap(x,y)
known = 0.272 + 0.682 + 0.042
percenterror = np.absolute = (known - gaussint)/(known*100)
print(f'Area under Gaussian = {gaussint}')
print(f'Percent Error = {percenterror:0.2g}')
```

## Python's Trapezoid Integration Function
Python has built-in functions which can calculate integrals using the trapezoidal rule. Using the scipy.integrate.trapezoid function, we can use the trapezoidal rule without creating our function.
```python
x = np.linspace(-2,2,100)
y = mycircle(x)
d = integrate.trapezoid(y,x)
print(f'My result = {d:0.2f}')
print(f'Expected Result = {6.28}')
```
Comparing the results of the built-in function and the custom trapezoidal function, both functions are reasonable for calculating the integral of a function.

## Monte Carlo Method
Finally, we use the Monte Carlo method to calculate the area of a half-circle. We create a new function, mcintegrate, which will take in a function, x values, and y values, with an optional "Visualize" flag.
```python
def mcintegrate(function,x,y,visualize=False):
  xrandom = np.random.uniform(low=2, high=2, size=10000)
  yrandom = np.random.uniform(low=0, high=2, size=10000)

  func_values = function(xrandom)

  if visualize:
    plt.figure()
    plt.plot(xrandom,yrandom,'ro',markersize=3,label='Random Points')
    plt.plot(xrandom[func_values >= yrandom], yrandom[func_values >= yrandom],'bo',markersize=3,label='Points Below Curve')
    xcurve = np.linspace(x[0],x[1],1000)
    plt.plot(xcurve,function[xcurve],'k-',markersize=3,label='Function')
    plt.title('Monte Carlo Integration')
    plt.xlabel('X')
    plt.ylabel('Y')
    plt.legend()

  return
```

Below is the plot for the curve data from earlier in the lab.
```python
x = np.linspace(-2,2,100)
y = mycircle(x)
area = mcintegrate(mycircle, [-2,2], [0,2], visualize=True)

mcintegrate(visualize=True)
```