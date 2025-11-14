echo "# use-fork" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/dyxxnx/use-fork.git
git push -u origin main