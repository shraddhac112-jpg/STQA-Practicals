
# Program to Simulate Defect Life Cycle

class BugReport:
    def __init__(self, bug_id, title, module, severity):
        self.bug_id = bug_id
        self.title = title
        self.module = module
        self.severity = severity
        self.status = "New"

    def display_report(self):
        print("\n----- BUG REPORT -----")
        print("Bug ID:", self.bug_id)
        print("Bug Title:", self.title)
        print("Module:", self.module)
        print("Severity:", self.severity)
        print("Current Status:", self.status)

    def update_status(self, new_status):
        self.status = new_status
        print("\nDefect Status Updated:", self.status)


# Create a bug report
bug = BugReport(
    "BUG001",
    "Login Button Not Working",
    "Login Module",
    "High"
)

# Display new bug report
bug.display_report()

# Simulate Defect Life Cycle
stages = [
    "Assigned",
    "Open",
    "Fixed",
    "Retest",
    "Verified",
    "Closed"
]

for stage in stages:
    bug.update_status(stage)

# Display final report  

##RESULT
----- BUG REPORT -----
Bug ID: BUG001
Bug Title: Login Button Not Working
Module: Login Module
Severity: High
Current Status: New

Defect Status Updated: Assigned
Defect Status Updated: Open
Defect Status Updated: Fixed
Defect Status Updated: Retest
Defect Status Updated: Verified
Defect Status Updated: Closed

----- FINAL BUG REPORT -----
Bug ID: BUG001
Bug Title: Login Button Not Working
Module: Login Module
Severity: High
Current Status: Closed
print("\n----- FINAL BUG REPORT -----")
bug.display_report()
