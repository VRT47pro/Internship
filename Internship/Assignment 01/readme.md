# 1. Committing files and folders to github

## add and commit a single file

### Stage a specific file
- git add filename.txt

### Commit the changes locally
- git commit -m "add specific file"

### Push to Github
- git push origin main'''

## add and commit a multiple files

### Stage a specific file
- git add filename.txt xyz.txt abc.txt

### Commit the changes locally
- git commit -m "add multiple trackng files"

### Push to Github
- git push origin main'''

## add and commit a folder

### Stage a specific file
- git add foldername/ or git add. (if its current folder)

### Commit the changes locally
- git commit -m "add project folder structure"

### Use this if there is empty repo and origin isn't assigned yet otherwise then directly push the code:
- git remote add origin <your-repository-URL>
- git branch -M main 
- git push -u origin main 

# To Merge the feature branch to main branch
## git checkout -b update-readme
- A new branch will be created then you have to 
- add folder to that branch using git add /. so then your changes will be updated,
- commit the changes using git commit to current branch then switch to main branch.
- merge the new branch using git merge
- push it to origin main.