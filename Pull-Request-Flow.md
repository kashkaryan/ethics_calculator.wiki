# PR Flow
* Create a new branch:
`git checkout -b examplebranch`

* Stage relevant code:
`git add ....`
(add all extraneous and large files and folders to .gitignore before this step)

* Commit code with descriptive message:
`git commit -m "....."`

* Push code to remote:
`git push --set-upstream origin examplebranch`

* Click the create Pull Request button to create a pull request

# Branches
* main is our deployment branch
* main-dev is our deployment branch which contains local environment configurations and tests <br />
All code should be committed to main-testing first to ensure correct implementation. Then the code will be pushed to our deployment branch.