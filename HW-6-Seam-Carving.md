Read the requirement carefully, like "current picture" means you have to change the current picture after removing seam

The way to initilize your new picture and change it to current one.

When additional index++ in your loop, make sure about the boundary. They are very likely to still increase on the last element, which makes errors.