
# Step 1: Create project folder
mkdir MyProject

# Step 2: Open project folder
cd MyProject

# Step 3: Initialize Git repository
git init

# Step 4: Create a file
echo "Welcome to Git Practical" > index.txt

# Step 5: Check repository status
git status

# Step 6: Add file to staging area
git add index.txt

# Step 7: Commit changes
git commit -m "First commit"

# Step 8: Create a new branch
git branch feature

# Step 9: Switch to new branch
git switch feature

# Step 10: Display branches
git branch

##RESULT
$ git init
Initialized empty Git repository

$ git status
Untracked files:
    index.txt

$ git add index.txt

$ git commit -m "First commit"
[main (root-commit)] First commit
 1 file changed, 1 insertion(+)
 create mode 100644 index.txt

$ git branch feature

$ git switch feature
Switched to branch 'feature'

$ git branch
  * feature
    main

$ git status
On branch feature
nothing to commit, working tree clean

# Step 11: Check final status
git status
