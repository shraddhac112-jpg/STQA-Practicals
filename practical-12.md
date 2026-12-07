
mkdir MyProject
cd MyProject

git init

echo "Welcome to GitHub Practical" > index.txt

git add .
git commit -m "Initial commit"

##RESULT
$ git push origin main
Successfully pushed to GitHub

$ git push origin feature
Successfully pushed feature branch

$ git merge main
Auto-merging index.txt
CONFLICT (content): Merge conflict
Automatic merge failed

$ git add index.txt

$ git commit -m "Resolved merge conflict"
[feature abc123] Resolved merge conflict

$ git push origin feature
Successfully pushed changes

Merge conflict resolved successfully!
