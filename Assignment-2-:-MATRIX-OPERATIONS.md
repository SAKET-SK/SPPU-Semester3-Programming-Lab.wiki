## PROBLEM STATEMENT: 
# Implement following Matrix operations:
a. Addition with pointers to arrays,
b. Multiplication without pointers to arrays,
c. Transpose with pointers to arrays,
d. Saddle point without pointers to arrays

## OBJECTIVE:
During assignment students will be able to:
•	Learn the concept of Two dimensional array 
•	Learn the concept of pointer to Two-d array.
Prerequisites:

 Data Structures to be used : Two dimensionalArray

 Concepts to be used:-matrix  manipulation,Operations like Addition, Subtraction, Multiplication, Transpose, difference,Symmetric difference, Saddle Point.


Input  :
1.	 Enter the choice i.e. choice.
2.	Enter the value of  number of rows , columns i.e. m1,n1,m2,n2 
3.	Elements of the Matrix A.
4.	Elements of the Matrix B.

Output:Display the results for following Matrix Operations.
                       1.  Entered data for Matrix A & B 
           2. Addition with pointers to arrays,
           3. Multiplication without pointers to arrays,
           4. Transpose with pointers to arrays,
           5. Saddle point without pointers to arrays.

## THEORY:
Relevant Theory / Literature Survey:  
Statically creating Multidimensional Arrays
 Two Dimensional arrays can be thought of as a table consisting of rows and columns
•	int a[3][4], declares an integer array of three rows and four columns. 
•	Row index will start from 0 and will go upto 2
•	Similarly, column index will start from 0 and will go upto 3.

        Col 1    Col 2   Col 3   Col 4
           
Row 0   a[0][0]	a[0][1]	a[0][2]	a[0][3]
Row 1   a[1][0]  a[1][1] a[1][2] a[1][3]
Row 2   a[2][0]	a[2][1]	a[2][3]	a[2][3]
   
    

Passing an array to the Function

void read_array( int a[][10],int m, int n)
{
for (I=0;I<m;I++)
   for(j=0;j<n;j++)
scanf(“%d”,&a[I][j]);
}

 main()
{
int m=3,n=3;
read_array(a,m,n);
}
Dynamically Allocating Multidimensional Arrays
If we don't know how many columns the array will have, we'll clearly allocate memory for each row (as many columns wide as we like) by calling malloc, and each row will therefore be represented by a pointer. How will we keep track of those pointers? There are, after all, many of them, one for each row. So we want to simulate an array of pointers, but we don't know how many rows there will be, either, so we'll have to simulate that array (of pointers) with another pointer, and this will be a pointer to a pointer. 



This is best illustrated with an example: 
	#include <stdlib.h>	
            int **array;
	array = malloc(nrows * sizeof(int *));
            if(array == NULL)
		{
		fprintf(stderr, "out of memory\n");
		exit or return
		}
	for(i = 0; i <nrows; i++)
		{
		array[i] = malloc(ncolumns * sizeof(int));
		if(array[i] == NULL)
			{
			printf( "out of memory\n");
			exit or return
			}
		}
array is a pointer-to-pointer-to-int: at the first level, it points to a block of pointers, one for each row. That first-level pointer is the first one we allocate; it has nrows elements, with each element big enough to hold a pointer-to-int, or int *. If we successfully allocate it, we then fill in the pointers (all nrows of them) with a pointer (also obtained from malloc) to ncolumns number of ints, the storage for that row of the array. If this isn't quite making sense, a picture should make everything clear: 
 

Once we've done this, we can (just as for the one-dimensional case) use array-like syntax to access our simulated multidimensional array. If we write 
	array[i][j]
we're asking for the i'th pointer pointed to by array, and then for the j'thint pointed to by that inner pointer. Dynamically-allocated two-dimensional ``array'' can still be accessed just as if it were an array of arrays, i.e. with the same pair of bracketed subscripts.) 
If a program uses simulated, dynamically allocated multidimensional arrays, it becomes possible to write ``heterogeneous'' functions which don't have to know (at compile time) how big the ``arrays'' are. In other words, one function can operate on ``arrays'' of various sizes and shapes. The function will look something like 
	func2(int **array, intnrows, intncolumns)
	{
	}
This function does accept a pointer-to-pointer-to-int, on the assumption that we'll only be calling it with simulated, dynamically allocated multidimensional arrays. The function also accepts the dimensions of the arrays as parameters, so that it will know how many ``rows'' and ``columns'' there are, so that it can iterate over them correctly. Here is a function which zeros out a pointer-to-pointer, two-dimensional ``array'': 

void initialize(int **array, intnrows, intncolumns)
	{
	int i, j;
	for(i = 0; i <nrows; i++)
		{
		  for(j = 0; j <ncolumns; j++)
			array[i][j] = 0;
                          }
	}
Finally, when it comes time to free one of these dynamically allocated multidimensional ``arrays,'' we must remember to free each of the chunks of memory that we've allocated. (Just freeing the top-level pointer, array, wouldn't cut it; if we did, all the second-level pointers would be lost but not freed, and would waste memory.) Here's what the code might look like: 
	for(i = 0; i <nrows; i++)
                    free(array[i]);
	free(array);

## Pointers and Arrays
  Basic Pointer Arithmatic
•	Integers always refer to increments of the base type 
•	Adding an integer to a pointer works like [] operator 
•	Subtracting 2 pointers give you integer difference 
Example 1: 
int main() 
{
int x[10], *xp, *yp, diff;
xp = &x[5];
yp = x+5;
  // Now xp == yp
xp = &yp[-5];
  // Now xp == x;
// Subtraction of one pointer from another
diff = yp - x;
  // Now diff == 5
  }

Example 2:
Addition of a Number to a pointer

int i=4,*j,*k;
j = &i;
j=j+1;
j= j+9;
k=j+3;

Subtraction of a number from a pointer

int i=4,*j,*k;
j = &i;
j=j-2; 
j=j-5; 
k=j-6;

 Never ever work out the following operation on pointers
1.	Addition of two pointers
2.	Multiplication of a pointer with a constant
3.	Division of a pointer with a constant

 Two facts about Arrays:

1.	Array elements are always stored in contiguous memory location
2.	A pointer when incremented always points to an immediately next location of its type.

Operations on Matrices

•	Addition of two Matrices A and B with i rows and k columns
 
•	Multiplication of two matrices A(i,j) and B(k,i)
 


•	Saddle point
An M × N matrix is said to have a saddle point if some entry a[i][j] is the smallest in row i and the largest in column j. In the following example matrix, 7 is the saddle point.
          | 1 2 3 |
    a = | 4 5 6 |
          | 7 8 9 |

ALGORITHM/ PROCEDURE: 

 Algorithm accept (int m[][])
Precondition           :- Nil
Postcondition         :- Matrix should be accepted
Return                     :- Nil
1.	Read rows
2.	Read columns
3.	Enter the matrix elements
4.	for ( i=0;i<r;i++)
5.	    for (j=0;j<c;j++)
6.	 read element at m1[i][j] as no
7.	    end
8.	end


Algorithm addition( int m1[][], int m2[][], int m3[][],int r1,int c1,int  r2, int c2)
Precondition          :- Two matrices should be accepted.
Postcondition        :- Result of addition of two matrices
Return                    :- Nil

1.	if  (r1 == r2 && c1 == c2)
2.		for ( i=0;i<r2;i++)
3.		    for(j=0;j<c2;j++)
4.			m3[i][j] = m1[i][j] + m2[i][j]
5.		     end
6.		end 
7.	else
8.	    Display Addition not possible
9.	endif


Algorithm multiplication ( int m1[][], int m2[][], int m3[][],int r1,int c1, int  r2, int c2)
Precondition                 :- Two matrices should be accepted.
Postcondition               :- Result of multiplication of two matrices
Return                           :- Nil
1.	if( c2==r2)
2.		Loop ( i=0;i<r2;i++)
3.			loop (j=0;j<c2;j++)
4.				loop(k=0;k<r2;k++)
5.				  m3[i][j] += m1[i][k] *b[k][j]
6.				end loop
7.			end loop
8.		end loop
9.	else
10.	     display Multiplication cannot be performed


Algorithm display (int m[][], int r1,int c1)
Precondition                 :-  Matrix should be accepted.          
Postcondition               :- display the matrix
Return                           :- Nil
1.	for (i=0;i<r1;i++)
2.	     for(j=0;j<c1;j++)
3.	           display  matrix[i][j]
4.	     end 
5.	end 

Algorithm  initialize(int r[][],intm,int n)

Precondition                 :- Matrix should be accepted.
Postcondition               :- All the matrix elements are zero
Return                           :-  Nil

         1. loop (i=0 to i<m)
         2.      loop (j=0 to j<n)
         3.        r[i][j]=0;
         4.        End loop
4	                    5. End loop

Algorithm print_result(int p[][],int q[][], int r[][],int m, int n, int o, int p )

Precondition                 :- Matrices should be accepted with number of  
                                        rows and columns
Postcondition               :- All the matrices are displayed
Return                         :-  Nil

         1. printf("\nMatrix A is :\n\n");
         2. call display(p,m,n);
         3.printf("\nMatrix B is :\n\n");
         4. call display(q,o,p);
         5.printf("\n Resultant Matric C is :\n\n");
         6. call display(r,m,p);

Algorithm Saddle_point(int m[][],intM,int N)
Precondition        :- Matrix should be accepted.
Postcondition      :- Sadlle point of the matrix and its location is displayed
Return                  :-  Nil
          1. for i=0 to M-1 
          2.   min = minimum value in row i.           // findMin().
          3.    for j=0 to N-1 
          4.       max = maximum value in column j.    // findMax().
          5.       if (min == max)
          6.         print "saddle found at row ", i, "and column ", j.
          7.    end loop
          8. end loop
     9. End


intfindMin( int a[][N], int row ) 
{
   /*  find min value in row of a and return the value.*/
}

intfindMax( int a[][N], int col )
    {
       /* find max val in col of a and return the value. */
    }

TESTING :
1.	Addition
    Input :

A= 1 2 3            B= 1 3 4          
       3 3 4                 1 1 1    
       2 2 2                 2 4 1               

Output :

   C= A+B = 2 5 7
                      4 4 5
                      4 6 3

2.	Multiplication
Output :

   C= A*B =  9   17   9
                    14  28  19
                    8    16  12 

3. Transpose
 Input :
        A= 1 2 3
              4 5 6
        7 8 9

Output:
    B= 1 4 7
         2 5 8
         3 6 9
4.Saddle point
     Input :
          A= 1 2 3
                4 5 6
                7 8 9
   Output:  The Saddle point of the matrix is 7 and at location (2, 0).

Outcome:
After the assignment students will be able to:
Understand the implementation of matrix operations in C using two-d array data structure and realization of array data structure.

CONCLUSION:
Thus I have  Implemented concept of two dimensional array and pointer to array with the following matrix operations:
1.	Addition
2.	Multiplication
3.	Transpose
4.	Saddle Point	
