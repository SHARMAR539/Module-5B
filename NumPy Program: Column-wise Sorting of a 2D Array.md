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
import os
os.environ["OPENBLAS_NUM_THREADS"] = "1"
import numpy as np

r = int(input("Enter number of rows: "))
c = int(input("Enter number of columns: "))

print("Enter the array elements:")
a = np.array([list(map(int, input().split())) for i in range(r)])

b = np.sort(a, axis=0)

print("Original Array:\n", a)
print("Column-wise Sorted Array:\n", b)
```

## Output

<img width="865" height="652" alt="image" src="https://github.com/user-attachments/assets/4893d54c-4635-4e45-88f9-2265b3f2b386" />


## Result
Thus, the NumPy program to sort the elements in each column of a given 2D array in ascending order was executed successfully.
