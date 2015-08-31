#Deque

#RandomizedQueue
######1. for `Math.random()` when dealing with integer, you can just use `(int)(Math.random()*range) `rather than adding `Math.floor(Math.random()*range))`. And the random() given from 0.0 inclusive and 1.0 exclusive.

see detailed explanation from http://stackoverflow.com/questions/7961788/math-random-explained
```
int randomWithRange(int min, int max)
{
   int range = (max - min) + 1;     
   return (int)(Math.random() * range) + min;
}
```
######2. To initialized an array, define it at the beginning and initialized in constructor.
```
public class RandomizedQueue<Item> implements Iterable<Item> {
	private ArrayList<Item> ar;
	// construct an empty queue
	public RandomizedQueue()  {
	  // create an empty queue
           this.ar = new ArrayList<Item>();
        }		
}
```
this.ar.remove(rdm);
```

#####3. 