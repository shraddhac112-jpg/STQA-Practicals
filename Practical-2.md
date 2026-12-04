
def login(username, password):
    correct_username = "admin"
    correct_password = "12345"

    if username == "" or password == "":
        return "Please enter username and password"

    elif username == correct_username and password == correct_password:
        return "Login Successful!"

    else:
        return "Invalid Username or Password"


# Test Cases
print("Test Case 1:", login("admin", "12345"))
print("Test Case 2:", login("admin", "wrong"))
print("Test Case 3:", login("", ""))
print("Test Case 4:", login("user", "12345"))


##RESULT
Test Case 1: Login Successful!
Test Case 2: Invalid Username or Password
Test Case 3: Please enter username and password
Test Case 4: Invalid Username or Password
