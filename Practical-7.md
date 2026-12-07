
# Boundary Value Analysis and Equivalence Partitioning

def validate_age(age):
    if age == "":
        return "Invalid: Age field is empty"

    try:
        age = int(age)
    except ValueError:
        return "Invalid: Enter numeric age"

    if age < 18:
        return "Invalid Age"
    elif age <= 60:
        return "Valid Age"
    else:
        return "Invalid Age"


# Boundary Value Analysis
print("BOUNDARY VALUE ANALYSIS")
test_values = [17, 18, 19, 59, 60, 61]

for age in test_values:
    print("Age:", age, "->", validate_age(age))


# Equivalence Partitioning
print("\nEQUIVALENCE PARTITIONING")

test_ages = [15, 25, 65, "", "abc"]

##RESULT
BOUNDARY VALUE ANALYSIS
Age: 17 -> Invalid Age
Age: 18 -> Valid Age
Age: 19 -> Valid Age
Age: 59 -> Valid Age
Age: 60 -> Valid Age
Age: 61 -> Invalid Age

EQUIVALENCE PARTITIONING
Age: 15 -> Invalid Age
Age: 25 -> Valid Age
Age: 65 -> Invalid Age
Age:  -> Invalid: Age field is empty
Age: abc -> Invalid: Enter numeric age
for age in test_ages:
    print("Age:", age, "->", validate_age(age))
