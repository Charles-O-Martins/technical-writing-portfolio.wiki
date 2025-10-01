# Git and GitHub for Beginners
by [Charles Martins](https://www.linkedin.com/in/charles-o-martins/)

![Git and GitHub](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/IGG%20(1).jpg?raw=true)

## Introduction

Software development is rarely a solo effort. Projects can be complex, requiring multiple engineers to work together. Git and GitHub are the tools which facilitate this collaboration. 

So far, we have explored [what dotnet core is](https://medium.com/@martinscharles561/getting-started-with-dotnet-core-fundamentals-and-setup-a5ba7676b16), [written our first *Hello World* code in C#](https://medium.com/@martinscharles561/fundamentals-of-c-programming-part-one-the-concepts-that-make-your-hello-world-a-reality-8838903ce0b1), and [reviewed key concepts in C#](https://medium.com/@martinscharles561/fundamentals-of-c-programming-part-two-digging-deeper-with-statements-and-arrays-317a33aa5949). Now, it's time to learn about collaborating with other developers using Git and GitHub. 

Working as part of a team of developers means either contributing to existing codebases or building new software.

By the end of this article, you would have learnt the following: 

> [Git and GitHub](#Git-and-GitHub)
>
> [Difference between Git and GitHub](#Git-vs-GitHub)
>
> [How to set up Git](#Setting-up-Git-on-your-Windows)
>
> [How to set up GitHub](#Setting-up-GitHub-on-Windows)
>
> [Branching and Merging in Git](#Branch-and-Merge-with-Git)
> 
> [Create a repository on GitHub](#Creating-a-GitHub-account)

## Git and GitHub

### What is Git?

![Git](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/what%20is%20Git.png?raw=true)

Git is a distributed version control system developed in 2005 by [Linus Torvalds](https://en.wikipedia.org/wiki/Linus_Torvalds). 

A distributed version control system (DVCS) allows developers to have their own complete copy of a project's source code, along with its entire revision history. In simpler terms, it's like providing identical copies of a codebase to different computers. 

Why this matters

- Developers often work independently on different parts of the project.
- Changes stay in sync without breaking the codebase.
- Work can continue offline without a central server.

With Git, you can: 

- Access the main codebase and its full revision history on your personal computer.
- Create branches to test features, make changes, or fix bugs without disrupting the main project.
- Revert to earlier versions using Git’s detailed revision history.

Although Git is the most widely used DVCS, other systems like *Mercurial* and *Bazaar* also exist.

### What Teams Can Do with Git. 

Git ensures effective collaboration by allowing developers to:

1. **Clone repositories and create backup files.**

 A repository stores project files along with their history. It can exist:
- Locally (on your computer, using Git).
- Remotely (on cloud platforms like GitHub or GitLab). 

   When engineers clone a repository, Git saves a full copy of the project on their local machine or hard drive. This copy works as a backup if the main server fails. 

2. **Build Faster with Branching and Merging.**

 Branches create separate workspaces so developers can: 

- Experiment with new features. 
- Fix bugs. 
- Work on different tasks simultaneously. 

 After changes are made on branches, developers merge them back into the main project. Git tracks the changes made and ensures a smooth merging. Branches are lightweight, making software development faster. 

3. **Review Code and Provide Swift Feedback.**

 Since Git distributes full copies of the project, developers can: 

- Review code offline on their personal computer. 
- Edit and debug code faster. 
- Revert to earlier versions when needed. 


### What is GitHub?

![GitHub Features](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/GitHub%20features.webp?raw=true)

GitHub is a cloud-based platform that builds on Git. GitHub allows developers to: 

- Share files. 
- Host and manage projects. 
- Team up to work on open-source and private codebases. 

While Git helps you track changes locally, GitHub provides you with extra features. Such features include: 

1.**Project management**:

Use tools like [GitHub Issues](https://github.com/features/issues) to create and assign tasks, track progress, give feedback and generate reports.  


2. **Package handling**: 

Developers can publish software packages using [GitHub Packages](https://github.com/features/packages), whether the package is open-source or unique to the team. Anything from APIs to libraries can be shared both privately and publicly. 

3. **Code security and quality**: 

Identify and analyse vulnerabilities in the codebase by using GitHub's built-in tools. It's easier to review the code and make appropriate changes.

4. **Code hosting**: 

GitHub acts as a central hub for millions of repositories. Developers can store, retrieve, and collaborate on code from anywhere in the world.


## Git vs GitHub

![Git vs GitHub](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/Git-vs-GitHub.JPG?raw=true)

Git and GitHub both support collaboration in software development. However, they serve different purposes:  

- **Git** is a version control system installed and maintained on your local computer, while **GitHub** is a cloud-based platform that hosts Git repositories.
- **Git** works primarily with text files to manage version control, while **GitHub** expands this by adding a graphical interface and collaboration tools.
- **Git** is fully open-source, whereas **GitHub** is a paid service (with some free features) operated as a business.

### Difference between Git and GitHub

| Category | Git | GitHub |
| -----| ----| -------|
| Definition | A distributed version control system that tracks changes in source code. Runs locally without needing an internet connection.| A cloud-based platform that hosts Git repositories and supports collaboration, sharing, and reviews.|
| Function  | Manages version control: creates branches, merges code, and tracks history. Focuses on local project management. | Adds collaboration tools like pull requests, issues, and code reviews. Extends Git with project management and social coding features.|
| Usage   | Used locally on a developer’s machine. Can also connect to any remote server, not limited to GitHub. | Provides online hosting for Git repositories. Enables distributed teamwork over the internet. |
| Hosting | Provides online hosting for Git repositories. Enables distributed teamwork over the internet. | Provides repository hosting in the cloud with backup, availability, and version history.|

## Setting up Git on your Windows

### Connecting Git to Windows

#### **Download Git**: 

![Download Git for Windows](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/Download-windows-Git.JPG?raw=true)

Go to the [official Git site](https://git-scm.com/downloads) and download the latest version for Windows. 

#### **Verify installation**: 

Open Command Prompt and run: 

```bash
git --version
```

The command line will display what version of git is installed.

![git version display](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/gitversion.JPG?raw=true)


#### **Look up other available Git commands**: 

To see all available Git commands, run: 
 ```bash 
git --help
```

#### **Setup user details**: 

Configure your Git Username and email. These details will appear in your commits. 

1. **Set a global username**

```bash 
git config --global user.name charlesmartins
```


This command sets your username globally so your commits show as **charlesmartins**


2. **Set a global email**

```bash 
git config --global user.email martinscharles561@gmail.com
```

This command sets your email globally so it appears in all commits as martinscharles561@gmail.com.


#### **Create a directory and initialize it**: 

1. **Create a directory** 

```bash 
mkdir BashExercises
```

```bash 
cd BashExercises 
```

This command creates a folder called BashExercises and navigates into it. Note that the _mkdr_ command creates the directory and the _cd_ command enters it. 

2. **Initialize the directory as a Git repository** 

```bash 
git init
```

This turns the folder into a Git repository. 

#### **Add files to Git repository**: 

1. **Create a file**

The git repository appears as a folder on your laptop. You can add files or update the content of this repository. 

![BashExercises](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/BashExercises%20folder.JPG?raw=true)

![create a file](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/demotext.JPG?raw=true)

![Hello World in demo test file](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/Helloworld-Text.JPG?raw=true)
 
This creates a text file called demo-test.txt with the content Hello world.

2. **Stage the file** 

```bash 
git add demo-test.TXT
```

This adds the file to the staging area so Git can track it. 


3. **Check repository status**

```bash 
git status
```

This shows which files are staged and ready to commit. 

4. **Commit the file** 

```bash
git commit -m "committing a text file"
```

A commit records changes and includes a message explaining why you made them. The message in quotes is important because it helps other programmers who may use your code understand why you have made that commit and what the commit does.

### Branch and Merge with Git

As I stated earlier, the best thing about git is the ability to branch and merge. So let’s branch and merge.

- **Create and switch to a new branch**

```bash
git checkout -b new-world
```

This creates a branch called _new-world_ and switches to it. Any changes will now be applied to this new branch. The first branch is called _master_ or _main_, also known as the _primary branch_. 

2. **Check your branch**

```bash
git branch 
```
This shows all branches. The active one is highlighted with (*). 

3. **Merge the branch into the main branch**

```bash
git merge new-world
```
Once changes are made to the branch, this switches back to the main branch and merges changes from _new-world_. 

If you wish to exit the branch that you are currently in and return to the main branch, use:

```bash
git checkout master 
```

## Setting up GitHub on Windows

### Creating a GitHub account

#### **Sign up**: 

1. Go to the [GitHub website](https://github.com/). 

2. Click on [sign up](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F) and follow the prompt.

3. Once you have signed up, [ sign in](https://github.com/login?return_to=https%3A%2F%2Fgithub.com%2Fsignup%3Fref_cta%3DSign%2Bup%26ref_loc%3Dheader%2Blogged%2Bout%26ref_page%3D%252F%26source%3Dheader-home) to access your account.

![GitHub login](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/Frontpage%20Git.JPG)

#### **Create a new repository**: 

1. On the GitHub home page, click the **New** button to create a repository.

![new repository](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/create%20repository.webp?raw=true)

2. Fill in repository details, such as:

    - Repository name

    - Public or private visibility

    - License or README options

![fill in new repository details](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/new%20repo.webp?raw=true)

3. Click **Create repository**.

Now you have a GitHub repository.

### Push a local repository to GitHub

Suppose you already created a local repository called _new-world_ and a GitHub repository called _c-test_. To connect and push: 

1. Add the GitHub repository link:

```bash
git remote add origin https://github.com/MartinsCharles/C-test
```

2. Push your local repository:

```bash 
git push -u origin bad
```

3. Authenticate when prompted to allow Git to access GitHub.


![authenticate action](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/authenticate%20action.webp?raw=true)


Now your local repository is on GitHub.

### Create a branch on GitHub 

To add a branch directly on GitHub: 

1. Go to your repository.

2. Click the Branch dropdown.

3. Type a branch name (for example, good) and create it.

4. Add or edit files in this branch through the GitHub interface.

![create branch](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/authenticate2.webp?raw+true)


![add file to branch](https://github.com/Charles-O-Martins/technical-writing-portfolio/blob/main/images/moreauth.webp?raw=true)



## Next steps 

GitHub makes it easy to create repositories, add branches, commit, and merge with its graphical interface.

For the sake of the length of this article, I will not explain GitHub with VSCode, but you can watch this video to get a hang of it:

[![Watch the video](https://img.youtube.com/vi/mR9jhYD3bnI/0.jpg)](https://youtu.be/mR9jhYD3bnI)

With all the knowledge shared here and those in[ previous articles](https://medium.com/@martinscharles561), you are ready to: 

- Create and collaborate with other developers. 

- Commit, branch and merge changes using Git and GitHub

- Host your projects on GitHub.

👉 In the next tutorial, you’ll write your first C# project and host it on GitHub.

## REFERENCES

Everhour Blog. (2023). What Is Github: Main Features, Benefits, Pricing [2023]. [https://everhour.com/blog/what-is-github/.](https://everhour.com/blog/what-is-github/)

Git vs Mercurial vs Bazaar W3schools. https://www.w3schools.blog/git-vs-mercurial-vs-bazaar

Git Installation on Windows: A Step-by-Step Guide [2022 Edition]. https://www.simplilearn.com/tutorials/git-tutorial/git-installation-on-windows.

Git Push Local Branch to Remote — How to Publish a New Branch in Git. https://www.freecodecamp.org/news/git-push-local-branch-to-remote-how-to-publish-a-new-branch-in-git/ [Accessed 28 Sep. 2023].

‌‌How to Use Git and GitHub—Introduction for Beginners [https://www.freecodecamp.org/news/introduction-to-git-and-github/](https://www.freecodecamp.org/news/introduction-to-git-and-github/)

‌The benefits of a distributed version control system. [https://about.gitlab.com/topics/version-control/benefits-distributed-version-control-system/.](https://about.gitlab.com/topics/version-control/benefits-distributed-version-control-system/)

Nelson, M. (2015). An Intro to Git and GitHub for Beginners (Tutorial). Hubspot.com. https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners.

What is GitHub And How To Use It? Available at: https://www.simplilearn.com/tutorials/git-tutorial/what-is-github.