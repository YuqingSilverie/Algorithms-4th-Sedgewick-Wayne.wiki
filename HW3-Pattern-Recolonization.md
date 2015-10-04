#Description Questions about Pattern Recolonization Assignment 3 Homework 3 in Algorithm 4th ed:

######1. (solved)Different requirement of slopeTo(): 
This comes from the checklist Q&A:

_My program fails only on (some) vertical line segments. What could be going wrong? Are you dividing by zero? With integers, this produces a runtime exception. With floating-point numbers, **1.0/0.0 is positive infinity** and **-1.0/0.0 is negative infinity**. You may also use the constants Double.POSITIVE_INFINITY and Double.NEGATIVE_INFINITY._

This is comes from the description of slopeTo():

_The slopeTo() method should return the slope between the invoking point (x0, y0) and the argument point (x1, y1), which is given by the formula (y1 − y0) / (x1 − x0). Treat the slope of a horizontal line segment as positive zero; **treat the slope of a vertical line segment as positive infinity**; treat the slope of a degenerate line segment (between a point and itself) as negative infinity._

* How to use positive zero?
* both -1.0/0.0 and 0.0/0.0 are treated as Negative infinity? 

###### Solution: both y1 < y2 and y1 == y2 when x1 == x2 use Negative infinity 


#Java Programming Problems Met:about Pattern Recolonization Assignment 3 Homework 3 in Algorithm 4th ed:
#####1. (solved) What is Comparator SLOPE_ORDER
I learned from the following link:
> http://stackoverflow.com/questions/24829635/does-arrays-sortpointsbyslope-p-slope-order-depend-upon-what-pointsbyslope

######Solution: any point as p0 is okey because in comparason, p1 p2 really matters, not p0;

#####2. (solved)How to use Comparator SLOPE_ORDER? MUST Use after a specific point
> http://www.cnblogs.com/xudong-bupt/p/3168618.html

Should use the rewrite Comparator as following statements

1.  `public static<T> void sort(T[] a，Comparator c) ` 根据指定比较器产生的顺序对指定对象数组进行排序。

2. `public static<T> void sort(T[] a，int fromIndex，int toIndex，Comparator c) ` 根据指定比较器产生的顺序对指定对象数组的指定范围进行排序。　

######SOLUTION:MUST Use after a specific point

#####3. (solved)How to deal with Iterator? 
######Solution: Use STACK or QUEUE!
for this assignment, we should use `private Queue<PointSequence> segQueue; or Stack<PointSequence>` to achieve the iterate functions. So, we need `private PointSequence pointseg;` to provide the PointSequence data type to the Stack or Queue;

Remember to initialize them!
```
segQueue = new Queue<PointSequence>();
pointseg=new PointSequence(pointArray);
```
pointArray is the data type of PointSequence, they are point arrays！


#Readme.txt for Homework 3 Pattern Recolonization in Algorithms 4ed Princeton Coursera

/******************************************************************************
 *  Pattern Recognition readme.txt template
 *****************************************************************************/

Name:             Yuqing 
NetID:            **
Precept:          

Partner name:     
Partner login:    
Partner precept:

Hours to complete assignment (optional): 14 hours



/******************************************************************************
 *  Step 1.  Explain *briefly* how you implemented brute force.
 *           Describe how you implemented compareTo() and the
 *           slopeTo() methods in the Point data type.
 *****************************************************************************/

compareTo() in Point data type: 

	We return 0 if this.Point and that.Point are the same point. We compare
them by checking their y values and their x values. If this.y < that.y or this.x
< that.x when this.y == that.y, the return will be -1 to indicate that this.point is
smaller than that.point. In other circumstances, we return 1 which means this.
point is larger than that.point. In summary, the one in the position of left
bottom to the other one will be considered smaller.


slopeTo() in Point data type:

	slopeTo() are devided by two cases mainly, based on whether x1 == x2.
If yes, we give Positive_Infinity to the vertical lines and give Negative_Infinity
to the point and itself (y1 == y2).If x1 != x2, we return a Positive_Zero to the horizontal
lines (y1 == y2), and for other general conditions, we return the slope.


Brute force:

	In Brute, I use three nested for loop to get three points (a b c), which will form two
segments(ab bc), then check their slopes to see if they can form to one segment(abc). If yes,
use another for loop to find the 4th point(d) and see if the third segment(cd) have the
same slope with one of the other two (e.g. check slope of cd and bc). If the two
segments (ab bc) have different slope, we moved to the next element without
searching for the 4th point(d).    

	In the end, if we find the same slope of each three segments, that means
 we have four points in a line, we make these four point as PointSequence data 
structure and enqueue it to the Queue.



/******************************************************************************
 *  Step 2.  Explain *briefly* how you implemented the sorting solution.
 *           What steps did you do to avoid printing permutations
 *           and subsegments?
 *****************************************************************************/

	My copy of original point array is called CP here. For each point p in CP, 
I will do a calcollinear() method to find the segments contained p, and enqueue 
them to the final result segQueue. So, roughly, I have three parts to finish this work. 

	First, sorting the CP by SLOPE_ORDER, find the begin index and finish index of each segment.

	Second, put the points in the point[] data structure and then to PointSequence data structure 'pointseg'

	Third, check if the PointSequence 'pointseg' is smaller than minLength, 
if not, check every PointSequence that already in segQueue to see if 'pointseg' 
is already existed. If not, enqueue it to segQueue.


	To avoid Permutations, I will give a natural sort of the 'pointseg', so
segments composed by same points will be stored by natural order, so they are 
same. Before enqueue to the segQueue, I can check if the segment (PointSequence)
is already in the segQueue by calling compareTo(PointSequence that) method.

	To avoid sebsegments, for each point p, I sort the array by SLOPE_ORDER
of p, so that points having the same slope with p will be put together. So I just
find the begin index and end index for these points that have the same slope.
Till now, all points in this segment have been found. Before enqueue it to the
segQueue, all these points will be sorted by natural order, then we find the begin
and end point easily;therefore, there is no subsegment exists.



/******************************************************************************
 *  Empirical    Fill in the table below with actual running times in
 *  Analysis     seconds when reasonable (say 180 seconds or less).
 *               You can round to the nearest tenth of a second.
 *
 *  Estimate (using tilde notation) the running time (in seconds) of
 *  your two main functions as a function of the number of points N.
 *
 *  Explain how you derive any exponents.
 *****************************************************************************/

    
      N       brute       sorting
 ---------------------------------
    150
    200
    300
    400
    800
   1600
   3200
   6400
  12800


Brute:    ~

Sorting:  ~




/******************************************************************************
 *  Theoretical   Give the order of growth of the worst-case running
 *                time of your programs as a function of N. Justify
 *                your answer briefly.
 *****************************************************************************/

Brute:

Sorting:



/******************************************************************************
 *  Known bugs / limitations. For example, if your program prints
 *  out different representations of the same line segment when there
 *  are 5 or more points on a line segment, indicate that here.
 *****************************************************************************/



/******************************************************************************
 *  Describe whatever help (if any) that you received.
 *  Don't include readings, lectures, and precepts, but do
 *  include any help from people (including course staff, lab TAs,
 *  classmates, and friends) and attribute them by name.
 *****************************************************************************/

TA Lucas told me to use Stack to achieve the Iterable<PointSequence> property.

TA Hoang helped me with optimizing my data structure in the following aspect:

	To store the points that can form one segment, I first use ArrayList<Point>
because it can be resize if points added. But to natural sort it, I have to 
change it back to Point[], which is very bothering. Hoang gave me the idea that
record the first and the last index of the points' position, and then create 
Point[] after that, because at that time, we know the size of Point[] already.

	To comparing the just got PointSequence 'pointseg' with PointSequences
 already in segQueue, I don't know how to get item in queue without destroy it.
So I use tempps = segQueue.dequeue() and enqueue() after comparison. Hoang told
me I can use enhanced for loop (PointSequence seg: segQueue) to reach every item
without destroy the segQueue.

	Another aspect will be describe in the following question: 
Describe any serious problems you encountered. 


/******************************************************************************
 *  Describe any serious problems you encountered.                    
 *****************************************************************************/

	First, the requirement and checklist of slopeTo() return values have to be read very
carefully. I didn't pay enough attention on that and in FastCollinear, after 
SLOPE_ORDER sorting by p, my p often randomly located in the array, not in the 
first place. And that brought me very complicated algorithm to solve this problem.
TA Hoang told me it may be the slopeTo() problem and he helped me with these return values.

	Second, My calCollinear() in FastCollinearPoint have three main steps 
(been stated in Step 2 question)to
finish the function, which makes 60 lines of code and very bad readibility.
However, if partite them into different methods, the code in additional private 
methods are just 'if 'and 'while' statments; besides, we will have more class-level 
parameters to transfer between these methods, which increase the memory. 

So should I partite them?


/******************************************************************************
 *  If you worked with a partner, assert below that you followed
 *  the protocol as described on the assignment page. Give one
 *  sentence explaining what each of you contributed.
 *****************************************************************************/

I have no partner in this assignment






/******************************************************************************
 *  List any other comments here. Feel free to provide any feedback   
 *  on how much you learned from doing the assignment, and whether    
 *  you enjoyed doing it.                                             
 *****************************************************************************/

The problem we discussed in Lab seems very misleading in FastCollinearPoint,
because we can avoid anagrams and substring problem in the very beginning, 
 
But that is a valuable experience because we get to the best algorithm step-by-step.
I like this kind of questions in discussion very much.

We have a suggested Programming challenge ---- RunIdentifier class in checklist,
this helped me a lot with the fast algorithm. If this is not offered, I might not 
come up with this algorithm. **Checklist should be read very carefully and read it**
**before, during and after finish the main code. **