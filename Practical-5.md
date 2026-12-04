
# Black Box Testing of Login Form

def login(username, password):

    if username == "" and password == "":
        return "Enter username and password"

    elif username == "":
        return "Enter username"

    elif password == "":
        return "Enter password"

    elif username == "admin" and password == "admin123":
        return "Login Successful"

    elif username != "admin":
        return "Invalid Username"

    else:
        return "Invalid Password"


# Testing different test cases

test_cases = [
    ("admin", "admin123"),
    ("admin", "wrong123"),
    ("wronguser", "admin123"),
    ("", ""),
    ("admin", ""),
    ("", "admin123")
]

print("BLACK BOX TESTING - LOGIN FORM")
print("--------------------------------")

for username, password in test_cases:
    result = login(username, password)

    print("Username:", username)
    print("Password:", password)
    print("Result:", result)
    print("--------------------------------")


##RESULT
Username: admin
Password: admin123
Result: Login Successful
