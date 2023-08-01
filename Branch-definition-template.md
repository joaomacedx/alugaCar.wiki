# **Gitflow**

https://www.atlassian.com/us/git/tutorials/comparing-workflows/gitflow-workflow

## **Branch Main**

Everything on that branch must represent all production environments

This branch should be the basis for uploading the PRs made in Homolog

This branch should be the basis for Hotfix only, but which should be propagated to Develop afterwards

## **Branch Homolog/QA**

Everything on that branch must represent all the homologation environments

This branch should be the basis for uploading the PRs made in Develop

## **Branch Develop**

Everything on that branch must represent all development environments

This branch should be the base for any development except a Hotfix

## **Other Branches (Features)**

These are the branches related to the development of each US and/or Task

## **PR Responsibility**

- The author of the PR in develop is responsible for uploading (creating the PRs for Homolog and Main) this PR to the other branches

# **Branch update tip**

Sometimes it will be necessary to update your branch with develop to get the files sent by other collaborators, so follow the commands below:

```
git checkout develop
git pull
git checkout yourbranch
git pull origin develop
```