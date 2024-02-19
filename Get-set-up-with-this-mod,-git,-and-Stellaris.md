This guide shows how to use git, this repository, and Stellaris to get changes from this mod, and start developing.

If you are brand new to git, I strongly recommend reading and following the steps here, in the [Hello world exercise](https://docs.github.com/en/get-started/quickstart/hello-world). You might be used to the "Hello world" scenario and sort of roll your eyes a bit, but this is a really basic exercise that teaches the fundamentals of git. Namely, how to pull a branch, make a branch, commit some code, and push your changes. If you want to collaborate with others on mod development in the future, go and do it and power up and then come back ASAP to get started :)

1. Subscribe to the Machines & Robot Expansion on Steam. Let Steam download the mod
2. Find where the mod is installed. It will most likely be under `\SteamLibrary\steamapps\workshop\content\281990\3163759042`. You can be sure by checking the description.mod file with a text editor.
3. Open your terminal app (Windows Powershell, etc) and change directory to get to the mod folder.
4. Once you are in the mod folder, type `git status`
5. If it says `Fatal: Not a git repository` then that's fine.
6. Type `git init`
7. Type `git remote add origin git@github.com:openly-retro/stellaris-machine-robot-expansion.git`
8. Type `git fetch`. Git will download some data, like what branches there are, commits, etc. You'll see lines like "Enumerating objects..."
9. If you don't already have an ssh key set up, follow first ["Creating an SSH key"](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key) and then ["Adding an SSH key to your account"](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account). SSH keys are how you will authenticate with Github, meaning, you don't have to type your password over and over to do git operations.

Congrats! you are set up.

## Get the latest changes

If you just want to track what's the latest here and try them out in game, do:
`git checkout 3.0a_alpha`, then `git pull`

That will put you on that branch. Every so often you can do `git pull` which will load new code changes automatically.

## Make a branch and start contributing

Go to the open issues and look around. Maybe there's something of interest for you to start on. Look at the homepage of this wiki for instructions on how to find something to work on.

1. Make sure you are on the `3.0a_alpha` branch. (this info might change in the future)
2. Think of a branch name appropriate for the issue. Type `git checkout -b <name_of_the_branch>`. Use underscores, don't use spaces. `checkout -b` means to branch off of wherever the 3.0a alpha branch is at.
3. Make some code changes!

## Commit often

What does this mean? It means instead of collecting a huge amount of changes, and then use the `git commit` command to lock them in, commit smaller change sets. 
When you have made a commit, you can then send it to the code repository.

**BEFORE YOU COMMIT ANYTHING!**
1. Type `git status`. Make sure you are on the branch you are working on, and not `main`. If you see output like `On branch main` when you type git status, switch back to your branch. You do not want to make commits while you are on the `main` branch.
2. If you followed the tutorial then you know how to make a commit, and push it.

## Rebase

Let's say you check out the `3.0a_alpha` branch and then you do `git checkout -b various_gui_fixes`. You make some commits, take a break for a week, come back, and you find that the 3.0a alpha branch had a bunch of changes, and you should get your `various_gui_fixes` branch up to date with the 3.0a alpha branch. Maybe someone else did some work and merged it to the 3.0a alpha branch. You want to be up to date.

How to rebase:
1. Know the name of the branch you based your new branch from. In this case it's `3.0a_alpha`
2. `git checkout 3.0a_alpha`
3. `git pull`
4. `git checkout various_gui_fixes`
5. `git rebase 3.0a_alpha`

Now either things will go fine -- git will say the refs were updated, or you might get a conflict. In which case it's time to **ask for help** if you are not familiar with this scenario. Also read [Resolving Merge conflicts after a rebase](https://docs.github.com/en/get-started/using-git/resolving-merge-conflicts-after-a-git-rebase)

## Code tools to help you

I highly recommend VS Code. It is great with search and replace. It also has two game-changing plugins. Go to the Extensions page and look for "CWTools - Paradox Language Services". This is a plugin from the community that will do syntax checking on your Stellaris code. Also get `24's Stellaris YAML Syntax` plugin.

VS Code can also help you commit code to your git branches and sync the changes with this repository. It is a nice IDE for working on Stellaris code.