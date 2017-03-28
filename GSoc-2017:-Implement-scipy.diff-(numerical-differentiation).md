# About Me
I am Ashwin Pathak , currently pursuing B.Tech from International Institute of Information Technology, Hyderabad, India. I have been working on web-based development from past 2 years but lack prior open source experience. I am well versed with Python , C , C++, Ruby, and PHP. I am very keen towards web development and have always wanted to contribute to open source. I have made projects in various frameworks. I am also enthusiastic about competitive programming. 

# Contact Information
* Name : Ashwin Pathak
* Country : India
* School & Degree : International Institute of Information Technology, Hyderabad ([link](https://www.iiit.ac.in/))
                    ( B.Tech in Computer Science and Engineering)
* Email : ashwinpathak20nov1996@gmail.com , ashwin.pathak@students.iiit.ac.in
* Phone : +91-9424481164

# Contributions
I tried to get conversant with various modules in scipy through my contributions. I contributed in : 
* [ENH: Improved Docstring of scipy.special.hyp2f1 #7065](https://github.com/scipy/scipy/pull/7065) 
                Fixes #6966. This PR was to improve the docstrings of hypergeometric functions in 
                scipy.signals.
* [DOC: improvement in scipy.interpolate.splprep #7073](https://github.com/scipy/scipy/pull/7073)
               Fixes #6618. This PR was about adding information about zero padding in
               scipy.interpolate.
* [ENH: initial vectors in sparse.linalg.minres #7080](https://github.com/scipy/scipy/pull/7080)
               Fixes #6843. This PR handled the deprecation of x0 and use input x in scipy.sparse.
* [ENH: Handling of NotImplemented part in binary operators in sparse.compressed.py #7091](https://github.com/scipy/scipy/pull/7091)
               Fixes #4819. This PR returned the errors which were not earlier implemented in
               scipy.sparse.
* [ENH: adding equitorial radius of the earth in the lists of constants #7132](https://github.com/scipy/scipy/pull/7132)
               Fixes #4943. This PR was about adding the constant of equatorial radius in of Earth.
 * [ENH: Linear_sum_assignments with infinite weights #7135](https://github.com/scipy/scipy/pull/7135)
                Fixes #6900. This PR handled the errors caused when value of the inputs were
                np.inf in scipy.optimize.

# Why GSoC with scipy?
I have always been fascinated by mathematics and have always wanted to learn it further and further. New theorems, proofs, algorithms always interests me. Though there are various organisations which involve mathematics but the fact that scipy is a library of python is the core reason for me to choose scipy for GSoC because of my love for python language. The possible platform for research and further exploration is what I am looking forward through GSoC. I am hoping to demonstrate my work as a researcher and learning aspirant rather than just a software developer.

Reasons for selecting scipy.diff as my project:
* I am very conversant with differentiation and know the basic and proofs behind numerical differentiation.
* Developing a fully-fledged subpackage will be very exciting and will involve quite a lot of research into various algorithms to consider before applying it to calculate the derivatives.

# Overview
This project aims at implementing numerical derivative calculation methods which are a set of core scientific numerical tools that are currently missing in SciPy. There has been discussion (and general agreement) on creating a new scipy.diff sub-package starting with the numdifftools code and some code in statsmodels ([see](https://github.com/scipy/scipy/issues/2035)).

# Foundational Interpretation
For a function `y = f(x)` its derivative is defined as ![](https://camo.githubusercontent.com/222da28d9f0615e8ca27c88e8921cf6baa63acd7/687474703a2f2f692e696d6775722e636f6d2f766d34446953412e706e67).
The functions can be multivariate or univariate.

There are broadly three methods to compute derivatives:
* **Symbolic differentiation**:
This method involves algorithms for manipulation of mathematical expressions. This method computes the formula for the derivatives of a function. The computations can be done by tools like [SymPy](http://www.sympy.org/en/index.html).

     **Pros**: It results in fast and precise computations.

     **Cons**: Many functions are not given as formula and hence, this method cannot be applied in such cases. This                 method also faces the difficulty in transforming the computer program into a single expression.

    Hence, this method is out of scope of Scipy.

* **Automatic differentiation**: This method aims at decomposing the derivative using chain rule. It can be forward accumulated or backward ([see](https://en.wikipedia.org/wiki/Automatic_differentiation)). 
     
     **Pros**: It allows computations in a fast and precise way. It is more robust and stable as compared to numerical differentiation.

     **Cons**: It doesn't work for functions where decomposition as per the chain rule is not feasible. It is more complicated to implement and understand.

* **Numerical differentiation**: It describes algorithms to estimate the derivatives.

    **Pros**: It can compute derivatives of any kind of functions.

    **Cons**: It is imprecise due to round-off error and cancellation.

    Derivative obtained by ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/369f01ee9c2d6751176fbe6bb0869631f46db14d) contains errors due to rounding-off and cancellation of the difference if value of h is very small.([see](https://en.wikipedia.org/wiki/Numerical_differentiation))

    The error obtained is of `O(h)` while if central difference method is used it can be reduced to `O(h^2)`. This method is known as finite differences. A good approximation of h can be ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/eb3da7276d0d944582a90b076d80734ba1f3b378). Another flavor of finite difference for approximation is complex step derivative approximation which use Cauchy-Rieman equation to obtain the approximate value of h as ([see](http://mdolab.engin.umich.edu/sites/default/files/Martins2003CSD.pdf))![](https://camo.githubusercontent.com/bad273b19c81051ad50b984997cfd73f3baa8d97/687474703a2f2f692e696d6775722e636f6d2f4455734b73614e2e706e67) 

# Prior Available Implementations
* **Automatic differentiation**: It is a very popular method and is used by [Autodiff](http://www.autodiff.org/) , [Julia](http://www.juliadiff.org/). Some prior implementations in [algpoy](https://github.com/b45ch1/algopy) and [ad](https://github.com/tisimst/ad) packages are available as a basis for further implementations.
* **Numerical differentiation**: Scipy currently includes a less-sophisticated implementation in [scipy.misc.derivative](https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.misc.derivative.html). Other available implementations are 

    [Numdifftools](https://github.com/statsmodels/statsmodels/blob/master/statsmodels/tools/numdiff.py) which uses adaptive size approximation technique to calculate finite differences. Jacobian and hessian implementations are implemented. However, a trade-off between the minimization of truncation error and subtractive cancellation due to small h values are to be dealt with. 

   [Statsmodels](https://github.com/statsmodels/statsmodels/blob/master/statsmodels/tools/numdiff.py) uses static complex step which are for first order derivatives of only analytic functions. This method also computes using central, forward and backward differences.

   These implementations form the basis for further developments. Deciding on the type of approximation based on function, accuracy and other factors is the major component of concern.

# Tasks to be accomplished
* Familiarization with the implementations such as numdifftools and statsmodels with close comparison in order to decide the appropriate method to accept.
* Deciding which method of computing derivatives needs to be adopted under what circumstances.
* Defining the API such that it covers all major use cases efficiently.
* Implementation of the defined API in order to successfully create the scipy.diff sub-package.
* Ensuring the proper compatibility with other sub-packages. 
* Tests writing.
* Doc-strings writing.
* Intergrations.
* Compute Hesse and covariance matrices and fit parameter error in scipy.optimize or other packages like statsmodels or lmfit using these methods (if time permits).

# Timeline
* ### May 4
   Student project approvals.
* ### May 5 - May 30 : Community bonding period
   This period is dedicated to know about the details of project and to develop a healthy relationship with the community. This time is allocated to completely understand the project and it's approach to kick start it by May 30.
 
***
 
* ### Week 1 : May 5 - May 11
   * Initial interaction with the mentors to discuss about weekly meeting times and methods.
   * Discussion about weekly status updates: wiki or email?.
   * Setting up of wiki/ blog/ mailing list as per the method.
   * Complete setup of scipy (if anything extra is required).
* ### Week 2 : May 12 - May 18
   * Thorough research of all the various methods and algorithms to compute the derivatives.
   * Complete analysis of all the available methods with emphasis on pros and cons.
   * Discussion with the mentors about these methods.
   * Reviewing and finding out the already implemented parts of derivative methods in order to check for the enhancements and adaptations.
* ### Week 3 : May 19 - May 25
   * Detailed design of the sub-package scipy.diff analogous to other script sub-package.
   * Discussion with the mentors about the decisions on projects. For example : whether to incorporate automatic differentiation or not?
   * Structuring of classes and methods for implementation.
   * Analysis of all the possible use cases.
   * Selection of appropriate tools.
   * API formulation and documentation.
* ### Week 4 : May 26 - May 31
   * Complete analysis of the whole design , possible threats and feasibility of the project.

***
   ## First coding period starts
* ### Week 5 to Week 6 : June 1 - June 14
   * Implementation of finite differences(adaptive size) using numdifftools as basis and some adaptations from scipy.misc.derivative for higher order derivatives.
   * Include Jacobian implementation.
   * Include Hessian implementation.
   * Checking of appropriate conditions and cases where this implementation may fail and also checking for errors.

* ### Week 7 : June 15 - June 21  
   * Tests for all the use case within implementation of finite differences (adaptive step size).
   * Doc-strings for this implementation.

* ### Week 8 : June 22 - June 28
    * Implementation of finite differences package (fixed complex step size) using statsmodels as basis for first order derivative due to higher precision than adaptive size.
   * Include Jacobian implementation.
   
* ### Week 9 : June 29 - July 5
    * Checking of appropriate conditions and cases where this implementation may fail and also checking for errors.
    * Tests for all the use case within implementation of finite differences (fixed complex step size).
    * Doc-strings for this implementation.

* ### Week 10 : July 6 - July 12
    * Integration of the above two implementations
    * Testing
    * Buffer Period

* ### Week 11 : July 13 - July 19
    * Midterm Evaluations

*** 
  ## Second period of coding starts

* ### Week 12 : July 20 -July 26
    * Implementation of Automatic differentiation package (at low level or as discussed with the mentor) drawing inspiration from algopy and ad packages.

* ### Week 13 : Jul 27 - August 2
    * Tests for automatic differentiation.
    * Doc-strings for automatic differentiation.
    * Integration of this implementation with the numerical differentiation package.

* ### Week 14 : August 3 - August 9
   * Final integration.
   * Integrated testing.
   * Checking compatibility with other scipy packages.
   * Using this implementation to compute Hesse and covariance matrices and fit parameter error in scipy.optimize or other packages like statsmodels or lmfit (if time permits).

* ### Week 15 : August 10 - August 16
   * Using this implementation to compute Hesse and covariance matrices and fit parameter error in scipy.optimize or other packages like statsmodels or lmfit (if time permits).
   * Buffer period.

* ### Week 16 : August 17 - August 21
   * Final testing.
   * Code submission.
   * Final Evaluations.

***
# References 
* https://github.com/scipy/scipy/issues/2035
* https://github.com/scipy/scipy/wiki/Proposal:-add-finite-difference-numerical-derivatives-as-scipy.diff
* https://docs.scipy.org/doc/scipy/reference/generated/scipy.misc.derivative.html
* https://en.wikipedia.org/wiki/Automatic_differentiation
* https://en.wikipedia.org/wiki/Finite_difference
* http://mdolab.engin.umich.edu/sites/default/files/Martins2003CSD.pdf
* https://github.com/b45ch1/algopy
* https://github.com/statsmodels/statsmodels/blob/master/statsmodels/tools/numdiff.py