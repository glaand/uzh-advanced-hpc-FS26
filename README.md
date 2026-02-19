# Semester Setup (Do this in Week 1)

This document describes what you need to do at the beginning of the semester. Please complete these steps in the first week.

---

## 1) GitHub Account

1. Create a GitHub account if you don’t already have one.
2. Make sure you can log in and access GitHub from your laptop with SSH Keys.

---

## 2) Setup the cscs-keygen.sh Bash File (Optional)

We recommend setting up `cscs-keygen.sh` on your laptop so you can generate your CSCS SSH key pairs directly from your local shell without logging into the CSCS login page.

### Step 1 — Download the Script

Download `cscs-keygen.sh` from this repository.

### Step 2 — Edit the Script

Open the file and set your CSCS username at the top of the script.

If you do not have a CSCS username, please contact the TAs.

### Step 3 — Move Script to ~/.local/bin

Move the script to your local bin directory:

    mkdir -p ~/.local/bin
    mv cscs-keygen.sh ~/.local/bin/
    chmod +x ~/.local/bin/cscs-keygen.sh

For Windows users: Please install and use WSL (Windows Subsystem for Linux) before proceeding.

---

### Step 4 — Check if ~/.local/bin Is in Your PATH

Check your current PATH:

    echo $PATH

Check specifically whether `.local/bin` is included:

    echo $PATH | grep "$HOME/.local/bin"

If nothing is returned, it is not in your PATH.

---

### Step 5 — Add ~/.local/bin to PATH (if needed)

For bash users:

    echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
    source ~/.bashrc

For zsh users:

    echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
    source ~/.zshrc

Verify again:

    echo $PATH | grep "$HOME/.local/bin"

---

### Step 6 — Test the Script

Close your shell, open a new one, and run:

    cscs-keygen.sh

You should now be able to execute the script from everywhere.

1. Insert your password.
2. Insert your OTP code.
3. We recommend that you set a passphrase for the key, as later on your local SSH Agent will be forwarded to the supercomputer.

---

### Step 7 — Test the Connection to CSCS (ela)

    ssh -T <your_cscs_username>@ela.cscs.ch -i ~/.ssh/cscs-key

If successful, you should be logged in or receive a successful authentication message.

---

## 3) Create Your Course Repository (NEW repo, Private)

1. Create a new GitHub repository under your account (You can fork this repository if you want).
2. Set Visibility to Private.
3. Add the teaching team as collaborators to your repository (jdpotter, Mark-Eb, glaand).

---

## 4) Recommended Repository Structure

We recommend you follow the structure used in this repo:

- Create one folder per exercise sheet (e.g., `exercise_sheet_01/`, `exercise_sheet_02/`, ...).
- At the start of each new exercise sheet, copy last exercise sheet's code into the new exercise sheet folder (if required), then continue working from there.

Example structure:

    your-repo/
      README.md
      exercise_sheet_01/
        README.md
        (your code)
      exercise_sheet_02/
        README.md
        (copy of exercise_sheet_01 code + new changes)
      exercise_sheet_03/
        README.md
        ...

### README requirements

1. Add a `README.md` at the root of your repository (brief overview + how the repo is organized).
2. Each exercise sheet folder must include its own `README.md` where you describe:
   - Your approach for that week’s exercise sheet
   - How to run your code (commands, dependencies, environment notes)
   - Any important assumptions or design choices

---

## 5) Weekly Submission Workflow

1. Commit and push your work every week.
2. Deadline: Fridays at 12:59 PM (one minute before class begins).
3. Each submission involves submitting one or multiple commits before 12:59 PM to Github and submitting a .TXT file containing a link to your repository on Teams. **Please do not submit your code directly on Teams.**

---

## 6) Grading & Deadlines

1. Late submissions are graded as zero.
2. You do not need full points on every assignment for a perfect grade. At the end of the course, two assignments will be dropped from the total points. Nevertheless, we encourage you to get all points.

---

## 7) Communication

1. Primary Channel: We encourage you to raise questions and issues during the exercise sessions first. This allows for immediate feedback and often helps other students with the same questions.

2. Follow-up via Email: If a matter cannot be resolved during a session, please email the TAs. If we are unable to resolve the inquiry ourselves, we will forward it to Doug for further review.

3. Office Hours & Meetings: If further discussion is necessary, we can arrange a dedicated meeting. These are preferentially virtual; however, we can schedule an in-person meeting on campus if it is more suitable.
