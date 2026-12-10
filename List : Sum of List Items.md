# List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python’s built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program
```
n = int(input("Enter the number of elements: "))
numbers = []

for i in range(n):
    value = int(input(f"Enter element {i + 1}: "))
    numbers.append(value)

total = 0
for num in numbers:
    total += num

print("List:", numbers)
print("Sum of all elements:", total)


```
## Output
```
Enter the number of elements: 4
Enter element 1: 5
Enter element 2: 15
Enter element 3: 25
Enter element 4: 35
List: [5, 15, 25, 35]
Sum of all elements: 80

```

## Result
The program successfully calculates the sum of all elements in a list.

