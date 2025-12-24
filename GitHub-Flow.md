1. Create issue

1. Create a branch
    > `git checkout -b newbranch`

1. Make changes on newbranch
    > `git add .`

    > `git commit -m "commit message"`

    > `git push origin newbranch`

1. Create pull request on github

1. Resolve (merge) pull request on github

1. Delete newbranch on github
   > `> git push --delete origin newbranch`

1. Update local repository
    > `> git switch main`

    > `> git pull`

    > `or? > git pull origin main`

    > `> git branch -d newbranch`

    > `> git show`

Reference: https://docs.github.com/en/get-started/using-github/github-flow