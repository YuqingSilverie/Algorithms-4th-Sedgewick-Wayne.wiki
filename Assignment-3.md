#Questions to be solved:
######1. Different requirement of slopeTo(): 
This comes from the checklist Q&A:

_My program fails only on (some) vertical line segments. What could be going wrong? Are you dividing by zero? With integers, this produces a runtime exception. With floating-point numbers, **1.0/0.0 is positive infinity** and **-1.0/0.0 is negative infinity**. You may also use the constants Double.POSITIVE_INFINITY and Double.NEGATIVE_INFINITY._

This is comes from the description of slopeTo():

_The slopeTo() method should return the slope between the invoking point (x0, y0) and the argument point (x1, y1), which is given by the formula (y1 − y0) / (x1 − x0). Treat the slope of a horizontal line segment as positive zero; **treat the slope of a vertical line segment as positive infinity**; treat the slope of a degenerate line segment (between a point and itself) as negative infinity._

* How to use positive zero?
* both -1.0/0.0 and 0.0/0.0 are treated as Negative infinity? 