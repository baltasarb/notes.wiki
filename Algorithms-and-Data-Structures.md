# Table of Contents

* [Exercises](#exercises)

# Exercises

* [List Manipulation](#list-manipulation)

## List Manipulation

### <b>1) </b> 
<b>Implement the static method:  </b>

```java
public static <E> Node<E> reverseKFromKElements(Node<E> list, int k)
```
<b>That receives a simply linked list named list (non circular, without sentinel) and inverts its order from k to k elements.  
Assume that each object of type Node<E> has two fields: a value and a reference called next.
For instance:  
With the list  {1,2,3,4,5,6,7,8} and k = 3 the method should transform it to {3,2,1,6,4,8,7}.</b>

Considered parameter contraints  
Because the problem makes no mention of exceptional cases i considered the following regarding the parameters of the method:
* If the parameter `list` is null an invalid parameter exception should be thrown. 
* If the parameter `k` is less than zero an invalid parameter exception should be thrown. 
* Should `k` be equal to zero then the received list should remain unaltered. 

Tests 

I decided to start by the tests to better understand the problem at hand and how to solve it. The following tests were made:   
* Test with a null `list` as a parameter and expect an exception to be thrown.
* Test for a negative `k` as a parameter and expect an exception to be thrown.
* Test for `k` equal to zero and expect an unaltered list.
* Test for a single element `list`.
* Test for a two element `list`.
* Test for a `list` with more than three elements.
* k smaller / bigger than list, k % list size == 0 and!= 0

Solution

The first solution that popped into my head was: 
* Transverse the list 
    * Add the current node to some form of stack `while counter < k`.
    * When `counter == k` 
        * reverse the saved sublist 
        * add it to the original list

This solution seemed the easiest, but poses a problem, the list will have to be tranversed once to get the sublist onto the stack, and then the stack will have to be transversed aswell to reverse the sublist, this is done by changing the node references inside it.

As i have not played with lists in a while I will implement it not the less.

[Solution](https://github.com/baltasarb/notes/blob/master/algorithms-and-data-structures/algorithms-and-data-structures-java/src/main/java/list_manipulation/ReverseKFromKElements.java)