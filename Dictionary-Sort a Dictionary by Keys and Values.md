# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program

*AI-assisted reference solution for learning and practice.*

```python
dictionary = {"c": "mango", "a": "pear", "b": "apple"}
by_keys = dict(sorted(dictionary.items()))
by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Original:", dictionary)
print("By keys:", by_keys)
print("By values:", by_values)
```

## Sample Output

```text
Original: {'c': 'mango', 'a': 'pear', 'b': 'apple'}
By keys: {'a': 'pear', 'b': 'apple', 'c': 'mango'}
By values: {'b': 'apple', 'c': 'mango', 'a': 'pear'}
```

## Result

The default sort compares keys first; the lambda selects the value for the second sort.
