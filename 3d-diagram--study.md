## 3d:

The fundamental problem in stock market is there are too much information to process. There are no simple way to visually plot all the information in a graph with a 2d Matrix. The core of the problem is how to put all the information in the Matrix. Therefore, I decided to use a 3d Matrix for this. 

 
![3d](https://github.com/rana9903/stockcharts/blob/master/images/3d.PNG?raw=true)


## 3*4 dimensional: 

![3*4](https://github.com/rana9903/stockcharts/blob/master/images/4d.png?raw=true)

## Numpy Array:
i started with Numpy because it has all the functionality i needed. Soon I realised that I need a better tool for data analysis.   

Numpy array is o based which means it starts with 0 instead of 1. I was too lazy to redraw the number




How to declare: 
>>a = np.arange(27).reshape( ( 3, 3, 3) )
>>print a

This is how it will look like:

![3d with value ](https://github.com/rana9903/stockcharts/blob/master/images/3dwithvalue.png?raw=true)
 
Here is how to access them:

>> print a[1,1,2] 

14

>> print a[1,0,2]

11

>> print a[2,1,2]

23



