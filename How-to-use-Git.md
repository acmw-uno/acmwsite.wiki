**Git is a version control system that ACMW will be using to manage their projects.** 

# Git allows for:
* A central repository that every member of the project will have access to.
* Changes to be easily made and deployed to projects.
* Branches that allow for different development stages and the creation of features.
* Access to projects across many different machines.

# Getting access to the git repository
### To clone a repository to your local machine:  
  * Navigate to where you want the repository in the terminal.  
  * Then type in `git clone https://github.com/acmw-uno/the_repository_name.git`   

### To access in [Cloud9](https://c9.io/):
  * Login to your account.  
  * Click _Create New WorkSpace_.  
  * Give WorkSpace name the project name.  
  * Under _Clone from Git or Mercurial URL (optional)_ input `https://github.com/acmw-uno/the_repository_name.git`  

# Git commit conventions
Once you have hit a point where you are ready to commit a change, you should add the file(s) to git using the `git add file_name` command in the terminal. When you have added all the files you would like for a given commit, you can record the changes with `git commit.` This will allow you to describe what you have changed.  

General convention for these commit messages is to have your first line be the a header under 50 characters. It should be a general description of the changes and it should be followed by a blank line. The header should be capitalized and in the imperative mood(Add instead of Adds, Adding, or Added). If the changes you made need more description than the single header can provide, you can describe them in more depth in paragraphs following the header line. Those paragraphs should wrap around 72 characters.  
#### An example of a commit:
```
Give a brief explanation of the changes made  

Here would be a more in depth description of changes made with the  
commit. These body paragraphs should wrap around the 72 character 
mark. Here you would explain the problem that this commit is solving. 
Focus on why you made the change and what it does instead of how it
is implemented. If there are any effects from the code that would be
useful to know, you can note them here as well.

Further paragraphs come after blank lines.

 - We can use bullet points too!

 - A hyphen followed by a space will denote a bulleted list.
```
Once you have written your commit and are ready to push, use the command `git push origin <current branch name>` to push the changes to the current branch. for more information on merging branches, check out the [Branch Process](https://github.com/acmw-uno/acmwsite/wiki/Branch-Process) page.