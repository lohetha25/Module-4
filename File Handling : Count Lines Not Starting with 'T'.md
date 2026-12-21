# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program

*AI-assisted reference solution for learning and practice.*

```python
count = 0
with open("story.txt", "r", encoding="utf-8") as file:
    for line in file:
        if not line.startswith("T"):
            count += 1
print("Count:", count)
```

## Output

```text
Count: 2
```

## Result

Lines whose first character is not uppercase T are counted. Run the program from the directory containing the sample story.txt.
