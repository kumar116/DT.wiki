# Data Structures (cs251)
##Linked List

**Use**
+ addToHead(T data) - Add any generic data to the head of the list
+ addToTail(T data) - Add any generic data to the tail of the list
+ contains(T data) - Search for the first occurrence of data in the list
+ remove(T data) - Remove the first occurrence of data in the list
+ remove(T data, boolean all) - Set boolean to true to remove all occurrences of the data in the list
 
**Notes**

You can add an item to a LinkedList using addToTail(T data). This function uses recursion to add an element to the list. The time complexity of such an algorithm is O(n) because it inserts the element at the tail of the list.

![Plot of LinkedList when using recursion](https://github.com/kumar116/cs251/blob/master/LinkedList/plot_ll_recursion.png?raw=true "Plot of LinkedList when using recursion")

**Recursion should never be used in LinkedList. It's easy to write a recursive function for LinkedList but it can also result in the problem of Stack Overflow over large n.**

We can use a similar function to add called as addToHead(T data). This function runs in O(1) time. It inserts the element at the top of the list.

![Plot of LinkedList when using simple O(1) insertion](https://github.com/kumar116/cs251/blob/master/LinkedList/plot_ll_loop.png?raw=true "Plot of LinkedList when using simple O(1) insertion")

This is how java's LinkedList also works. It inserts the element at the top of the head. Following is the plot of time it takes to insert an element as the List continues to grow using java.util.LinkedList. It's comparable to the graph above.

![Plot of LinkedList when using java.util's LinkedList](https://github.com/kumar116/cs251/blob/master/LinkedList/plot_ll_java.png?raw=true "Plot of LinkedList when using java.util's LinkedList")

Searching and deletion on the other hand takes O(n) time on LinkedList as it has to go through each list to compare and find the element. Deletion takes help of searching to find and delete the element.
