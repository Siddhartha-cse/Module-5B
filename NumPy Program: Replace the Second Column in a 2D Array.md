# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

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

new_col = np.array(list(map(int, input(f"Enter {rows} integers for the new column (space-separated): ").split())))

arr_without_col = np.delete(arr, 1, axis=1)
updated_arr = np.insert(arr_without_col, 1, new_col, axis=1)

print("Updated array:")
print(updated_arr)
```
## Output
```
Enter number of rows: 3
Enter number of columns: 3
Enter 3 integers for row 1 (space-separated): 1 2 3
Enter 3 integers for row 2 (space-separated): 4 5 6
Enter 3 integers for row 3 (space-separated): 7 8 9
Enter 3 integers for the new column (space-separated): 99 88 77
Updated array:
[[ 1 99  3]
 [ 4 88  6]
 [ 7 77  9]]
 ```
## Result
Thus, a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position is success.
