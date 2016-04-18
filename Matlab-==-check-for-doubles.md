CC says: Shafiul, please rewrite this page in a more formal style, to avoid confusion. For example:
* C could just be a variable name or indicate code in the C language.
* An operator can mean different things in different programming languages and yet something else in logic. So please be specific about the language you are referring to when using an operator.
* Also do not use unnecessary abbreviations. I guess `ans` stands for answer, but such guess work is just confusing.

Shafiul says: I am sorry for creating confusion. I actually copy-pasted the beginning part (the text under heading "From Matlab Documentation") from their site, that's why I did not change any text. Now I am adding more details to avoid any ambiguity.

## From Matlab [documentation](http://www.mathworks.com/help/matlab/ref/eq.html#bt2klek-3):

Following text is taken from Matlab web [site](http://www.mathworks.com/help/matlab/ref/eq.html#bt2klek-3). The code that are executed in Matlab command line (an interpreter which evaluates the code instantly and saves answer of any expression in an variable named `ans`. Any code run in the interpreter is in bold font, and result from the interpreter is in italic font. Code is in Matlab language.

The code `C = 0.5-0.4-0.1` performs the arithmetic operation and stores the result in a variable named `C`. Arithmetic equality check between two expressions (in our case, checking whether resulting floats from two expressions are equal) are done using the `==` operator, which returns boolean result (0 or 1).

Quote begins:

> Some floating-point numbers cannot be represented exactly in binary form. This leads to small differences in results that the == operator reflects.

> Perform a few subtraction operations on a floating-point number and store the result in C.

> **`C = 0.5-0.4-0.1`**

> _C =_

>   _-2.7756e-17_

> Intuitively, C should be equal to exactly 0. Its small value is due to the nature of floating-point arithmetic.

> Compare C to 0 for equality.

> **`C == 0`**

> _ans =_

>     _ 0_

> Compare floating-point numbers using a tolerance, tol, instead of using ==.

> **`tol = eps(0.5);`**
> **`abs(C-0) < tol`**

> _ans =_

>      _1_

> The two numbers, C and 0, are closer to one another than two consecutive floating-point numbers. They are essentially equal.

## Related Materials

* [eps](http://www.mathworks.com/help/matlab/ref/eps.html)
* [One discussion](https://www.mathworks.com/matlabcentral/newsreader/view_thread/66553)
* [One implementation](http://www.mathworks.com/matlabcentral/fileexchange/11305-springlab/content/IsNear.m)

## Discussion

We will need to compare floats with tolerance limit as demonstrated in the code above, once we start to get inequality in values (for running simulations with different configurations). For example, let `x = 13 + eps(13.0)`, here `x` is the next floating point number after 13 - greater than 13 in terms of magnitude. When checking equality between 13 and `x`, Matlab is able to report that these two are not equal. Value of `x` is `13.00000000000000177636`.

Now if we want to consider both 13 and `x` to be equal (since difference between them is too small), then we may start using a tolerance.

However, for the time being I think we do not need that. Because for the models I am generating now, I am checking equality using _normally_, and did not find any inequality so far. As I understand, we only need to use tolerance when we get an inequality.

In other words, Matlab is more stringent than us in terms of determining if two floats are unequal. This works in our favour as we try to find inequality in values.