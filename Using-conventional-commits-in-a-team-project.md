## Using conventional commits in a team project

During the final project for the minor Web Design & Development we had to work in a team of 3-4 developers to build a web application for a client. When collaborating in a project it can be challenging to keep the documentation concise and easy to follow. It is especially important to keep the documentation of a project specific and write it in a way that other people can understand it. This of course because the people that are going to be reading the documentation are the other developers you are collaborating on a project with. 

To keep the documentation and specifically the commit history concise and specific, we used _conventional commits_. Put simply conventional commits are a standard for writing explicit commit histories. Just like there are certain conventions we like to follow in Javascript, conventional commits provide a way to keep the commit history explicit and and specific, for yourself and also your colleague developers.

### Conventional commits in practice

The commits should contain the following structural elements, to communicatie the intent of your commit to the consumers of the library you are collaborating in:

1. **feat:**: a commit of the type feat introduces a new feature to the codebase

**Example**

Let's say you've just made it possible in an application for users to register and login. An appropriate commit message for this would be:

``
feat: authentication finished, users can register themselves and log in
``

2. **fix:**: a commit of the type fix patches a bug in your codebase

**Example**

You've just fixed a bug where the images on the application weren't rendered in the correct size. You fix the bug and the commit message for commit like this would be:

``
fix: images render with the proper size now
``

Other type of commits that are allowed for example are:

3. **chore:**: use this when you are updating grunt tasks, no changes to the production code are made.
4. **style:**: these type of commits are used when changes to the visual design of an application are made.
5. **docs:**: changes to the readme of a library can be used with the type docs for example.
6. **refactor:**: when you've refactored something in the codebase, a feature for example, you use the type refactor as a commit message.

### The advantages of using conventional commits

1. Make your commits easier to read for yourself and the developers you're collaborating with.
2. Communicating the nature of changes to teammates and stakeholders
3. Make it easier for other people to contribute to your project.
4. A explicit and structured commit history.

Finally, I think conventional commits are really useful and I will probably be using this for my future projects from now on. The structure it brings to your project is really nice and it is a useful tool that brings order and structure to your workflow. 

### Sources

I used the following sources to write this article:

- [Conventional Commits Documentation](https://www.conventionalcommits.org/en/v1.0.0/)
- [Conventional commits, the future of Git](https://dev.to/colewalker/conventional-commits-the-future-of-git-32gg)


