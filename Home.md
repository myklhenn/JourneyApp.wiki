According to <https://git-scm.com/>

> Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

#### git status  
prints a report of all pertinent changes to your project files since your last commit. I use this command a lot to see what is going on in my repository. This command will tell you what files you've changed, what files you've added / deleted, and other random information. Simply type:

    $ git status

#### git branch [branchname]
lists all of the local branches you currently have in your repository. Think of a branch as a separate copy of all the project files. By simply typing `git branch`, you should at least see the master branch listed in the results. The master branch is the current, working branch that will eventually be pushed into production. Therefore, while developing, you should create a feature branch for every feature you are trying to develop. To create a new branch:

    $ git branch [branchname]

To delete a branch:

    $ git branch -d [branchname]

If the branch you are trying to delete has modified files, the above command will throw an error. If you still want to delete the branch:

    $ git branch -D [branchname]

The above command is a shortcut for typing

    $ git branch -d --force [branchname]

Lastly, to list all your local branches:

    $ git branch 

#### git checkout [branchname]
switches your active branch to [branchname]. After running the `git branch [newbranch]` command, you will have created a new branch. However, if you run `git branch` next, you'll notice that the asterisk next to the current active branch hasn't moved to the branch you just created. The asterisk simply indicates the branch that you are current working on. To move to a new branch:

    $ git checkout [branchname]

Now type `git branch` again, and you'll see that your branch has changed. If you ever want to create a branch and checkout that branch at the same time:

    $ git checkout -b [branchname]

**IMPORTANT:** If you're on branch "A" and decide to create branch "B", then all the changes you've made on branch "A" will carry over to branch "B". Since this is probably not what you want, and for that reason, you should only ever create branches from the master branch since the master branch (after pulling) always represents the current working state of the repository. 

#### git add [pathspec]  
stages (or adds) files to be committed in your next commit. Every file that you add via the `git add` command will be included in your next commit. If you've modified a file in the `pages` directory called `index.html`, you would stage this file by typing 

    $ git add pages/index.html

Sometimes, you will have modified many files, all of which you would like to stage for committing. Instead of typing `git add [filename]` for each file you've modified, you can use the -A flag. For example, if I have 10 files that I modified, and I know that I want to stage all of them, I can type `git add -A` and that command will stage all 10 of the files.

#### git commit
creates a snapshot of your project files. Committing your files is equivalent to saving your files as they are for further reference. When working, you should commit your files often so that you never lose your work. To make a commit, type:

    $ git commit -m "message" [filename1] [filename2] ...

You can specify as many files as you want when you make a commit. However, if you don't want to specify each and every file and would rather simply commit all the files you've staged, you can just type:

    $ git commit -m "message"

The `-m` flag tells git that you are going to specify a commit message on the command line. Git will always force you to provide a commit message no matter what, and if you omit the `-m` flag, git will place you in your default text editor in order to specify your message. You can tell git what editor to open by default by typing this command:

    $ git config --global core.editor "emacs"

Now, whenever I omit the `-m` flag in my commit, git will automatically place me in emacs to enter my commit message. Once I enter the message and exit the editor, git will proceed with the commit. 

#### git push [remote] [branch]
pushes the changes from your local branch to your online repository. After completing a feature (hopefully on a feature branch), you'll want to "push" your changes to github so that your changes can be incorporated into the master branch. For all intensive purposes, the [remote] argument will always be `origin`, and [branch] will always be the name of the feature branch on which you did your development. For example, if I created a feature branch called "add-comments", did all my development, and now wanted to push my changes to github, I would type:

    $ git push origin add-comments 

However, just because you push your branch to the online repository on Github does not mean that your changes have been incorporated into the master branch. You'll need to submit a pull request so that your changes can be reviewed and then merged. Take a look at the [How to create a pull request wiki page](https://github.com/railsadvocate/Unitive/wiki/Pull-Requests) to figure out how to make your pull request. 

Sometimes, for whatever reason, a `git push` command will fail. If you don't know why it's failing based on the error output, then you can append the `-f` flag to the command to "force" the push to go through. So to force a push to go through for a branch called "add-comments":

    $ git push origin add-comments -f

After you push your results to Github, that should mean that you have finished whatever feature you were working on. Now you'll probably want to go off and work on another feature, so your next move should be to update the master branch with any changes that someone else may have added. To do this:

    $ git checkout master
    $ git pull 

The `git pull` command will incorporate the changes that others have made to the master branch while you were working on your feature branch. 
 
#### git pull
pulls in changes from the remote branch to your local branch. If you're on the master branch, then typing `git pull` will incorporate all the changes others have merged into the master branch since you last synced. You always want to do this before starting on a new feature. You'll want to pull in the changes on the master branch before creating a new feature branch. So to sync your local master branch with the master branch on Github, make sure you're on the master branch and then type:

    $ git pull 

#### git diff [filename]
shows you the changes you've made to a file since your last commit. For example, say you modified a file called index.html in the "pages" directory, then by typing `git status`, git would tell you that you have indeed modified index.html. For every file that `git status` says you've modified, you can run the `git diff` command. The command will simply print out all of the changes / lines of code that you've either removed or added to a file. To run the command on index.html:

    $ git diff pages/index.html

#### git log 
prints out information on your past commits. This command:

    $ git diff -10 

will print out the commit information for your previous 10 commits. This command:

    $ git diff -10 --oneline

will print out just the commit message and commit identifier for the previous 10 commits

#### Other git info
- If you ever want more information about a specific git command, you can either type `man git <command>` or `git <command> --help`

- For information on how to undo work using the `git reset` command, I would look online at the top stack overflow answers since they're really good. That topic is a bit involved so I won't cover it here. 
- Feel free to add / modify what I've written in this wiki!
 