# collaboration with other developer on a branch

## master sync to branch
	//sync branch
	git pull --rebase
	git fetch
	git rebase origin/master
	//force is necessary because of master and needs to be coordinated
	git push --force

## pull in changes from branch (ie: collaborating developer)
	git pull --rebase
	//commits+push by other dev here would get wiped out by next cmd

	//do not use --force (if you get error, you need to git pull --rebase again)
	git push

	//not needed:
	git reset --hard
