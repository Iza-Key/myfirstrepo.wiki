# 0. (Optional) Configure your Git identity
git config --global user.name "Iza Key"
git config --global user.email "izakeyhirwa@gmail.com"

# 1. Clone the repository using HTTPS + PAT
git clone https://YOUR-PAT@github.com/Iza-Key/MyFirstRepo.git

# 2. Go into the repository folder
cd MyFirstRepo

# 3. Create learning.txt with your course reflection
echo "So far in this course, I, Iza Key, have learned how to use Git for version control, including creating commits, pushing to GitHub, and managing repositories effectively." > learning.txt

# 4. Stage the file
git add learning.txt

# 5. Commit the file
git commit -m "Added learning.txt with course reflection"

# 6. Push changes to the main branch
git push origin main

