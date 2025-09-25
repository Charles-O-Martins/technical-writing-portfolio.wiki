# Git and GitHub for Beginners
by [Charles Martins](https://www.linkedin.com/in/charles-o-martins/)

![Git and GitHub](C:/Users/PC/Downloads/IGG)

## Introduction

Software development is not an easy task. Often, more than one software engineer is needed to develop software. Collaboration is key in such instances. Think of Git and GitHub as tools that facilitate this collaboration. 

We have established [what dotnet core is](https://medium.com/@martinscharles561/getting-started-with-dotnet-core-fundamentals-and-setup-a5ba7676b16), [written our first Hello World code in C#](https://medium.com/@martinscharles561/fundamentals-of-c-programming-part-one-the-concepts-that-make-your-hello-world-a-reality-8838903ce0b1), and [understood key concepts in C#](https://medium.com/@martinscharles561/fundamentals-of-c-programming-part-two-digging-deeper-with-statements-and-arrays-317a33aa5949). Now, let's learn how to work with other software developers using Git and GitHub. 

When working with other software developers, you're either contributing to already written code or pushing new features of your own. By the end of this article, you would have learnt the following:    


> [Git and GitHub](#Git-and-GitHub)
>
> [Difference between Git and GitHub](#Git-vs-GitHub)
>
> [How to set up Git](#Setting-up-Git)
>
> [How to set up GitHub](#Setting-up-GitHub)
>
> [Branching and Merging in Git](#Branch-and-Merge-with-Git)
> 
> [Create a repository on GitHub](#Creating-a-repository)

## Git and GitHub

### What is Git?

Git is a distributed version control system, developed by [Linus Torvalds](https://en.wikipedia.org/wiki/Linus_Torvalds) in 2005. 

A distributed version control system is a type of software that allows software developers to run their own copy of the source code. It's like distributing different copies of the same software on different computers.

This is important because Software developers often work independently, even when collaborating. We do not want changes made on one engineer's computer to affect the work done on another's computer. This way, they can make changes to the source code, review the code or even update it without affecting the work of other engineers. 

Git allows you access to the entire codebase and its history (revisions) on your local machine. The beauty of Git is its ability to branch and merge. This means you can create changes without messing up the main code base, and when you are done with those changes, you can merge them into the main branch.

Git is just one of the distributed source code management systems; there are others like *Mercurial* and *Bazaar*.

Git, as a distributed version control system, helps software development teams achieve the following:

- **Clone repositories and create backup files.**

A repository contains all your project files and their revision history. Using Git, every member of the team can have their own copy of the codebase to work with. You can also clone the files and put them on a hard drive as a backup in the event that a catastrophe happens.

- **Faster builds with flexible branching and fast merging.**

You can accelerate the delivery of projects with branching and merging. It is a distributed workflow where members of the team can work on different parts of the project and merge them without having to interrupt the workflow of others.

- **Code review and swift feedback.**

Code can be reviewed and changes can be made quickly with a distributed version control system. Since developers can get a local copy, they can make changes, track changes, revert to previous changes, and debug easily.

### What is GitHub?

GitHub is a platform where developers who use Git can collaborate on open-source projects. GitHub allows members to share files, host their projects, and work on projects together. It uses Git under the hood, but has all these other features that provide benefits to its users.

While Git simply helps you track changes, GitHub provides you with many features, such as:

1. [Project management](https://www.jobsity.com/blog/a-quick-guide-to-using-github-for-project-management): GitHub has added features that can help project managers supervise software development on the platform. With [GitHub Issues](https://github.com/features/issues), project managers can create tasks (issues), assign tasks, track progress and relationships, leave notes, and make reports promptly.

2. Safely handling packages: You can safely publish and consume software packages (e.g., APIs), which may be private or unique to your team or open-source to everyone, using [GitHub Packages](https://github.com/features/packages).

3. Code safety and improved code writing: GitHub has tools to identify and analyse vulnerabilities in your code that you may have missed. Then you can review the code and make appropriate changes easily.

4. Code hosting: GitHub serves as a platform where millions of repositories are stored to be retrieved at a later time.


## Git vs GitHub

Although the purpose of Git and GitHub is to collaborate in software development, here are the key differences you have to note between the two:

- Git is a version control system that is installed and maintained on your local computer, while GitHub is a Git repository hosting service that is exclusively cloud-based.

- Git is designed to work well with text files, while GitHub expands on Git’s functionality and provides a graphical user interface.

- Git is completely open-source. GitHub, on the other hand, is a profit-for-service business; although some of its functionalities are free, it is still a paid service.

### Difference between Git and GitHub

| Category | Git | GitHub |
| -----| ----| -------|
| Definition | Git is a distributed version control system used to track changes in source code during development. It runs locally on your computer without requiring an internet connection.| GitHub is a cloud-based hosting platform that manages Git repositories. It allows developers to collaborate, share, and review code online. |
| Function  | Git handles version control, enabling you to create branches, merge code, and manage history. It focuses on source code tracking and local project management.     | GitHub provides collaboration tools like pull requests, issues, and code reviews. It builds on Git by adding project management and social coding features.   |
| Usage   | Git is used locally on a developer’s machine for code management. It can also be used with any remote server without GitHub.      | GitHub is specifically an online platform that hosts Git repositories in the cloud. It enables teamwork across different locations via internet access.  |
| Hosting | Git itself does not provide hosting services. You need a server or service provider to host Git repositories. | GitHub is a hosting service that stores repositories online. It ensures availability, backup, and version history in the cloud. |

## Setting up Git on your Windows

### Connecting Git to Windows

- _**Download Git**_: The first step is to download git on your system. Visit this site to [download the latest git version for your PC](https://git-scm.com/downloads)

- **Use the command prompt to access Git**: Once you have installed Git, you can check what version is installed.

Go to the command line on your PC and type in the command below:

The command line will display what version of git is installed. There are other git commands that you can use to see them type this into the command line:

You will get a display like this:



- _**Setup user details**_: Now it is time to set up your details for your GIT such as username and email.

Using the command line, you can set a user name using the following code:



This will set the global username as charlemartins so that when you track changes and update code using git, you will be seen as charlesmartins

You can set up a user email by typing the following into the command line:



This will set my global user email as martinscharles561@gmail.com.

You can set up a user email by typing the following into the command line:


This will set my global user email as martinscharles561@gmail.com.


- _**Create a directory and initialize it**_: Now let us create a directory from the command line, initialize the directory, and commit changes to it.

First, you create a directory using the command mkdir. Let’s name this directory BashExercises

So we enter the following into the command line:

You enter this directory using the command cd.



While inside the directory, we initialize it using:


Initializing a directory turns it into a git repository. If you have done this successfully, you should see the folder BashExercises on your laptop.


- _**Add files to Git repository**_: Now this is a git repository that you can work on, whether it is a adding a new file or updating the contents of the repository.

For instance, let’s add a text file called demo-test.

Create a text file called demo-test within the Git repo: BashExercises. like this:


The text document should contain some text like, “Hello world”.

Once you have created this document, it is important for you to append the text file to the directory; otherwise, Git will be unable to track the file. You can do this using the command git add. This is called adding a file to the staging environment.

This will make sure the file is tracked. To make sure that all your files in your directory are tracked, you check the status of your Git using git status


- _**Check Git status**_: Your Git status should indicate that you are successfully tracking changes. Next, you can commit the file. A commit is a record of all the changes that you have made. After you have used git add to add all the files you wish to commit, you can then tell git to package them into a commit using the code:

The message in quotes is important because it helps other programmers who may use your code understand why you have made that commit and what the commit does.

### Branch and Merge with Git

As I stated earlier, the best thing about git is the ability to branch and merge. So let’s branch and merge.

- _**Creating a new branch**_: If you wish to make a new feature and develop it without affecting the main code, that is where a branch comes in.


The code above creates a new branch called new-world and then moves to that branch. Now whatever changes you make will be made on that branch.

You can check what branch you are on by typing the code below into the command line:

The first branch is called master or main, and is known as the primary branch; any other branch is often named like new-world.

After working on your branch, if you wish to merge it, simply type:




And just like that, we created a repo, made a commit, created a branch, and merged it with the main branch.

If you wish to exit the branch that you are currently in and return to the main branch, use:

If you want to keep track of your files locally, then Git helps you do that, but if you wish to collaborate with a team then use GitHub. Now that we have set up Git, it is important to set up GitHub to make sure that your repositories can be shared and hosted on the cloud. This way other members of your team can track changes on a public platform.

## Setting up GitHub on Windows

- _**Sign up**_: Go to the [GitHub website](https://github.com/). Click on [sign up](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F) and follow the prompt.

Once you have signed up you can[ sign in](https://github.com/login?return_to=https%3A%2F%2Fgithub.com%2Fsignup%3Fref_cta%3DSign%2Bup%26ref_loc%3Dheader%2Blogged%2Bout%26ref_page%3D%252F%26source%3Dheader-home) to your account and get started.

- _**Create a new repository**_: As I mentioned, GitHub is very much like Git, we can also create a repository on our GitHub. The difference is you are interacting with a user interface to achieve this.

### Creating a repository 

Once you are logged in to your GitHub account, you will see something similar to the image displayed below. Click on the icon on the left depicting new to create a new repository.



Once you click on new, you will get a repository template that will help you specify the kind of repository you wish to build. There will be details like, whether the repository will be public or private, if there are licenses to add, and what files the repository will take.


Click on Create Repository, and there you have it.

Now remember that we can create a repository from the command line using Git. And we have now learned how to create a repo on GitHub.

Push repo from Git to GitHub: You can also push a local repository from the command line to GitHub.

I have created a repository called C-test. To push the repo that I have created in Git called new-world to the GitHub repository I have created, all I have to do is copy the link of the repository I posted and do the following in the command line:

add the GitHub link


push the git repo to GitHub

You will see a prompt to authenticate this action and give git access to your GitHub.

And just like that, you pushed your repo from Git to GitHub using the command line.

If you wish to create a branch of the repo that you have just pushed, you simply click the branch option on the repository.


And just like that you pushed your repo from Git to GitHub using the command line.

If you wish to create a branch of the repo that you have just pushed, you simply click the branch option on the repository.

I am adding a file called go to the branch good in the image above.

It is so much easier to use GitHub to create repositories, add branches, commit, and merge because of the graphical user interface. All you have to do is click on the icons on the screen compared to typing in commands like in Git.

So far, we have seen how Git and GitHub work. For the sake of the length of this article, I will not explain GitHub with VSCode but you can watch this video to get a hang of it:

With all the knowledge we have shared here and those in[ my previous articles](https://medium.com/@martinscharles561), you are ready to write your first C# project and host it on GitHub.

Next time we meet, we will be writing our first C# project and hosting it on GitHub!

## REFERENCES

Everhour Blog. (2023). What Is Github: Main Features, Benefits, Pricing [2023]. [https://everhour.com/blog/what-is-github/.](https://everhour.com/blog/what-is-github/)

Git vs Mercurial vs Bazaar W3schools. https://www.w3schools.blog/git-vs-mercurial-vs-bazaar

Git Installation on Windows: A Step-by-Step Guide [2022 Edition]. https://www.simplilearn.com/tutorials/git-tutorial/git-installation-on-windows.

Git Push Local Branch to Remote — How to Publish a New Branch in Git. https://www.freecodecamp.org/news/git-push-local-branch-to-remote-how-to-publish-a-new-branch-in-git/ [Accessed 28 Sep. 2023].

‌‌How to Use Git and GitHub—Introduction for Beginners [https://www.freecodecamp.org/news/introduction-to-git-and-github/](https://www.freecodecamp.org/news/introduction-to-git-and-github/)

‌The benefits of a distributed version control system. [https://about.gitlab.com/topics/version-control/benefits-distributed-version-control-system/.](https://about.gitlab.com/topics/version-control/benefits-distributed-version-control-system/)

Nelson, M. (2015). An Intro to Git and GitHub for Beginners (Tutorial). Hubspot.com. https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners.

What is GitHub And How To Use It? Available at: https://www.simplilearn.com/tutorials/git-tutorial/what-is-github.