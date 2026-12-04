
def calculate_grade(marks):

    if marks < 0 or marks > 100:
        return "Invalid Marks"

    if marks >= 90:
        return "Grade A"

    elif marks >= 75:
        return "Grade B"

    elif marks >= 60:
        return "Grade C"

    elif marks >= 40:
        return "Grade D"

    else:
        return "Fail"


# Test Cases
test_marks = [95, 80, 65, 45, 30, 110]

for marks in test_marks:
    print("Marks:", marks) 


##RESULT
Marks: 95
Result: Grade A
----------------
Marks: 80
Result: Grade B
----------------
Marks: 65
Result: Grade C
----------------
Marks: 45
Result: Grade D
----------------
Marks: 30
Result: Fail
----------------
Marks: 110
Result: Invalid Marks
----------------
    print("Result:", calculate_grade(marks))
    print("----------------")
