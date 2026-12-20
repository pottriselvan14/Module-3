# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program

str1 = "google"
rev = ""

for i in str1:
    rev = i + rev

if str1 == rev:
    print("Palindrome")
else:
    print("Not a Palindrome")

## Output
<img width="430" height="175" alt="image" src="https://github.com/user-attachments/assets/947bf467-2153-4bc4-9c69-7054c20af17c" />

## Result
the program was successfully
