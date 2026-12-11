# Welcome to GitLab training!

We will learn to use git with VSCode so you could work with our team's files without having to rely on the web interface. Web interface is not bad, it just lacks some features that git with VSCode offers, mainly being able to see the changes you made and comparing them to the original.

### Installing Git and VSCode

In case you don't know whether you have installed Git and VSCode already, check it first: on Windows, press Windows key and search for the applications. If you don't see them listed, then download and install them:
- [VSCode](https://code.visualstudio.com/download)
- [Git](https://git-scm.com/install/)

### Git setup and cloning a repository

Setting up Git requires you to have an SSH key file on your computer. Our team guidelines have a pretty comprehensive guide on how to set up Git for your computer. Before you start following the guide, note a few things:

- use your university email address for generating the SSH key
- when you reach section `a) Fresh start`, then pay attention to the part where you clone the repository. You should find the repository `gitlab_training` in our team's GitLab, click on `Code` and copy the link from `Clone with SSH` section. This will let you clone the repository using Git command line, something like: `git clone example@example.com:test/test.git`. Then follow the instructions
- take note of which folder you are in when you run the command!

![alt text](img/clone_url.png)<br>
**This is where you can find the url for cloning the repo.**

Proceed to our Lab Guidelines on [setting up Git here](https://kodu.ut.ee/~kmoch/geopython2025/Py_07/fair_github.html#use-basic-git-and-github).

### Branches of a repository

Once you have cloned the repository, you could normally start making changes and that's mostly how you would work. However, sometimes we make a branch along the main project. This is essentially an independent line of development that uses the main project as its core to build on top of it. Let's say you want to add a new markdown file to your live project, but you don't want the public to see it before it's finished. This is what branches are for: you keep building on the main project on the side and when the addition is complete, you can add it to the main project.

![alt text](img/git_branches.png)<br>
**This is how git branches work.**

Since we have many people working on the same repository, we will work on a few separate branches. To pick a different branch, just click on the button that says `master*` (or whatever your current branch is named) in the bottom left corner of your VSCode window. This opens the dropdown menu where you can open the branch selection. You are assigned to groups of 2 or 3, select a branch that contains your name.

![alt text](img/branch_selection.png)<br>
**Branch selection process**

### Updating files

Once you have switched to a branch containing your name, you can see that the branch contains markdown files named after class participants. Pick the file with your name and make some changes to it by writing something. After you have edited the file, you should see that the file appears in `Source Control` tab under `Changes`:

![alt text](img/source_control_changes.png)<br>
**List of modified files.**

This is a great way to keep track of which files you have modified during  your session. Take note of the letters after the file names:
- **U** means Untracked: a new file that has been added
- **D** means Deleted: you have delted a file that was in the repository before
- **M** means Modified: an existing file that's been changed

Git also helps you keep track of which lines you have modified (blue), added (green) or deleted (red arrow) on the left side of the screen. The changes are also marked on the scroll bar on the right to quickly move between them when dealing with larger files.

![alt text](img/file_modifications.png)<br>
**Modification markings inside the file.**

You can also view all the changes by clicking on the changed file under `Source Control` tab. This opens the file and shows its original state along with your changes.

![alt text](img/file_modifications_comparison.png)<br>
**Original file in red with changes in green.**

### Pushing the changes

Take a good look at your `Source Control` tab and make sure that it contains only the changes that you actually wanted to make. Once you have confirmed that everything is correct, you can stage the file(s) you want to commit (click `+` after the file name). Once you have staged the changes, you need to commit them by clicking `Commit`. This opens a commit message window. In this window you can type the title of your commit and then optionally a commit message.

It is also a good practice to tag the issue you were working on within the project so your commit will be listed under the issue. To do this, just add a hashtag (`#`) with issue number to the end of your commit, for example: `Updated readme #3`. Once you have added a commit message, click `Push` in the bottom right hand of the window.

Congratulations on your first commit!

Check out this example commit below. First is the commit view on GitLab. Marked in red is the commit code, yellow is commit message title and green is the tag referring to an issue in this project. The image below shows the issue view: marked in green is the issue number and in red you can see a commit that mentions the issue. This is great for documentation as it helps to relate changes to concrete issues.

![alt text](img/commit_and_issue_relation.png)<br>
**This is how you can relate a commit to an issue.**


### Be careful what you push

Not everything in your code should always be pushed to the main branch for everyone else to see. Sometimes your code could contain usernames, passwords or some other sensitive data that you might not want to share. Make sure something like this doesn't get pushed because once it's in the repo it stays there, because that's the point of version control. You can always go back and check who changed what and when.

If you have some kind of files in  your repository that should stay only on your computer, then you can make a .gitignore file for them. Files listed in .gitignore are ignored by Git and don't appear in version control tab, so you can't accidentally push them. This is done for .env files for example.

![alt text](img/gitignore_example.png)<br>
Example on how to use gitignore.

Try to create a file named `private_markdown.md` in your repository. Take note that even though it is a new file it does not appear under `Source Control` tab. This is the beauty of gitignore. You can try this with any other file and see the magic at work: let's go ahead and do that.

Create a new markdown file and add it to .gitignore file. Now stage, commit and push your changes to the .gitignore file so that you could make sure that your file is ignored by Git in the future as well. However, **your file name will be visible** because it is in .gitignore file that will be pushed to the repository. So keep that in mind.

### Push race

You were working on the same .gitignore file in your branch and both of you tried to push different changes to the same file. The one who pushes first is successful, others will have to integrate his changes before being able to push theirs. This can happen sometimes, but it can mostly be avoided by pulling the changes first.

### Restoring previous versions of files

Git is a version control tool, so it enables you to restore files to a certain commit state. Note that this means only the file versions that had been pushed online, not the changes you locally made at some point and didn't commit. Restoring a file uses a simple one line command. Before doing it, make sure you don't have any changes in the file you are about to restore because they will be overwritten. Open git bash in your working directory and use the command in this format:

```bash
git restore --source=abc1234 -- README.md
```

- `restore` is the command you are passing to Git
- `abc123` is the ID of the commit where you have the file in the version that you want (check the image on where to find the code)
- `README.md` is the name of the file you will be restoring. Always include the file name and the extension

Running this command restores only the specified file to the version ID you provided. You can then review the changes and push if you'd like.

![alt text](img/commit_id_vscode.png)<br>
**This is where you can find the commit ID in VSCode.**


![alt text](img/commit_id_gitlab.png)<br>
**Alternatively you can open the repository in GitLab, check the history and find the commit IDs from there.**

## Wrapping up

That's it, these are the basics of Git! Of course there is a bit more to learn, but what we covered should be enough to get you started on version control with VSCode and Git.

When working with git, remember this basic workflow:
Open the project → check your branch → pull → edit and save → review the diff → stage → commit → push

You can also mix in a pull before staging to make sure you have all the recent changes before pushing.

![alt text](img/git_basic_workflow.png)
**Basic Git workflow.**