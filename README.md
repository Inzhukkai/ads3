Sorting and Searching Algorithm Analysis
Project Overview

This project compares sorting and searching algorithms in Java.
The goal is to measure execution time using System.nanoTime() and understand how algorithm efficiency changes depending on array size and input type.

Algorithms used in this project:

Bubble Sort (basic sorting)
Merge Sort (advanced sorting)
Linear Search (searching)

The program tests arrays of different sizes and prints execution time results.

Algorithm Descriptions
Bubble Sort

Bubble Sort compares neighbor elements and swaps them if they are in the wrong order.
It repeats this process until the array becomes sorted.

Time complexity:

Best case: O(n)
Average case: O(n²)
Worst case: O(n²)

Bubble Sort is simple but slow for large arrays.

Merge Sort

Merge Sort divides the array into smaller parts and then merges them in sorted order.

Time complexity:

Best case: O(n log n)
Average case: O(n log n)
Worst case: O(n log n)

Merge Sort is faster than Bubble Sort for large datasets.

Linear Search

Linear Search checks each element one by one until the target value is found.

Time complexity:

Best case: O(1)
Average case: O(n)
Worst case: O(n)

It works with both sorted and unsorted arrays.

Experimental Results

The program tested three array sizes:

Small (10 elements)
Medium (100 elements)
Large (1000 elements)

Execution time was measured using:

System.nanoTime()

Example results:

Bubble Sort (small array): fast
Merge Sort (medium array): faster than Bubble Sort
Linear Search (large array): depends on target position

Merge Sort performed better on larger arrays.

Sorted vs Unsorted Data

Sorted arrays improve Bubble Sort performance because fewer swaps are needed.
Merge Sort works almost the same for both sorted and unsorted arrays.
Linear Search performance depends only on the position of the element.

Big-O Complexity Comparison

Results mostly match theoretical expectations:

Bubble Sort is slow for large arrays → O(n²)
Merge Sort is faster → O(n log n)
Linear Search checks elements one by one → O(n)

This confirms the importance of choosing efficient algorithms.

Which Sorting Algorithm Was Faster?

Merge Sort was faster than Bubble Sort, especially for medium and large arrays.
This is because Merge Sort divides the array into smaller parts and processes them efficiently.

Which Searching Algorithm Is More Efficient?

Linear Search is simple but slow for large arrays.
Binary Search is faster (O(log n)), but it requires a sorted array.

Binary Search needs sorted data because it repeatedly divides the array into halves.

<img width="2559" height="1599" alt="Снимок экрана 2026-04-29 002401" src="https://github.com/user-attachments/assets/b1d04c3c-8662-4745-9344-c1726c5aeca5" />

<img width="2559" height="1599" alt="Снимок экрана 2026-04-29 002408" src="https://github.com/user-attachments/assets/3fcb14c2-5fad-4687-be84-758e04afe16e" />

<img width="2535" height="1596" alt="Снимок экрана 2026-04-29 002416" src="https://github.com/user-attachments/assets/1071dbc6-9fb4-4477-b7ca-dfa5466d5e8f" />


<img width="2530" height="1585" alt="Снимок экрана 2026-04-29 002428" src="https://github.com/user-attachments/assets/4c320da7-a7fd-4327-886b-84491fa2520a" />




<img width="2545" height="1590" alt="Снимок экрана 2026-04-29 002434" src="https://github.com/user-attachments/assets/7e6fc9a7-994a-425b-ae6c-3a235833c082" />




<img width="2419" height="1573" alt="Снимок экрана 2026-04-29 002441" src="https://github.com/user-attachments/assets/0eb0f621-d05a-4833-8d79-cb3cbbe909e7" />






<img width="2434" height="1564" alt="Снимок экрана 2026-04-29 002446" src="https://github.com/user-attachments/assets/8ca8c65b-0031-49aa-bf70-93156e5526c6" />


<img width="2176" height="1598" alt="Снимок экрана 2026-04-29 002457" src="https://github.com/user-attachments/assets/21461218-1cce-412b-a857-0ad53d4528d5" />


Reflection

In this project I learned how sorting and searching algorithms work and how their performance changes with different input sizes. I also learned how to measure execution time using System.nanoTime().

One challenge was understanding how Merge Sort works with recursion. After testing the algorithms, I saw that theoretical complexity like O(n log n) really affects execution speed in practice.
