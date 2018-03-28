# Branch Structure
- `personal` is the base customized branch. It contains all the common changes I need.
- Every other branch is for specific devices/systems.

# Update
- DO NOT use the `bash-it update` command.
- The repository is configured with both upstream and this repo as remotes:
```
[core]
	repositoryformatversion = 0
	filemode = true
	bare = false
	logallrefupdates = true
[remote "upstream"]
	url = https://github.com/Bash-it/bash-it.git
	fetch = +refs/heads/*:refs/remotes/upstream/*
[remote "origin"]
	url = git@github.com:5310/bash-it.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
	remote = upstream
	merge = refs/heads/master
[branch "personal"]
	remote = origin
	merge = refs/heads/personal
[branch "unum"]
	remote = origin
	merge = refs/heads/unum
[branch "nuum"]
	remote = origin
	merge = refs/heads/nuum
```
- First checkout `origin/personal` and pull in all new changes from `upstream/master`
```bash
  $ git checkout personal
  $ git pull upstream/master
```
- Then checkout every device branch you want to update and rebase them to `personal`.
```bash
  $ git checkout <device-branch>
  $ git rebase personal
```
- Of course, you'd then need to force push. But this is fine.
```bash
  $ git push -f origin
```
