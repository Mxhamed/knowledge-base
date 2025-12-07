### ❓ What is Git?

_Git_ is a Distributed **V**ersion **C**ontrol **S**ystem (_VCS_) that:

✔ Tracks Code Changes.

✔ Enables Collaboration.

✔ Acts as a Backup System.

---

### ⌨️ Command Line Basics

**Navigation & Inspection**:

- **`cls`** / **`clear`**: Clears the **Terminal Screen**.

- **`dir`**: Lists ALL Files and Folders in **Current Directory**.

<br>

**View Navigation**:

| Shortcut  | Action                    |
| --------- | ------------------------- |
| `Shift+G` | Jump to **End** of Output |
| `Q`       | Exit Current View/Command |

<br>

**Directory Management**:

- **`mkdir <name>`**: Creates a **New Folder**.

  ```bash
  mkdir project_files
  ```

- **`cd`**: **C**hange **D**irectory.

  ```bash
  cd documents  # Move into 'documents' Folder
  cd .. # Move to Parent Directory
  cd / # Return to Root (C:\ on Windows)
  cd <path> # Move to the Specified Path
  ```

- **Path Types**:

  | Type         | Example               | Description                |
  | ------------ | --------------------- | -------------------------- |
  | **Relative** | `cd ./projects`       | Path from Current Location |
  | **Absolute** | `cd /users/name/docs` | Full Path From Root        |

  > **Pro Tips**:
  >
  > - Press **`Tab`** to **Auto-Complete** Paths (_Or Anything Else_)
  >
  > - Wrap Paths with Spaces in **Quotes** (`""`):
  >   ```bash
  >   cd "new folder"
  >   ```

---

### 🏗️ Git Workflow and Architecture

<img src="https://i.postimg.cc/25jWghQL/Workflow.png" alt="Workflow" style="max-width: 60%; display: block; margin-inline: auto"/>

<br>

**Staging Area** Acts like a Draft to Group **Related Changes Together** (_One Feature/Bugfix_) and Prepare them for the **Next Commit**.

A **Commit** Acts like a **Checkpoint**/**Version** in Your Project, That you Can ALWAYS Revert Back to.

**Before Commit: Two Main States**:

1. **Untracked (U)**

   - Files **Not Added** to Staging Area.

   - Git **Does NOT Monitor** Changes.

2. **Tracked**

   - Files Added to Staging Area.

   - **Two Sub-States**:

     | State                      | Description                                                                   |
     | -------------------------- | ----------------------------------------------------------------------------- |
     | **Modified (M)**           | Needs to be Re-Staged for the Modifications to be Included in the Next Commit |
     | **Unmodified / Added (A)** | Ready for Commit                                                              |

---

### 📥 Getting Started

1. Open `cmd` or Terminal.

2. Run: `git --version`

   - If Installed, It will Display the Version.

   - If **NOT**, Download It from [Git's Official Website](https://git-scm.com/downloads).

---

### ⚙️ Initial Configuration

**Setting Name and Email**:

```bash
# Configure Your Identity (Required for Commits)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**Matching _GitHub_'s Branch Name**:

```bash
git config --global init.defaultBranch main
```

---

### 🛠️ Git Setup & State Inspection

- **`git init`**: Transforms the Current Folder into a New Working Directory (_Repository_) Managed and Tracked by _Git_ (_Creates a Hidden Folder Called `.git`_).

- **`git status`**: Shows the Current State of the Working Directory (_Tree_) and Staging Area.

---

### ➕ `git add`

Add Changes (_New Files, Modifications, or Deletions_) to the **Staging Area** (_Prepares for Commit_).

- **Stage Specific File**:

  ```bash
  git add index.html
  ```

- **Stage Multiple Files**:

  ```bash
  git add styles.css main.js
  ```

- **Stage ALL Changes**:

  ```bash
  git add .
  ```

<br>

🚦 **Staging Area Management**

- **View Staged Files**:

  ```bash
  git ls-files
  ```

- **Unstage Files**:

  ```bash
  git reset main.js # Remove a Single File
  git reset . # Unstage ALL Files
  ```

---

### 💾 `git commit`

Commit and Add Files from the **Staging Area** to the **Local Repository**.

```bash
git commit -m "Added a Scrollspy Feature"
```

> **Best Practices**:
>
> - You Should ALWAYS Include a **Meaningful Descriptive Message** with Each Commit.
>
> - Limit to **One Logical Change** per Commit.

<br>

📜 **Commit History**

- **View History**:

  ```bash
  git log # Detailed history
  git log --oneline # Compact View
  git log --graph   # Visual Branch Structure
  ```

<br>

- **Undo Last Commit**:

  | Command                    | Effect                                                  |
  | -------------------------- | ------------------------------------------------------- |
  | `git reset HEAD~1 --mixed` | Keeps Changes Unstaged (_Default, Can Ommit `--mixed`_) |
  | `git reset HEAD~1 --soft`  | Keeps Changes Staged                                    |
  | `git reset HEAD~1 --hard`  | Discards Changes Permanently ⚠️                         |

  ```bash
  git reset HEAD~1 # Safely Undo a Commit
  ```

<br>

- **Recover Deleted Commits**:

  ```bash
  git reflog # Find Lost Commit ID
  git reset --hard abc1234 # Restore Specific Commit, Discarding ALL Changes After it ⚠️
  ```

<br>

🎎 **Commits Naming Convention**

1. **Capitalize the First Letter**

   ```bash
   git commit -m "Add dark mode toggle" # ✅
   git commit -m "add dark mode toggle" # ❌
   ```

2. **Use the Imperative Mood** (_Like Giving a Command_)

   ```bash
   git commit -m "Implement user authentication" # ✅
   git commit -m "Implemented user auth"         # ❌
   ```

3. **Keep it Concise** (_Ideally ≤50 Characters for the Subject Line_)

<br>

**Semantic Prefixes** (_Optional but Recommended_):

| Prefix      | Purpose       | Example                               |
| ----------- | ------------- | ------------------------------------- |
| `feat:`     | New Feature   | `feat: Add search API`                |
| `fix:`      | Bug Fix       | `fix: Header overflow`                |
| `docs:`     | Documentation | `docs: Update README`                 |
| `refactor:` | Restructuring | `refactor: Authentication middleware` |
| `revert:`   | Revert        | `revert: Remove experimental feature` |

---

### 🌱 Git Branching

Creates an **Independent Workspace** (_Shallow Copy_) to Develop Features/Fixes Without Affecting the Main Codebase.

```bash
# Show All Local Branches (* Marks Current)
git branch

# Show ALL Branches (Local + Remote)
git branch -a
```

<br>

⚒️ **Branch Operations**

- Create a New Branch

  ```bash
  git branch <branchName>
  ```

- Create and Switch to a Branch

  ```bash
  git checkout -b <branchName>
  ```

- Rename the **Current Branch**

  ```bash
  git branch -M <newName>
  ```

- Navigate Between Branches

  ```bash
  git checkout <branchName>
  ```

- Delete a Specific Branch

  ```bash
  # Delete One Branch
  git branch -d feature1

  # Delete Multiple Branches
  git branch -d feature2 bugFix1
  ```

  **Key Flags**:

  | Flag | Effect                            |
  | ---- | --------------------------------- |
  | `-d` | Safe Delete (_Fails if Unmerged_) |
  | `-D` | Force Delete (_Unrecoverable ⚠️_) |

- To Recover a Commit from a Deleted Branch, **Use**:

  ```bash
  git reflog # Find Lost Commit ID
  git checkout abc1234 # Detached Head Mode
  git checkout -b newBranch # Create a New Branch with the Recovered Commit
  ```

<br>

> **Best Practices**:
>
> 1. Name Branches Clearly:
>
>    ```bash
>    git checkout -b feat/user-profile
>    git checkout -b fix/login-validation
>    ```
>
> 2. Delete Merged Branches to Avoid Clutter.

---

### 🔀 `git merge`

Locally Merges Changes from Another Branch into the **Current Branch**:

```bash
git merge fix/login-validation
```

<br>

🧬 **Merge Types**

| Type             | When Does it Happen?                                                         | What it Does:                                                                               |
| ---------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Fast-Forward** | When the Main Branch has NO New Commits after the Feature Branch was Created | Moves the Pointer Forward (_Adding Feature's Branch Commits_) WITHOUT Creating a New Commit |
| **Recursive**    | When Both Branches HAVE Commits since the Split                              | Creates a Separate **Merge-Commit** to Combine Both Histories                               |

> To Undo a Recursive Merge (_You Go 1-Step Back_):
>
> ```bash
> git reset --hard HEAD~1
> ```

<br>

🗜️ **Squash Merge**

Combines ALL Commits from the Feature/ButFix Branch into **One New Commit**

```bash
git merge --squash feat/login
git commit -m "Complete login feature"  # Required After Squash
```

<br>

🍒 **Cherry-Pick**

Applies a **Specific Commit** from Another Branch onto the Current Branch (_Creates a New Commit with a New ID_).

```bash
git cherry-pick <Commit-ID>
```

<br>

⚔️ **Merge Conflicts**

- **When Do They Happen?**

  - When **Both Branches** Edit the **Same Part** of a File Differently.

  - File Deleted in One Branch BUT Modified in Another.

- **Resolution Steps**:

1. Identify Conflicts:

   ```bash
   git status  # Shows Conflicted Files
   git diff    # Displays Change Differences
   ```

2. Resolve Manually:

   Edit Files (_Look for `<<<<<<<`, `=======`, `>>>>>>>` Markers_)

3. Complete Merge:

   ```bash
   git add .  # Mark as Resolved
   git commit -m "fix: Login validation" # Finalize Merge
   ```

4. Abort (_Cancel the Merge_) if Needed:

   ```bash
   git merge --abort
   ```

---

### 📡 Remote Repository

🔗 **Connecting to Remotes**

- **Show a List of ALL Linked Remote Repositories**:

  ```bash
  git remote -v
  ```

- **Link and Add a New Remote Repository**:

  ```bash
  git remote add origin <URL>
  ```

  > **`origin`** Could be Used as an Alias/Shorthand for the URL Later

<br>

🔃 **Syncing Changes**

- **First Push to the Remote Repository**:

  ```bash
  git push -u origin main # -u links local/remote branches
  ```

  > **`-u`**: Links Local and Remote Branches for Easier Future Pushes.

- **Subsequent Pushes**:

  ```bash
  git push
  ```

- **Pull Latest Changes**:

  ```bash
  git pull # = git fetch + git merge
  ```

<br>

🎰 **Personal Access Token**

1. Settings → Developer settings → PATs

2. Generate Token (_classic_) with non-admin Permissions.

3. Use as Password when Prompted.

<br>

🤫 **`.gitignore` File**

Prevents Sensitive/Auto-Generated Files from being Tracked

```bash
# ==================== #
# 1. OPERATING SYSTEM  #
# ==================== #
.DS_Store              # macOS folder metadata
Thumbs.db              # Windows thumbnail cache
desktop.ini            # Windows folder configs

# ================ #
# 2. DEVELOPMENT   #
# =================#
node_modules/      # Node.js dependencies (⚠️ HUGE!)
dist/              # Build output folders
*.log              # Log files
*.tmp              # Temporary files

# ================ #
# 3. EDITORS/IDEs  #
# =================#
.idea/             # JetBrains IDE config
.vscode/           # VS Code workspace
*.swp              # Vim swap files

# ================ #
# 4. ENVIRONMENT   #
# =================#
.env               # Environment variables (⚠️ SECRETS!)
.env.local         # Local overrides
.env*.bak          # Backup configs

# ================ #
# 5. LANGUAGE-SPECIFIC
# =================#
# Python
__pycache__/
*.pyc
venv/

# Java
*.class
target/

# ================ #
# 6. TESTING       #
# =================#
coverage/          # Test coverage reports
*.junit            # Test logs

# ================ #
# 7. MEDIA/BINARIES
# =================#
*.zip
*.exe
*.dll
```

<br>

**Adding Collaborators 🫱🏻‍🫲🏻**

1. Repo → Settings → Manage access → Invite a collaborator

2. Add GitHub Username(s).

3. User(s) Accept Email Invites.

<br>

**Contribution Process 🫡**

1. **Forking**:

   - Create a Personal Copy via "Fork" Button.

2. **Pull Requests**:

   - Push Changes to Your Fork.

   - Open PR via GitHub Interface.

   - Maintainer Reviews/Merges.

<br>

👥 **Downloading & Cloning a Remote Repository**

```bash
git clone <URL> .
```

> The `.` Download Files into the Current Folder (_Instead of Creating a Subfolder_).

---

### 🛟 Git Help

When Having Trouble Remembering Commands or Options, **Use**:

```bash
git <command> --help
```

Displays ALL Available Options for the **Specific `<command>`**.
