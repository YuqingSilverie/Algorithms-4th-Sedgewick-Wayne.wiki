#Small problems conquered
#####1. Number of inversions
count the number and its index, if (number > index) numOfInversion = number - index;
 
for example the `1 2 3 4 6 5 7 8` the number of inversion is 1 because 6 is in the position of 5, and 6-5 = 1.

##### 2. Copy the pointer of double array instead of the element
I have the following code

```
if (blankrow != 0) {
    		int[][] neighborbrd1 = new int[N][N];
    		neighborbrd1 = originalbrd;
    		neighborbrd1[blankrow][blankcol] = neighborbrd1[blankrow - 1][blankcol];
    		neighborbrd1[blankrow - 1][blankcol] = 0;
    		Board tempbrd = new Board(neighborbrd1);
                tempbrd.toString();

    		brdstack.push(tempbrd);
    	}
```

But the neighbordbrd1 can not be printed out, because in `neighborbrd1 = originalbrd;`I just copy the pointer by using = for double array instead of the actual elements.

######It turns out that make the `neighborbrd` initialization in the if statement is useful and can avoid the same name board because it is a part variable

COPY THE LATEST CODE HERE:

```
if (blankrow != 0) {
        	int[][] neighborbrd = makeCopy();	
    		neighborbrd[blankrow][blankcol] = neighborbrd[blankrow - 1][blankcol];
    		neighborbrd[blankrow - 1][blankcol] = 0;
    		
    		Board tempbrd = new Board(neighborbrd);
    		System.out.println("1: "+neighborbrd[blankrow - 1][blankcol]);
    		System.out.println(tempbrd.toString());
    		brdstack.push(tempbrd);
    	}
```


##### 3. How to copy 2d array?
The double array (2d array) in Java cannot be copied by = because that only copies the reference.
> http://stackoverflow.com/questions/5617016/how-do-i-copy-a-2-dimensional-array-in-java


##### ??4. initialize variables with method

```
private class SearchNode implements Comparable<SearchNode> {
		Board board;
		int moves = 0;
		int priority = board.manhattan();
		SearchNode prevNode;	
```

The priority has problem that `java.lang.NullPointerException`

##### 5. delMin() while get the neighbor boards, where are these previous Node stored?

They will be in memory, will not be deleted. We don't need a stack or queue to store them.

##### 6. Will the same name variable that influence with each other in different IF Statement

No. Will not be influenced! But WHY?

##### ? 7. Another possibility is we have the SearchNode with same Priority(). How could the minPQ() algorithms pick one?

##### 8. Do we have a way to make Queue or Stack in reverse order without use extra memories?

> http://stackoverflow.com/questions/1098117/can-one-do-a-for-each-loop-in-java-in-reverse-order

> http://stackoverflow.com/questions/2102499/iterating-through-a-list-in-reverse-order-in-java

#####?? 9. If we use iterable for Queue and Stack, will it iterable from the end and the beginning?



# Reflections and 
##### If I set all puzzles as solvable, I can get the right solution of the solvable puzzle. It can be considered as a way of DEBUGGING!!!

##### Forgot the blank square situation in get Inversion numbers. Please Write Down our mistakes ever made and recheck them if we are stamped

##### If original puzzle is solvable, there is no way that their neighbors or the neighbors of neighbors become unsolvable puzzle.