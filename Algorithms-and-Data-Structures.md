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

* counter = 1
* While currentNode != null
    * if counter == 1 save the current node as the sublist root
    * if(counter == k) the sublist end has been reached
        * save the next node (to reatach the reversed list to after)
        * detach the current node from the list by setting its next reference to null
        * reverse the list with a method that receives a list head and reverses til it reaches a null reference
        * attach the result to the main list 
    * move to the next node with currentNode = currentNode.next

Also the first reversal will produce the main list final head so that should be saved as well.  
When a sublist is reatached the tail of this list also has to be saved to allow the next sublist to reatach to it after it reverses.

The method to reverse a list is the following:

```java
//returns the root of the reversed list
public static <E> Node<E> reverseList(Node<E> list) {
    Node<E> root = list;
    list = list.getNext();
    root.setNext(null);

    while (list != null) {
        Node<E> next = list.getNext();
        list.setNext(root);
        root = list;
        list = next;
    }

    return root;
}
```

This approach poses a problem, the list needs to be transversed twice. This can be done in one time too, implemented after. Instead of calling the `reverseList` method they can be reversed as they are transversed.

The working code, passing every test so far, can still have improvements, with the complexity for instance:

```java

    public static <E> Node<E> reverseKFromKElements(Node<E> list, int k) {
        if (list == null) {
            throw new InvalidParameterException("The parameter list cannot be null.");
        }

        if (k < 0) {
            throw new InvalidParameterException("The parameter k cannot be less than zero.");
        }

        //single element list
        if (list.getNext() == null) {
            return list;
        }

        int kCounter = 1;

        Node<E> previousSublistTail = null,
                currentSublistRoot = null,
                listHead = null;

        do {
            //first element of the sublist
            if (kCounter == 1) {
                currentSublistRoot = list;
            }

            Node<E> next = list.getNext();

            if (kCounter++ >= k || next == null) {
                kCounter = 1;

                Node<E> sublistTail = currentSublistRoot;
                list.setNext(null);
                currentSublistRoot = reverseList(currentSublistRoot);

                //first sublist root has to be saved to return the new reversed list
                if (listHead == null) {
                    listHead = currentSublistRoot;
                }

                //first sublist wont have a tail to attach the root to
                if (previousSublistTail != null) {
                    previousSublistTail.setNext(currentSublistRoot);
                }

                previousSublistTail = sublistTail;
                sublistTail.setNext(next);
                currentSublistRoot = list;
            }
            list = next;
        } while (list != null);

        return listHead;
    }
```
[Solution](https://github.com/baltasarb/notes/tree/master/algorithms-and-data-structures/algorithms-and-data-structures-java/src/main/java/list_manipulation/reverse_k_from_k_elements)