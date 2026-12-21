## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

*AI-assisted reference solution for learning and practice.*

```python
dict1 = {"pen": 5, "book": 2}
dict2 = {"book": 4, "pencil": 3}

def merge():
    return {**dict1, **dict2}

print(merge())
```

## Output

```text
{'pen': 5, 'book': 4, 'pencil': 3}
```

## Result

Unpacking creates a new dictionary; the second dictionary wins on duplicate keys.
