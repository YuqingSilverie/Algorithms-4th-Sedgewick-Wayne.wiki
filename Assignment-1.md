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

#####3. 

#Client Subset
######？？1. 为什么iterator()可以这样写
```
public Iterator<Item> iterator()
    {
        return new ListIterator();
    }
public ListIterator()
        {
            // clone the queue
            this.iterableQueue = new ArrayList<Item>(queue);
        }
```


######？？2.输入string有三种方法有何不同
第一种：
```
while (!StdIn.isEmpty()) {
			String item = StdIn.readString();
			if (!item.equals("-"))
				rq.enqueue(item);
			else break;
        }
```
第二种
```
while (!StdIn.isEmpty()) {
      rq.enqueue(new String(StdIn.readString()));
}
```

######？？3. 参数k的input
```
int k = Integer.parseInt(args[0]);
```
在eclipse不可用,在eclipse只能用
```
int k = StdIn.readInt(); 
```
