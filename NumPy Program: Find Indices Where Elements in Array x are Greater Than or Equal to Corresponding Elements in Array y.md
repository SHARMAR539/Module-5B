# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
```
import os
os.environ["OPENBLAS_NUM_THREADS"] = "1"
import numpy as np

x = np.array([10, 20, 30, 40, 50])
y = np.array([15, 20, 25, 35, 60])

indices = np.where(x >= y)

print("Indices where x >= y:", indices[0])
```

## Output
<img width="768" height="275" alt="image" src="https://github.com/user-attachments/assets/c89e7d42-aaf9-4ba7-a2db-d32e9c51da78" />



## Result
Thus, the NumPy program to find the indices where elements in array x are greater than or equal to the corresponding elements in array y was executed successfully.
