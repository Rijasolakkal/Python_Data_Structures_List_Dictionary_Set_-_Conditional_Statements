# Python_Data_Structures_List_Dictionary_Set_-_Conditional_Statements
Python Assingnment-2 Data Structures - List, Dictionary, Set  &amp; Conditional Statements
# Python Fundamentals – Assignment 2

## Topic
**Data Structures: Lists, Dictionaries, Sets & Conditional Statements**

This assignment covers Python lists, dictionaries, sets, and conditional statements using practical examples.

---

## 1. Lists

### A. List Creation

```python
age_list = [24, 25, 26, 27, 28]
name_list = ["Rijas", "Arun", "Rahul", "Akhil", "Nikhil"]

print(age_list)
print(name_list)
```

### B. List Operations and Modifications

```python
name_list.append("Yazhini")
age_list.insert(2, 30)

name_list.remove("Yazhini")
age_list.pop()

age_list.extend([29, 30, 26])
age_list.sort(reverse=True)

print(age_list)

print("Maximum age:", max(age_list))
print("Minimum age:", min(age_list))
print("Sum of all ages:", sum(age_list))
```

### C. Accessing List Elements

```python
print(name_list[0])
print(name_list[-1])
print(name_list[2:4])
print(name_list[::-1])
```

---

## 2. Dictionaries

### A. Dictionary Creation

```python
student_marks = {
    "Rijas": 85,
    "Arun": 78,
    "Rahul": 90,
    "Akhil": 72,
    "Nikhil": 88
}

print(student_marks)
```

### B. Accessing a Student's Mark

```python
print(student_marks["Rahul"])
```

### C. Adding a New Student

```python
student_marks["Janani"] = 80

print(student_marks)
```

### D. Updating an Existing Student's Mark

```python
student_marks["Rahul"] = 82

print(student_marks)
```

### E. Dictionary Methods

```python
print(student_marks.keys())
print(student_marks.values())
print(student_marks.items())
```

---

## 3. Sets

### A. Set Creation

```python
my_set = {'a', 'e', 'i', 'o', 'u', 'a', 'a', 'i'}

print(my_set)
```

**Explanation:** A set stores only unique elements. Duplicate values are automatically removed. Sets are unordered, so the output order may vary.

### B. Attempting to Modify a Set Element

```python
my_set[4] = 's'
```

**Explanation:** This produces a `TypeError` because sets do not support indexing or item assignment. Their elements cannot be modified using an index.

### C. Creating Two Sets

```python
set1 = {1, 3, 5, 7, 9}
set2 = {2, 3, 5, 8, 10}

print(set1)
print(set2)
```

### D. Union and Intersection

```python
print("Union:", set1.union(set2))
print("Intersection:", set1.intersection(set2))
```

**Explanation:**
- Union combines all unique elements from both sets.
- Intersection returns only the common elements.

---

## 4. Operators and Conditional Statements

### Performance Category Program

```python
score = int(input("Enter your score (0 to 10): "))

if score < 0 or score > 10:
    print("Invalid score. Please enter a score between 0 and 10.")

elif score > 7:
    print("Above Average: Excellent performance!")

elif score >= 4:
    print("Average: Good effort! Keep practicing, there's room for improvement.")

else:
    print("Below Average: Need to improve your performance. Consistent practice will lead to better results.")
```

### Performance Categories

| Score | Category |
|---|---|
| 8–10 | Above Average |
| 4–7 | Average |
| 0–3 | Below Average |

**Sample Output:**

```text
Enter your score (0 to 10): 7
Average: Good effort! Keep practicing, there's room for improvement.
```

---

## Conclusion

Through this assignment, I practised Python list operations, dictionary creation and modification, set operations, and conditional statements using `if`, `elif`, and `else`.
