# 1. Committing files and folders to github

## add and commit a single file
'''bash
### Stage a specific file
git add filename.txt

### Commit the changes locally
git commit -m "add specific file"

### Push to Github
git push origin main'''

## add and commit a multiple files
'''bash
### Stage a specific file
git add filename.txt xyz.txt abc.txt

### Commit the changes locally
git commit -m "add multiple trackng files"

### Push to Github
git push origin main'''

## add and commit a folder
'''bash
### Stage a specific file
git add foldername/ or git add. (if its current folder)

### Commit the changes locally
git commit -m "add project folder structure"

### Push to Github
git push origin main'''

# To Merge the feature branch to main branch

## After pushing main branch using this:
git remote add origin <your-repository-URL>
git branch -M main 
git push -u origin main 

### git checkout -b update-readme
update the file with data