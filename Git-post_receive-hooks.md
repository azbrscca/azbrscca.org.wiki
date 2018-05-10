## What are git hooks?

[Custom scripts when certain important actions occur](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks).

## How does the AZBR site use them?

The live site uses a `post-recieve` hook for automated steps when updates are pushed to the server via `git push livesite`, the remote described in the [[Webmaster-Notes]]. The hook is located on the server at `git/azbrscca.org/live/hooks`. Below is a copy of the entire hook code, since it is not in version control. Following that is a line-by-line walkthrough of what it does. The absolute file path in the hook is removed because that does not need to be publicly visible. To get this value, login to the server via `ssh` and then run `pwd`; the output can be substituted for `<HOME_DIR>`.


```shell
#!/bin/sh

dir=<HOME_DIR>/live.azbrscca.org
GIT_WORK_TREE=${dir} git checkout -f
find $dir -name ".gitignore" | xargs rm
eval "php $dir/configure.php live <HOME_DIR>/config/Common.php.live"
rm $dir/configure.php
```

### Walkthrough

1. Set up. The `dir` variable is only used once, but the line after got too long otherwise.
```shell
#!/bin/sh

dir=<HOME_DIR>/live.azbrscca.org
```

2. Check out the repo (`master` branch) to the `dir` location, overwriting any existing files
```shell
GIT_WORK_TREE=${dir} git checkout -f
```

3. Kill `.gitignore` because it is not needed in production
```shell
find $dir -name ".gitignore" | xargs rm
```

4. Run a script that copies in the live site `Common.php` and some `.htaccess` items. `Common.php` is not in version control because it contains absolute file paths and API access tokens. Copies of this file for the live site, development site, and for developing on a local machine are in the `config` directory on te server. The file moving this around here, `configure.php`, [is in version control](https://github.com/azbrscca/azbrscca.org/blob/master/configure.php).
```shell
eval "php $dir/configure.php live <HOME_DIR>/config/Common.php.live"
```

5. Clean up! No need to have the `configure.php` script around after it runs. Since it is in git, it will reappear via the checkout when updates are pushed to the _livesite_ remote.
```shell
rm $dir/configure.php
```