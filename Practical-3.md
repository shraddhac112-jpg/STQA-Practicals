# Calculator Application

def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        return "Error: Division by zero"
    return a / b


# Calculator Menu
print("----- Calculator -----")
print("1. Addition")
print("2. Subtraction")
print("3. Multiplication")
print("4. Division")

choice = int(input("Enter your choice: "))

a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

if choice == 1:
    print("Result:", add(a, b))

elif choice == 2:
    print("Result:", subtract(a, b))

elif choice == 3:
    print("Result:", multiply(a, b))

elif choice == 4:
    print("Result:", divide(a, b)) 

    ##RESULT
    ----- Calculator -----
1. Addition
2. Subtraction
3. Multiplication
4. Division

Enter your choice: 1
Enter first number: 10
Enter second number: 5

Result: 15.0

else:
    print("Invalid choice")
