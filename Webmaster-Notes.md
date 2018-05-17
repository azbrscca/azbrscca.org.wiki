This page contains information on updating the AZBR website located at http://www.azbrscca.org/. There is also a development mirror, commonly referred to as _devsite_ that is used for testing and previewing updates before they are pushed live. The dev site is located at http://dev.azbrscca.org/.

## Deploying to the `dev` site

Deploying to the _devsite_ requires `ssh` access to the _1and1_ host.

The `dev.azbrscca.org` directory is checkout of the git repo that resides on the web server. Checkout the appropriate branch and navigate to http://dev.azbrscca.org to view the changes.

For example, if I pushed changes to a branch called `2018-updates`:
```
ssh <USERNAME>@<1AND1.HOST>
cd dev.azbrscca.org
git checkout 2018-updates
```

***Important Notes***
* **DO NOT** make or push `commit`s from this checkout
* **DO NOT** remove the `common/Common.php` file
* if you edit something and need to reset things to checkout another branch, use `git reset --hard`
* **DO** prune dead branches:
```
git checkout master
git fetch --prune
```
Sample output:
```
 x [deleted]         (none)     -> origin/some-dead-branch
```
Remove the local copy of the dead branch:
```
git branch -D some-dead-branch
```


## Deploying to the `live` site

### Set up

Deploying to the _livesite_ requires `ssh` access to the _1and1_ host and a `git remote`.

To set up the git remote, run this command while at the root level of your local checkout of out repo. You will only have to do this once unless you delete and re-clone.

```shell
git remote add livesite ssh://<USERNAME>@<1AND1.HOST><REMOTE_DIR>/git/azbrscca.org/live
```

The _USERNAME_ and _1AND1HOST_ values can be found by logging into the [_1and1_ administrative console](https://account.1and1.com/?redirect_url=https%3A%2F%2Fmy.1and1.com%2F). The _REMOTE_DIR_ value is the output of the `pwd` command after a successful `ssh` login the web server.

After the `git remote` command is run, `.git/config` should have a block like this:

```
[remote "livesite"]
        url = ssh://********@********.host/********/git/azbrscca.org/live
        fetch = +refs/heads/*:refs/remotes/livesite/*
```

### Deploying

After the desired changes have been landed on the `master` branch, checkout and update `master`.

```
git checkout master
git pull
```

Then, push to _livesite_.

```
git push livesite
```

That's it! The new changes will be pushed to a mirror of the git repo on the web server. Then the repo will be checked out, overwriting the existing `live.azbrscca.org` subdirectory and running the [[Git-post_receive-hooks]] will run the `configure.php` script. Browse to http://www.azbrscca.org/ and check out the changes.