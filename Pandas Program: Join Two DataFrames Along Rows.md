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
    'student_id': ['S1', 'S2', 'S3', 'S4', 'S5'],
    'name': ['Danniella', 'Ryder', 'Bryce', 'Samantha', 'Cathy'],
    'marks': [200, 210, 190, 222, 199]
}

student_data2 = {
    'student_id': ['S4', 'S5', 'S6', 'S7', 'S8'],
    'name': ['James', 'Emily', 'Michael', 'John', 'David'],
    'marks': [201, 215, 205, 220, 230]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df = pd.concat([df1, df2], axis=0)

print(df)
```
## Output
```
  student_id       name  marks
0         S1  Danniella    200
1         S2      Ryder    210
2         S3      Bryce    190
3         S4   Samantha    222
4         S5      Cathy    199
0         S4      James    201
1         S5      Emily    215
2         S6    Michael    205
3         S7       John    220
4         S8      David    230
```

## Result
Thus, the Pandas program to join two DataFrames along rows using the pd.concat() function was executed successfully.
