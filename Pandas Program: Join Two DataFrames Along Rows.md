# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

student_data1 = {
    'student_id': [1, 2, 3, 4],
    'name': ['A', 'B', 'C', 'D']
}

student_data2 = {
    'student_id': [5, 6, 7, 8],
    'name': ['E', 'F', 'G', 'H']
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df = pd.concat([df1, df2], axis=0)

print("Combined DataFrame:")
print(df)
```

## Output

<img width="756" height="653" alt="image" src="https://github.com/user-attachments/assets/ba0b3bec-2c92-4933-8079-cf028401dee3" />




## Result
Thus, the Python program to join two DataFrames row-wise using Pandas concat() function was executed successfully.
