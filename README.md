mkdir -p <local-path-to-repo>
cd <local-path-to-repo>
git init
echo "# git_push_article" >> README.md
git add .

# optional commands:
# 1. If the folder owner is different from the user, add this:
git config --global --add safe.directory <local-path-to-folder>

# 2. If you test Git commands for the first time, also add this:
git config --global user.email "you@example.com"
git config --global user.name "Your Name"

git commit -m "first commit"
git branch -M main

git remote add origin 'https://<github-username>:<github-user-access-key>@github.com/<github-repo.git>'
git push -u origin main
