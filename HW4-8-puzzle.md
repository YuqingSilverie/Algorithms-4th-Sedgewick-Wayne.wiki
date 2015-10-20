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

# Problems in test files
##### Consider null object in constructor function!

Should have the Exception() if the Board is null. We can search for exception in the requirement page to check if we have write all exceptions. But for the initialization of null, it should be wrote in constructor.

Test incorrect is this:
```
Test 12: Test equals():
  *  reflexive
  *  symmetric
     java.lang.ClassCastException: Board cannot be cast to [[I
          at Board.equals(Board.java:141)
          at BoardWrapper$8.call(BoardWrapper.java:80)
          at BoardWrapper$8.call(BoardWrapper.java:78)
          at java.util.concurrent.FutureTask.run(FutureTask.java:266)
          at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
          at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
          at java.lang.Thread.run(Thread.java:745)
  *  argument is a string
  *  argument is an object
  *  argument is null
  *  argument is a board of different dimensions
 ==> FAILED

```
The Code should be this:
```
public Board(int[][] tiles) {
		if (tiles == null)
			throw new java.lang.NullPointerException();
		N = tiles.length; // get the size of the board
		brd = new int[N * N];
		int x = 0;
		for (int i = 0; i < N; i++)
			for (int j = 0; j < N; j++)
				brd[x++] = tiles[i][j];
	}
```


##### Improve the algs because Priority Queue has TOO MUCH node, and calls too many insert() in PQ

The test error is this:
```
Test 2: Measure number of insert() calls to priority queue
--------------------------------------------------------------------------------
        file            student      reference    student/ref
--------------------------------------------------------------------------------
    puzzle16.txt           474           120          3.95          FAILED
    puzzle17.txt          2034           263          7.73          FAILED
    puzzle20.txt         17251           760         22.70          FAILED
    puzzle21.txt        222380          1378        161.38          FAILED
    puzzle22.txt        224357          1542        145.50          FAILED
    puzzle23.txt        680318          2690        252.91          FAILED
--------------------------------------------------------------------------------
 ==> FAILED

```
Improvement： During the neighboring function, avoid inserting board that already have.

But traverse every node in PQ cost time and memory. We just check the parentNode and the prevNode of parentNode. Look the second if statement in the for loop. We check the parentNode's previous node to avoid duplicate insert in the PQ.
```
        /**
	 * Return the neighbor SearchNode in a stack
	 * @param parentNode find the neighbors of this node
	 * @return all neighbor nodes as SearchNode except the parent node of the anchor node
	 */
	private Stack<SearchNode> findNbrSearchNode(SearchNode parentNode) {
		Iterable<Board> stackNbrBoards = new Stack<Board>();
		stackNbrBoards = parentNode.board.neighbors();
		Stack<SearchNode> stackSearchNodes = new Stack<SearchNode>();
		
		for (Board nb : stackNbrBoards) {
			if (nb == initialBoard) {
				continue;
			}
			if (parentNode.prevNode != null && parentNode.prevNode.board.equals(nb)) {  
				 continue;
			}
			SearchNode tempSearchN = new SearchNode(nb, parentNode);
			 stackSearchNodes.push(tempSearchN);
		}
		return stackSearchNodes;
	}
```
以上也不够好，没必要check nb==initialBoard因为它的neighbor board不可能等于它自己。看For loop应该如下
```
for (Board nb : stackNbrBoards) {
 if (parentNode.prevNode != null && parentNode.prevNode.board.equals(nb)) { //avoid some duplicates in PQ  
	continue;
 }
 SearchNode tempSearchN = new SearchNode(nb, parentNode);
 stackSearchNodes.push(tempSearchN);
}
```