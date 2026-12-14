# Task 01 — Submission Instructions

This is our first warm-up task, focused on Embedded C. Follow the task brief shared with the team for the actual project requirements. These instructions explain how to submit your completed work.

## 1. Get access

Accept the GitHub repository invitation before cloning or pushing. Make sure Git is installed and you are signed in to GitHub using an account with repository access.

## 2. Clone and create your branch

```bash
git clone https://github.com/1obayed/gs_sys.git
cd gs_sys
git switch -c warm-up/task-01-your-name
```

Replace `your-name` with your own name, using hyphens instead of spaces. If you already cloned the repository, update your local main branch before creating a new task branch (`git switch main`, then `git pull origin main`).

## 3. Add your files

Use your dedicated folder under `Warm-up/Task-01/Submissions/`. If it has not been created yet, create it with your agreed folder name.

```text
Warm-up/Task-01/Submissions/your-name/
├── main.c
├── controller.c
├── controller.h
├── config.h
└── README.md
```

Make sure your code compiles and runs. Include compilation and execution instructions in your README. Do not upload compiled binaries or another member's files.

## 4. Commit and push

Run these commands from the repository root, replacing `your-name` with your folder and branch name:

```bash
git add Warm-up/Task-01/Submissions/your-name/
git commit -m "Submit Warm-up Task 01 - Your Name"
git push -u origin warm-up/task-01-your-name
```

## 5. Submit your pull request

Open https://github.com/1obayed/gs_sys and create a pull request from your branch into `main`. Use a title such as `Warm-up Task 01 - Your Name`. Check that the changed files are only in your own submission folder, then submit the pull request for review. Do not merge it yourself.

If anything is unclear or Git gives you an error, bring it up in the team chat so we can sort it out together.
