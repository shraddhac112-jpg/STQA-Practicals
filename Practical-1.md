
# Practical: Mapping SDLC and STLC Phases
# Library Management System

print("========================================")
print(" LIBRARY MANAGEMENT SYSTEM")
print(" SDLC AND STLC PHASE MAPPING")
print("========================================")

# SDLC Phases
sdlc = [
    "1. Planning",
    "2. Requirement Analysis",
    "3. System Design",
    "4. Development",
    "5. Testing",
    "6. Deployment",
    "7. Maintenance"
]

# STLC Phases
stlc = [
    "1. Requirement Analysis",
    "2. Test Planning",
    "3. Test Case Development",
    "4. Test Environment Setup",
    "5. Test Execution",
    "6. Test Cycle Closure"
]

print("\nSDLC PHASES:")
for phase in sdlc:
    print(phase)

print("\nSTLC PHASES:")
for phase in stlc:
    print(phase)

# Mapping SDLC and STLC
mapping = {
    "Requirement Analysis": "Test Requirement Analysis",
    "System Design": "Test Planning",
    "Development": "Test Case Development",
    "Development Completion": "Test Environment Setup",
    "Testing": "Test Execution",
    "Deployment": "Test Cycle Closure",
    "Maintenance": "Retesting and Regression Testing"
}

print("\nSDLC AND STLC MAPPING:")
for s, t in mapping.items():
    print(s, " ---> ", t)

# Sample Test Cases
test_cases = {
    "Login with valid details": "Login Successful",
    "Login with invalid password": "Error Message Displayed",
    "Search available book": "Book Details Displayed",
    "Issue a book": "Book Issued Successfully",
    "Return a book": "Book Returned Successfully"
}

print("\nLIBRARY SYSTEM TEST CASES:")
for test, result in test_cases.items():
    print(test, " ---> ", result)

print("\nPractical Executed Successfully!")


##RESULT
========================================
LIBRARY MANAGEMENT SYSTEM
SDLC AND STLC PHASE MAPPING
========================================

SDLC PHASES:
1. Planning
2. Requirement Analysis
3. System Design
4. Development
5. Testing
6. Deployment
7. Maintenance

STLC PHASES:
1. Requirement Analysis
2. Test Planning
3. Test Case Development
4. Test Environment Setup
5. Test Execution
6. Test Cycle Closure

SDLC AND STLC MAPPING:
Requirement Analysis ---> Test Requirement Analysis
System Design ---> Test Planning
Development ---> Test Case Development
Development Completion ---> Test Environment Setup
Testing ---> Test Execution
Deployment ---> Test Cycle Closure
Maintenance ---> Retesting and Regression Testing

LIBRARY SYSTEM TEST CASES:
Login with valid details ---> Login Successful
Login with invalid password ---> Error Message Displayed
Search available book ---> Book Details Displayed
Issue a book ---> Book Issued Successfully
Return a book ---> Book Returned Successfully

Practical Executed Successfully!
