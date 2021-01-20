## Repository

Before to start, request access to the repository.

Clone locally the project repository

    $ git clone https://github.com/brayvasq/jiffy.git

It will generate a new folder called **jiffy**.

    $ cd jiffy

## Branches
First, check the project branches

    $ git branch
The repository should have at least 2 branches, **master** and **develop**

**Master:** This branch runs the production code. Please, do not push directly to this branch, use it only in emergency cases.

**Develop:** This branch is used for local development, normally pull requests are created from here.

## Local development
Before to start, move to the develop branch and update it

    $ git checkout develop 
    $ git pull origin develop

**Create a new work branch.**

    $ git checkout -b new-branch-name

**Branch name notation:** 

New branches should be referenced with the ticket number followed by a short description. _For example:_ `2869-add-git-documentation`

**Perform changes.**

It is recommended to split large code changes into small commits

    $ git add -p # review changes
    $ git commit -m "description" # flag your changes within a new commit 
### Push the local branch
Once the task is completed, push the new branch to the remote repository and proceed to create a pull request

    $ git push origin new-branch-name

## Pull requests

All project changes are managed through pull requests. [More info.](https://help.github.com/articles/creating-a-pull-request/)

### How to create a pull request?
In the [repository page](https://github.com/brayvasq/jiffy) go to the pull requests section and click on the "New pull request" button.

Select the develop branch as the base branch and compare it with your branch and click on the create PR button.

![New Pull Request form](https://res.cloudinary.com/jose-kommit/image/upload/v1611107262/Screen_Shot_2021-01-19_at_8.46.49_PM_bevf6q.png)


Add information to the PR in order to reference it with the Notion's ticket.

![new PR form](https://res.cloudinary.com/jose-kommit/image/upload/v1611107536/Screen_Shot_2021-01-19_at_8.50.11_PM_ytbt54.png)

Once the pull request has been created, the integration server will run the testing suite. If everything is OK a check mark will be placed on the pull request page

![Test suite result](https://res.cloudinary.com/jose-kommit/image/upload/v1611107639/Screen_Shot_2021-01-19_at_8.53.30_PM_ud5vfl.png)

And your code is ready to be merged.

## Provisional branches
Provisional branches are used when a big requirement is being developed in parallel with other tasks.

