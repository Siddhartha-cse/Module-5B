# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

elements = []
for i in range(rows):
    row = list(map(int, input(f"Enter {cols} integers for row {i + 1} (space-separated): ").split()))
    elements.append(row)

arr = np.array(elements)
sorted_arr = np.sort(arr, axis=0)

print("Original array:")
print(arr)
print("Column-wise sorted array:")
print(sorted_arr)
```
## Output
```
Enter number of rows: 3
Enter number of columns: 3
Enter 3 integers for row 1 (space-separated): 9 4 7
Enter 3 integers for row 2 (space-separated): 3 8 1
Enter 3 integers for row 3 (space-separated): 6 2 5
Original array:
[[9 4 7]
 [3 8 1]
 [6 2 5]]
Column-wise sorted array:
[[3 2 1]
 [6 4 5]
 [9 8 7]]
 ```
## Result
Thus, a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order is success.
