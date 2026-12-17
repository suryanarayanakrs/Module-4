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
```
count = 0
with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith('T'):
            count += 1
print("Number of lines not starting with 'T':", count)
```

## Output

<img width="635" height="55" alt="742564030-51be4123-d0df-4d4a-bcd4-c6a2441053b5" src="https://github.com/user-attachments/assets/5de54771-d36c-4cfc-a345-2c3465935e95" />


## Result
Thus, the Python program counts the number of lines in a text file story.txt that do not start with the alphabet 'T.
