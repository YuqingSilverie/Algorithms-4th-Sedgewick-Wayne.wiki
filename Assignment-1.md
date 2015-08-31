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