###  Status Update
* Note1: My specific task in this project is the controller design/implementation.
* Note2: These are only the tasks completed by Ignacio Mejia-Rodriguez

### Controller Selection

1. A great deal of effort went into selecting a controller that is robust, reliable, and easily implementable given our hardware. Many advanced control methods that require online optimization require fast hardware. The worry that the controller that we are using has the capability of implementing one of these controllers led us to select fuzzy logic control (FLC). Some Advantages of FLC are as follows:
   1. Model Free implementation.
   2. Robustness.
   3. Ease of implementation (MATLAB toolbox accessible)
   4. No online optimization methods needed.

###  MATLAB Fuzzy inference system (FIS) for the balance controller.
1. The robot has 2 controllers (A tilt controller & a yaw controller). The fundamental one is evidently the balance controller. The balance controller was inspired by the work in the article "IMPLEMENTATION OF MAMDAMI FUZZY CONTROL ON A MULTI-DOF TWO-WHEEL INVERTED PENDULUM ROBOT," by Yubai Liu and Xueshan Gao. In this article a fuzzy Proportional-plus-Derivative (PD) controller is developed. After slight adjustments to the membership functions and PD gains I developed a fuzzy balance controller with a relatively good response. The response is shown below:
<img width="1322" alt="Fuzzy_Balance" src="https://user-images.githubusercontent.com/56410614/77478323-05281600-6ddb-11ea-97c1-0ada6f437bdc.png">
   1. 
   2. 
    
3. 

Next Steps:
1. 
2. 
3. 

Potential Issues:
1. 

### Appendix
* 
* 