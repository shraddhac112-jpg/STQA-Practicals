
open          /login.html
type          id=username       student
type          id=password       12345
click         id=login
assertText    id=message        Login Successful

##RESULT
Project Name: Login_Testing
Test Case: Login Test

1. Open Login Page       PASS
2. Enter Username        PASS
3. Enter Password        PASS
4. Click Login           PASS
5. Verify Login Message  PASS

--------------------------------
Test Execution Completed
Result: PASS
--------------------------------
