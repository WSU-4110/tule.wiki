# Getting Started.

## Account and frameworks you will need:
- Github account
- VS Code application
- Git (installed on your computer)

## Clone Remote Repository
1. Create a theme folder in your WP themes folder, title it **NCAWebsite** (if you have don't use to WP, still create the folder somewhere)
2. Open a terminal in VS Code at the folder location. Click *Ctrl +`* to open a the terminal window\
    It will appear like so:\
    ![sample terminal view](https://github.com/Israeladebisi/NCAWebsite/wikiHow/commands%20to%20remember.md)

3. Run this command in your terminal \
    `git clone https://github.com/Israeladebisi/NCAWebsite.git`

## Link to remote branch
Branch names : yourInitials-some-meaningful-name. e.g. ioa-about-us-pages
1. Create a branch
    `git checkout -b <branch-name>`\
    e.g. `git checkout -b ioa-about-us-pages`\
    Success Message:
     > Switched to a new branch '_branch-name_'

2. Link created branch to main (remote) branch 
    `git branch --set-upstream-to=origin/main <branch-name>`\
    Success Message:
    > branch '_branch-name_' set up to track 'origin/main'.

    Run `git branch -vv` to see all branches and their upstreams.
    
    A branch with set upstream will look like this:
    >`branch-name a6838ad [origin/main] some commit message`
    
    A branch without a set upstream will look like this:
    >`branch-name 0ad4ead some commit message`

## Add New code/files/folders
**Make sure to add all your new content in the NCAWesite theme folder.**

## Add(Push) Code to Remote Branch
Make sure you to test your new/modified code before pushing.
(optional) Run `git status` to see all your new files in the terminal.
Unstaged(not-added) files will appear in <span style="color:red">red</span>.\
Staged file will appear in <font style="color:green">green</font>.

1. Stage (prepare) your code to be saved (committed).
    Run `git add <file-name>`
    Run `git add .` if there are multiple files to push

2. Save your code.
    Run `git commit -m 'some SHORT meaningful message/summary of your new code'`
    Sample success Message: 
    > [branch-name ed3ac5f] added images
    > 1 file changed, 0 insertions(+), 0 deletions(-)
    > create mode 100644 wikiHow/images/terminal.png

3. Push to remote branch.
    Run `git push origin <branch-name>`.
    This might cause an error if the upstream is not set properly. If it errors, run `git push origin HEAD` or `git push` as suggested in the terminal.

    Sample success message:
        ![sample push success message](/images/success-push.png)

        Click/Follow the link remote:  https://github.com/Israeladebisi/NCAWebsite/pull/new/branch-name * to make a Pull Request.
        
## Making a Pull Request
1. Leave a comment on what is in the new code
2. Set reviewers. Select **at least 2 reviewers** to keep the team up to date.
3. Click Create Request button.
![create PR](/images/create-pr.png)
    Your job is done. Cue happy dance!
