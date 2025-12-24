# Scenario: User Age Processing & Debug Task

You are building a small user data processor.

A user enters their age as input, but it comes as a string.
Your task is to process this input correctly and understand how JavaScript behaves at each step.

📋 Tasks you must implement
1️⃣ Take Input as a String

Create a variable that represents user input

The input must be a string (example: "25" or "30years")

👉 Goal: confirm it is treated as a string

2️⃣ Convert String to Number

Convert the input into a number

Handle the case where the string contains extra characters

Log the result

👉 Goal: understand explicit type conversion

3️⃣ Check Types

Log the type before conversion

Log the type after conversion

Explain why the types are different

👉 Goal: understand typeof and primitives

4️⃣ Store Data in Heap (Object)

Create an object that stores:

original input

converted number

Store this object in a variable

Access and log the values

👉 Goal: understand heap storage & object reference

5️⃣ Pass Object to a Function

Pass the object to a function

Modify one property inside the function

Check whether the original object changed

👉 Goal: understand reference behavior

6️⃣ Convert Number Back to String

Convert the number back to a string

Store it in the object

👉 Goal: understand number → string conversion

7️⃣ String Slicing Practice

From the string version of the number:

extract the first digit

extract the last digit

Log both results

👉 Goal: understand string immutability & slicing
