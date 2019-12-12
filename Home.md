Welcome to the Ex1 wiki!
This project is about function and can draw them, the type of the function are: Monom , Polynom , Complex Function.

**MONOM:**
The monom forms are:(-/+)ax^b , (-/+)ax or (-/+)a 
 His fields are the coefficent and the power of the polynom.
This class have 3 constructor: one who get string , another who get cofficent and power and the last get a monom.
 She also have the followig functions:
 1. isZero(): this method check if this monom is the zero monom. If his coefficent is zero the method return true else he will false.
2.IsMonom(String s): this method check if the string she get is a frame of monom or not. She check if the coefficent is a Integer and if the power is type of double (if he have , the method will also check if the string have an 'x' in the right place) . the method will return true if is a type of Monon else she will return false.
3.equals(Monom m1): this method check if this Monom and the monom she get is equal.If the coefficent and the power is eaqual the method will  return true else she return false.
4.add(Monom m): the method add this monom to the monom she get just if the coefficient is equal else she throw an exception.
5._ multipy(Monom d):_ the method multiply this method to the monom she get. She  multiply the coefficients and add the powers.
6.derivative(): the method makes a derivative to this polynom.
7._ f(double x) :_ the method put the value she get in the x  of the monom and return the the value of the monom with it.
8.toString(): convert the molynom to a string and rturn it.
9.initFromString(String s): the method build a monom from the string she get. She send the string to the constructor who get a string and return it.
10. copy(): the method copy this monon to a new monom and return it.
11.equals(Object obj) : the method get an object  and check if is a type of monom. If is not a type of monom She return false else she check if the coefficent and the power is equal. if the are equals she return true if the are not equal she return false.
The monom class have also getters and setters for the cofficent and power.

***Polynom:***
This object realizing  by ARRAYLIST of monoms.
1._ Polynom():_this constractor doesn’t get eneything and build an empty polynom.
2._ Polynom(String s) :_this constractor ger a String and build poynom from this string by Recpolynom function.
3._ RecPolynom(String s):_this function get a string and need to 
check if the string is from the fram of a polynom and build it if is it.
Polynom from a String such as:{"9", "2x^5-6", "(5)(-1x+x^7)", "(3-x^4-5)((8-x+2x^6-3x^5)-(9.7x-3.1))"}
This function use the function IsMonom (of monom object) to check evey monom she have.
4._f(double x):_this function get a double number , calculating and return the value of the polynom with the number.         5. _add(Polynom_able p1):_this function is adding polynom_able to this polynom
she adding every monoms that have equals power and if there is no equals power to the power of the monom in the polynom able she adding it to the polynom as new monom(by adding function of monom). 
6._add(Monom m1):_this function is adding Monom to this polynom she adding to monom the alredy exist ,if she found the power are equals and if not  she adding (adding the coefficients) it to the polynom as new monom to the end of the polynom(arrayList)(by adding function of monom).
 7._substract(Polynom_able p1):_this function is substracting polynom_able with this polynom.
She multipay the polynom able with Monom.Minus1 and the do adding between the this polynom and the polynom able.  
8._ multiply(Monom m1):_this function multyplay this polynom with the monom she get.
The multiplication done by multyplay every monom in the polynom with the monom she get(the multiplication of the coefficients and plusing the powers)
9._multiply(Polynom_able p1):_this function using copy function.
she copy the polynom able and pass on him with iterator and passing over the this polynom’s monoms and  multyplay between them.
10._equals(Polynom_able p1):_this function get polynom able and check and return true if the polynom equals to this polynom, if not return false.She using the equals function of monom.
11._equals(Object obj):_this function get polynom able and check and return true if the object that can be just polynom(or monom)and check if it’s equals to this polynom, if not return false.She using the equals function of monom.
12._isZero():_this function check if this polynom is zero polynom by passing the polynom and check if evey monom is the Zero Monom.
13._ copy():_creates a deap copy of this Polynom 
14._ derivative():_We will go over with an iterator on the activated polynomial and each monom is sent to the monom derivative function..
15._area(double x0, double x1, double eps):_According to the Math condisions, the calculation of the integral area is by division into small sections up to Epsilon And connecting all areas together. We split the section from x0 to x1 into small sections and returned the area connection. if x0>x1 she swap them.
16._ toString():_returns a string that represent our Polynom: In this function we had to handle some problems such as: if the prefix is non-minus then before adding the monom to the string representing the answer, we will add a plus before,if the prefix is minus we will add the monom as is. also if the power is 0/ 1 the string include the power.if the coefficient of the monom is 0, the function will add it to the answer stirng as ‘0’.
17._sort():_We sorted by the compare function in the Comparator class to sort by power from the big power to the smallest power. 
18._init from string(String s):_gets a string and  check if it polynom and if yes returns a Polynom.

***Complex Function:***
This class represents a ComplexFunction.
The frame of the Complex function: the operation is the head/father and the function is the children (right and left) if there is no operation (in this case : the string is a Monon or polynom) the operation will be None if there is no operation and just one function (in this case : the string is a Monon or polynom) the operation will be None and the f will be in the left
This class have 5 constructors: an empty constructor , one who get a Polynom , one who get a function , another who get operation and 2 functions and the last constructor get 2 functions and string who represent the operation.
She also have the followig functions:
1.findOp(String s): the method get a string and find the operation in the string. she return a new string just with the operation.
2.leftSide(String s , int i): the method  get a string and the index she need to start check the left side of the complex function. she a new string with the left side of the complex function.
3.rightSide(String s): the method  get a string and return the right side of the complex function in new string.
4._initFromString(String s):_the function get a string and if it is a complexFunction she build it this function use IsCF to check whitch frame of complex function she, and Polynom\Monom initFromString to build it.
5._IsCF(String s):_this function get a string and help the initfromstring function to check if the string she get is in the frame of complex function. if yes she will return true else she return false.
6._checkingOp(String tempO):_the method get a string and return which operation it is (from the enum), if the string it's not one of the legal operation she return the ERROR operation.
7.f(double x): get an 'x'  calculate and return  the value of the Complex_Function for all the operation she have .
8.plus(function f1): the method get a function and  update the complex function this complex function will be the left ,the op update to be plus and f1 update to be the right. if the right is null we just update the left side and the opreration.
9.mul(function f1): the method get a function and  update the complex function this complex function will be the left ,the op update to be mul and f1 update to be the right. if the right is null we just update the left side and the opreration.
10._div(function f1):_the method get a function and  update the complex function this complex function will be the left ,the op update to be divid and f1 update to be the right. if the right is null we just update the left side and the opreration.
11.._max(function f1):_the method get a function and  update the complex function this complex function will be the left ,the op update to be max and f1 update to be the right. if the right is null we just update the left side and the opreration.
12._min(function f1):_the method get a function and  update the complex function this complex function will be the left ,the op update to be min and f1 update to be the right. if the right is null we just update the left side and the opreration.
13._comp(function f1):_the method get a function and  update the complex function this complex function will be the left ,the op update to be min and f1 update to be the right. if the right is null we just update the left side and the opreration
14.left(): return the left side of the complex function.
15.right(): return the right side of the complex function.
16.toString(): convert the complex function to a string and return it.
17._copy():_the method copy this complex function to a new complex function and return it.
18._equals(Object obj):_this func take the object and check what kind of object it is, she get just the type of object : Polynom, Monom, ComplexFunction . first of all she check if this looke like the object she get (by to string) and if not she check if F(x) is equal between (-100,100) .If  it looks the same or its equals for the all range the func return true else it return false.

****Function_GUI:****
This class draw our functions, to read functions from file ,read from file and build a collection of function, and to save our collection of fuctions into a file.
The function:
1)initFromFile()– Init a new collection of functions from the file she reading ,each function use toString() function.
2)saveToFileB()– Save all the functions in the collection she have to the given file ,each function  use initFromString() function.
3)drawFunctions()- function that draws all the functions in the collection in a GUI window.
Using the given parameters for the GUI window, the range and resolution.
4)drawFunctions()– gets String ‘jsonfile’, function that draws the functions in a GUI window using the given prameter JSON file.
