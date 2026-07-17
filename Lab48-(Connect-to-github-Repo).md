1. **initialize**
<img width="1096" height="341" alt="image" src="https://github.com/user-attachments/assets/af23d3b7-0c01-480c-abee-4635627eb6aa" />

2. **configuration**
<img width="1096" height="341" alt="image" src="https://github.com/user-attachments/assets/cf57a156-1933-4fcf-9a10-0a2395a3e746" />

3. **gitignore file**
<img width="695" height="704" alt="image" src="https://github.com/user-attachments/assets/e3f66186-5851-497e-8467-454f1b25ac84" />
<img width="695" height="704" alt="image" src="https://github.com/user-attachments/assets/7c84f427-e49f-4877-95bb-0abb70c2357f" />

a. ***.gitkeep***
```bash
touch /home/debayanguh/flipkart/provider/.gitkeep /home/debayanguh/flipkart/secrets/.gitkeep
```
A .gitkeep file is a convention (not a Git feature) used to preserve empty directories in a Git repository. Git doesn't track empty directories, so developers use .gitkeep as a placeholder file to ensure the directory structure is maintained.


b. ***.gitignore***
 ```bash
# ========================================
# TERRAFORM FILES
# ========================================

# Terraform state files
*.tfstate
*.tfstate.*
*.tfstate.backup
*.tfstate.lock.info

# Terraform directories
.terraform/
.terraform.lock.hcl

# Terraform configuration files
terraform.tfstate
terraform.tfstate.backup
terraform.tfvars
*.terraform.tfvars

# Terraform crash logs
crash.log
crash.*.log

# Terraform override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Terraform CLI configuration
.terraformrc
terraform.rc

# ========================================
# SECURITY & CREDENTIALS
# ========================================

# Provider credentials (main)
provider.tf

# Secret files - KEEP directory but ignore sensitive content
secrets/*.pem
secrets/*.key
secrets/*.crt
secrets/*.csr
secrets/*.p12
secrets/*.pfx
secrets/*.cer
secrets/*.der
secrets/*.secret
secrets/*.secrets
secrets/*.private
secrets/*.id_rsa
secrets/*.id_ecdsa
secrets/*.id_ed25519
secrets/*.gpg
secrets/*.asc

# Generic credential files
*.pem
*.key
*.crt
*.csr
*.p12
*.pfx
*.cer
*.der
*.secret
*.secrets
*.private
*.id_rsa
*.id_ecdsa
*.id_ed25519
*.gpg
*.asc

# ========================================
# OPERATING SYSTEM FILES
# ========================================

# macOS
.DS_Store
.AppleDouble
.LSOverride
._*

# Windows
Thumbs.db
ehthumbs.db
Desktop.ini

# Linux
*~

# Log files
*.log
*.tmp
*.temp

# ========================================
# IDE & EDITOR FILES
# ========================================

# VS Code
.vscode/
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json
!.vscode/launch.json
!.vscode/extensions.json
*.code-workspace

# IntelliJ IDEA / JetBrains
.idea/
*.iml
*.iws
*.ipr
out/
.idea_modules/

# Sublime Text
*.sublime-*
*.sublime-workspace
*.sublime-project

# Vim
*.swp
*.swo
*~
*.un~

# Emacs
*#
*.elc

# ========================================
# BACKUP & TEMPORARY FILES
# ========================================

*.backup
*.bak
*.old
*.orig
*.tmp
*.temp

# ========================================
# TERRFORM MODULE FILES (All Directories)
# ========================================

# All .terraform directories
**/.terraform/
**/.terraform.lock.hcl

# All Terraform state files
**/terraform.tfstate
**/terraform.tfstate.backup
**/*.tfstate
**/*.tfstate.backup

# ========================================
# GLOBAL COMPARTMENT
# ========================================

global/compartment/.terraform/
global/compartment/.terraform.lock.hcl
global/compartment/terraform.tfstate
global/compartment/terraform.tfstate.backup
global/compartment/*.tfstate
global/compartment/*.tfstate.backup

# ========================================
# ENVIRONMENT: DEV COMPARTMENT
# ========================================

environment/dev/compartment/.terraform/
environment/dev/compartment/.terraform.lock.hcl
environment/dev/compartment/terraform.tfstate
environment/dev/compartment/terraform.tfstate.backup
environment/dev/compartment/*.tfstate
environment/dev/compartment/*.tfstate.backup

# ========================================
# ENVIRONMENT: DEV NETWORKING
# ========================================

environment/dev/networking/.terraform/
environment/dev/networking/.terraform.lock.hcl
environment/dev/networking/terraform.tfstate
environment/dev/networking/terraform.tfstate.backup
environment/dev/networking/*.tfstate
environment/dev/networking/*.tfstate.backup

# ========================================
# EXCEPTIONS (Keep these files)
# ========================================

# Keep provider directory structure
!provider/.gitkeep

# Keep secrets directory structure
!secrets/.gitkeep

# Keep empty directories
!**/.gitkeep
```


4. **Dry run to see what you are actually adding to staged**
```bash
git add --dry-run .
```
<img width="640" height="525" alt="image" src="https://github.com/user-attachments/assets/baa16e95-084f-4ea6-896d-0e0655e15fae" />



5. **Adding to staged**

```bash
git add .
git status -s
```
<img width="779" height="754" alt="image" src="https://github.com/user-attachments/assets/ffd64ccc-df9a-4425-98b3-7a0f57222ff9" />

6. **commit**
<img width="858" height="748" alt="image" src="https://github.com/user-attachments/assets/d6725703-db70-4592-af25-53cb4b8f2008" />

a. `git branch` `git log --oneline --graph`
<img width="889" height="354" alt="image" src="https://github.com/user-attachments/assets/066c5b9e-62c4-486f-b838-1cebb91acc6e" />

**Note :-** _Before making your very first local commit, Git exists in a temporary state where running the "git branch" command will show absolutely nothing because no branch truly exists yet. If you do not explicitly create a custom branch, Git will automatically create a default branch the exact moment you make your first commit. While older versions of Git default to naming this initial branch master, modern versions of Git and platforms like GitHub now use main as the standard default name. Therefore, your first commit will establish either "main or master" as your active branch, depending on your system's current configuration._


7. **origin**
```bash
git remote add <alias> <url>
git remote -v
```
<img width="1074" height="348" alt="image" src="https://github.com/user-attachments/assets/d21c544a-2671-4103-9501-ba99dae97beb" />



8. **fetching updates from remote server**
<img width="1068" height="275" alt="image" src="https://github.com/user-attachments/assets/0225f462-b42a-4267-8db2-5059f34c3fae" />

**Note :-** _After adding a remote origin, your local Git is aware of the remote repository's web address but has no data about the actual files or branches stored there. To bridge this gap, you must fetch the information from the remote server so that your local Git can download the latest snapshot and recognize all existing remote branches. Until you run this fetch command, operations like setting an upstream tracking branch will fail because your local system is working completely blind to what actually exists on the server._


9. **link current local branch with remote specific branch**
```bash
git branch --set-upstream-to=<remote>/<branch-name>
```
<img width="1068" height="275" alt="image" src="https://github.com/user-attachments/assets/1f919a0d-e518-4839-b72a-da6d71d2d6a2" />


10. **pulling newly commit from remote branch to local branch**
```bash
git pull --rebase
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7b0dd79c-5dc9-4d32-ae4a-da804fdac464" />
<img width="1068" height="275" alt="image" src="https://github.com/user-attachments/assets/d3adb44e-5ea8-482f-b41b-9655be5b442e" />


**Note :-** _Before pushing your local commits to a shared remote branch, it is a best practice to pull the latest changes from the remote server first to ensure your local repository is up to date. If another developer has pushed new code in the meantime, your push will be rejected by Git to prevent accidental overwrites. Pulling with a rebase allows you to seamlessly integrate those remote updates by moving your brand-new local commits to the very tip of the updated branch, creating a clean, straight commit history without unnecessary merge conflicts. However, if you are working on an isolated branch where no one else is making changes, you can safely push your local commits directly to the remote server without pulling first._


11. **push**
```bash
git push origin <commit-hash>:<remote-branch
```
<img width="1068" height="275" alt="image" src="https://github.com/user-attachments/assets/4a10b776-88eb-4915-a464-5feeaa97e3a8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0ae5188e-db08-42a1-88a9-694601e0115f" />
<img width="1144" height="350" alt="image" src="https://github.com/user-attachments/assets/eeb6a094-7132-4fd5-a1a9-9d168ce14911" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8f6b58a0-29a4-4be1-b656-a1227fcd9086" />



**Note :-** _When your local branch and remote branch have the exact same name, pushing is seamless; a simple `git push` is all that is required because Git maps them automatically. However, when you explicitly link a **local master branch** to a mismatched **remote main branch** using an upstream connection, Git understands the relationship between them and will no longer give you a **no branch found** error. Even with this connection, if your local configuration is set to default pushing behavior, Git may still warn you about a name mismatch unless you explicitly tell it how to handle the different names. Setting this upstream tracking link simply creates a path for data synchronization; it does not force you to manually type out individual commit hashes every time you want to push. Instead, you can use the shortcut word `HEAD` to tell Git to automatically find your latest commit hash and send it directly to the remote branch. You only need to type a specific commit hash if you intentionally want to push an older, partial piece of your history while leaving your newest local changes behind on your computer. Alternatively, if you want to push your local code to a completely new remote branch that does not exist yet, you can create that new branch on the server, set it as the upstream tracking target, and upload your commits all at once ._







