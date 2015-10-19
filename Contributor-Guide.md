1. Fork the repo
2. Clone your fork locally
	git clone https://github.com/yourGitHubUserName/repo.git
3. Optional: Add the original repo as the remote repo
	This is for rebasing in case changes are made to the base repo while you’re working
	git remote add base https://github.com/zendtech/IbmiToolkit.git
4. Create a local feature branch that's descriptive of the issue you're working on
	git checkout -b [branch name]
5. Commit changes locally
	git add [selection]
	git commit -m ‘[commit message]’
6. Push changes to feature branch in forked repository
	git push origin [branch name]
7. Create a pull request on the original repository that compares the original repo's master branch with your local feature branch in your forked repo.
8. Wait for pull request to be merged or feedback
9. Commit and push changes to the same branch on the same fork in order to accommodate feedback
10. Optional: Once pull request has been merged delete your local and remote branches
	git branch -D [branch name]
	git push origin --delete [branch name]