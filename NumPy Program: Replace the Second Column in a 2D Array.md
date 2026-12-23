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
import os
os.environ["OPENBLAS_NUM_THREADS"] = "1"
import numpy as np

r = int(input("Enter number of rows: "))
c = int(input("Enter number of columns: "))

print("Enter array elements:")
a = np.array([list(map(int, input().split())) for i in range(r)])

print("Enter new column elements:")
new_col = np.array(list(map(int, input().split())))

b = np.delete(a, 1, axis=1)
b = np.insert(b, 1, new_col, axis=1)

print("Original Array:\n", a)
print("Updated Array:\n", b)
```

## Output

<img width="763" height="765" alt="image" src="https://github.com/user-attachments/assets/d4176fa7-56c0-4b90-a762-9dabea6e63eb" />


## Result
Thus, the NumPy program to delete the second column from a given 2D array and insert a new column at the same position was executed successfully.
