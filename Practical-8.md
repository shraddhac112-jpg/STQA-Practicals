
# Decision Table Testing for Loan Eligibility System

def check_loan_eligibility(age, income, credit_score, overdue):

    if (21 <= age <= 60 and
        income >= 25000 and
        credit_score >= 700 and
        overdue == "No"):

        return "Loan Approved"

    else:
        return "Loan Rejected"


# Test Cases
test_cases = [
    (25, 40000, 750, "No"),
    (30, 35000, 650, "No"),
    (28, 20000, 720, "No"),
    (65, 50000, 780, "No"),
    (35, 45000, 750, "Yes")
]

print("LOAN ELIGIBILITY TESTING")
print("----------------------------------------")

for i, test in enumerate(test_cases, start=1):

    age, income, credit, overdue = test

    result = check_loan_eligibility(
        age, income, credit, overdue
    )

    print("Test Case:", i)
    print("Age:", age)
    print("Monthly Income:", income)
    print("Credit Score:", credit)
    print("Loan Overdue:", overdue)
    print("Result:", result)
    print("----------------------------------------")

##RESULT
LOAN ELIGIBILITY TESTING
----------------------------------------
Test Case: 1
Age: 25
Monthly Income: 40000
Credit Score: 750
Loan Overdue: No
Result: Loan Approved
----------------------------------------
Test Case: 2
Age: 30
Monthly Income: 35000
Credit Score: 650
Loan Overdue: No
Result: Loan Rejected
----------------------------------------
Test Case: 3
Age: 28
Monthly Income: 20000
Credit Score: 720
Loan Overdue: No
Result: Loan Rejected
----------------------------------------
Test Case: 4
Age: 65
Monthly Income: 50000
Credit Score: 780
Loan Overdue: No
Result: Loan Rejected
----------------------------------------
Test Case: 5
Age: 35
Monthly Income: 45000
Credit Score: 750
Loan Overdue: Yes
Result: Loan Rejected
----------------------------------------
