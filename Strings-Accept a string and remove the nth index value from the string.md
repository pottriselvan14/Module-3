# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
str1 = input("Enter a string: ")
index = int(input("Enter index to remove: "))

result = str1[:index] + str1[index+1:]

print("String after removing character:", result)

## Output
<img width="493" height="217" alt="image" src="https://github.com/user-attachments/assets/5357bb7a-ca33-43e8-9255-af15c9b9f385" />

## Result
the program was successfully
