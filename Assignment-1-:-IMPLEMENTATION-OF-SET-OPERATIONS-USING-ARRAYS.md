
## PROBLEM STATEMENT:
Implement set operations using arrays and perform union, intersection, difference, symmetric difference.

OBJECTIVE:
During assignment students will be able to:
•	Learn the concept of single dimensional array 
•	Learn the concept of pointer to array.
Prerequisites:
Data Structures to be used: Array
Concepts to be used: - Set operations like union  intersection, difference, symmetric difference

Input :1.   Number of elements to be stored in array as set A.
		  2.   Elements of the array i.e. Set A.
  3.   Number of elements to be stored in array as set B.
		  4.   Elements of the array i.e. Set B.

 Output:  Display the results for following set operations.
1.	UNION  of A & B i.e. A  B
2.	INTERSECTION of A & B i.e. A  B
3.	DIFFERENCE  between A & B i.e. A – B
4.	DIFFERENCE  between B & A i.e. B – A
5.	SYMMETRIC DIFFERENCE between A & B i.e. 
(A  B) – (A B)OR (A – B)  (B – A)

## THEORY:
# Relevant Theory / Literature Survey:  
# Arrays	
Array types in C are always one-dimensional and, traditionally, of a fixed, static size specified at compile time. (The more recent "C99" standard also allows a form of variable-length arrays.) However, it is also possible to allocate a block of memory (of arbitrary size) at run-time, using the standard library's malloc function, and treat it as an array. C's unification of arrays and pointers (see below) means that true arrays and these dynamically-allocated, simulated arrays are virtually interchangeable. Since arrays are always accessed (in effect) via pointers, array accesses are typically not checked against the underlying array size, although the compiler may provide bounds checking as an option. Array bounds violations are therefore possible and rather common in carelessly written code and can lead to various repercussions: illegal memory accesses, corruption of data, buffer overrun, run-time exceptions, etc.
C does not have a special provision for declaring multidimensional arrays, but rather relies on recursion within the type system to declare arrays of arrays, which effectively accomplishes the same thing. The index values of the resulting "multidimensional array" can be thought of as increasing in row-major order.
Array↔pointer interchangeability
A distinctive (but potentially confusing) feature of C is its treatment of arrays and pointers. The array-subscript notation x[i] can also be used when x is a pointer; the interpretation (using pointer arithmetic) is to access the (i+1)th of several adjacent data objects pointed to by x, counting the object that x points to (which is x[0]) as the first element of the array.
Formally, x[i] is equivalent to *(x + i). Since the type of the pointer involved is known to the compiler at compile time, the address that x + i points to is not the address pointed to by x incremented by i bytes, but rather incremented by i multiplied by the size of an element that x points to. The size of these elements can be determined with the operator sizeof by applying it to any dereferenced element of x, as in n = sizeof *x or n = sizeofx[0].
Furthermore, in most expression contexts (a notable exception is sizeofarray), the name of an array is automatically converted to a pointer to the array's first element; this implies that an array is never copied as a whole when named as an argument to a function, but rather only the address of its first element is passed. Therefore, although C's function calls use pass-by-value semantics, arrays are in effect passed by reference.
The number of elements in a declared array a can be determined as sizeof a / sizeofa[0].
An interesting demonstration of the interchangeability of pointers and arrays is shown below. The four assignments are equivalent and each is valid C code. Note how the last line contains the strange code i[x] = 1;, which has the index variable i apparently interchanged with the array variable x. This last line might be found in obfuscated (Unclear) C code.
/* x designates an array */
x[i] = 1;
*(x + i) = 1;
*(i + x) = 1;
i[x] = 1; /* strange, but correct: i[x] is equivalent to *(i + x) */
However, there is a distinction to be made between arrays and pointer variables. Even though the name of an array is in most expression contexts converted to a pointer (to its first element), this pointer does not itself occupy any storage. Consequently, you cannot change what an array "points to", and it is impossible to assign to an array. 
# Memory management
One of the most important functions of a programming language is to provide facilities for managing memory and the objects that are stored in memory. C provides three distinct ways to allocate memory for objects:
•	Static memory allocation: space for the object is provided in the binary at compile-time; these objects have an extent (or lifetime) as long as the binary which contains them is loaded into memory 
•	Automatic memory allocation: temporary objects can be stored on the stack, and this space is automatically freed and reusable after the block in which they are declared is exited 
•	Dynamic memory allocation: blocks of memory of arbitrary size can be requested at run-time using library functions such as malloc from a region of memory called the heap; these blocks can be subsequently freed for reuse by calling the library function free
These three approaches are appropriate in different situations and have various tradeoffs. For example, static memory allocation has no allocation overhead, automatic allocation has a small amount of overhead during initialization, and dynamic memory allocation can potentially have a great deal of overhead for both allocation and deallocation. On the other hand, stack space is typically much more limited and transient than either static memory or heap space, and dynamic memory allocation allows allocation of objects whose size is known only at run-time. Most C programs make extensive use of all three.
Where possible, automatic or static allocation is usually preferred because the storage is managed by the compiler, freeing the programmer of the potentially error-prone hassle of manually allocating and releasing storage. Unfortunately, many data structures can grow in size at runtime; since automatic and static allocations must have a fixed size at compile-time, there are many situations in which dynamic allocation must be used. Variable-sized arrays are a common example of this.

ALGORITHM/ PROCEDURE: 

Set Operations:
Union(AUB): Union(A,B,C)
             Store Set size at 0th& actual elements from 1st position of an array. 
             Set Elements store in array  A& B. 
             Result of AUB store in  Array C.      
1.	Repeat step 2 for I = 1 to A[0]:
2.	Set C[I ] = A[I].
3.	Set K = I.
4.	Repeat steps 5 to 7 for I = 1 to B[0]:  
5.	Repeat step 6 for J = 1 to A[0]:
6.	If B[I] = = A[J], then break.
7.	If  J> A[0],  then  Set C[K] = B[I] , K = K + 1.
8.	Return.

Intersection(A^B): Intersection(A,B,C)
                      Store Set size at 0th& actual elements from 1st position of an array. 
                      Set Elements store in array  A& B. 
                      Result of A^B store in  Array C.      
1.	Repeat steps 2 to 3 for I = 1 to A[0]:  
2.	Repeat step 3 for J = 1 to B[0]:
3.	If A[I] = = B[J], then  Set C[K] = A[I] , K = K+1.
4.	Return.



Difference(A-B): Difference(A,B,C)
                    Store Set size at 0th& actual elements from 1st position of an array. 
                    Set Elements store in array  A& B. 
                    Result of A-B store in  Array C.      
1.	Repeat steps 2 to 4 for I = 1 to A[0]:  
2.	Repeat steps 3 to 4 for J = 1 to B[0]:
3.	If A[I] = = B[J], then break.
4.	If  J>  B[0],  then  Set C[K] = A[I],  K = K + 1.
5.	Return.

Symmetric Difference (A-B)U(B-A): SymmetricDifference(A,B,C)
        Store Set size at 0th& actual elements from 1st position of an array. 
        Set Elements store in array  A& B. 
        Result of A-B store in  Array D, B-A in Array D then DUE in array C.  
1.	Follow the Algorithm Difference for A-B  result in array D.     
2.	Follow the Algorithm Difference for B-A  result in array E.
3.	Follow the Algorithm Union for DUE  result in array C.
4.	Return

TESTING :
Input :
m = 5 /* Size of array A*/
n = 5 /* Size of array B*/
A = {1,2,3,4,5}
B = {3,4,5,6,7}
Output :
1.	Union   of    A = {1,2,3,4,5}  &    B = {3,4,5,6,7} is
C = {1,2,3,4,5,6,7}
2.	Intersection   of    A = {1,2,3,4,5}  &    B = {3,4,5,6,7} is
C = {3,4,5}
3.	Difference   of    A = {1,2,3,4,5}  &    B = {3,4,5,6,7} is
C = {1,2}
4.	Symmetric Difference   of    A = {1,2,3,4,5}  &    B = {3,4,5,6,7} is
           C = {1,2,6,7}

Outcome:
After the assignment students will be able to:
Understand the implementation of set operations in C using array data structure.

CONCLUSION:
Thus I have Implemented concept of single dimensional array and pointer to array with the following operations:
1.	Union   
2.	Intersection
3.	Difference
4.	Symmetric Difference.
