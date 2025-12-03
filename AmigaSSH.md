## BebboSSH: SSH2 implementation for Amiga systems (68000, GPLv3)

- https://franke.ms/git/bebbo/bebbossh
- https://news.ycombinator.com/item?id=46053262

## AmigaOS

Below settings may be similar at AmigaOS and AROS.

## MorphOS

#### Wayfarer: Modern web browser for MorphOS

https://wayfarer.icu

#### IBrowse: Fast web browser for AmigaOS and MorphOS

Some limited Javascript support. No drag drop Javascript.

For AmigaOS® 3.0, 3.1, 3.1.4, 3.2, 3.5, 3.9, 4.1FE and MorphOS.

https://www.ibrowse-dev.net

Google Search does now allow search at IBrowse:

Google Search:
"Upgrade your browser.
Your browser is not supported anymore.
Continue by upgrading to newest version. [Read more]"

From https://duckduckgo.com/duckduckgo-help-pages/features/non-javascript

Adding DuckDuckGo non-Javascript search versions, HTML and Lite, to IBrowse: 

IBrowse / Settings / Settings / GUI / URL Toolbar:

- Title: DuckHTML
- Button: Search
- URL: https://html.duckduckgo.com/html/?q=%s

- Title: DuckLite
- Button: Search
- URL: https://lite.duckduckgo.com/lite/?q=%s

IBrowse / Settings / Settings / GUI / Shortcuts, added these Shortcut Buttons:

- Aminet / http://aminet.net
- MorphOS-Storage / https://www.morphos-storage.net
- Howinfo / https://github.com/howinfo/howinfo/wiki
- Howinfo Amiga / https://github.com/howinfo/howinfo/wiki/Amiga
- Howinfo SSH / https://github.com/howinfo/howinfo/wiki/AmigaSSH

Also there added setting, shortcut buttons amount of rows: 2

Search related:

- http://www.ibrowse-dev.net/opensearch/
- https://mycroftproject.com/search-engines.html

#### GitDesktop: Git GUI for MorphOS, some features like GitHub Desktop or VSCode

- https://morph.zone/modules/newbb_plus/viewtopic.php?topic_id=13606&forum=12
- https://www.morphos-storage.net/?find=GitDesktop
- http://aminet.net/package/dev/misc/GitDesktop

#### About GitHub

Currently GitHub does not have good experience for IBrowse webbrowser,
so I`m searhing for alternatives.

GitHub does load GitHub wiki pages.

But sometimes GitHub shows text:
"Uh oh! There was an error while loading"

Also, cloning big Git repos at MorphOS at PPC Mac Mini that has
1 GB of RAM takes a lot of CPU power, and sometimes may get stuck,
requiring power off and power on, so I`m researching for alternatives,
like trying to get [Fossil SCM](Fossil) working at AmigaOS/MorphOS/AROS.

#### Create directories

```
makedir System:HOME
makedir System:HOME/.ssh
```

#### Changing directories

Writing command "cd" is not required.

Change to root directory:

```
:
```

Change to subdirectory:

```
subdirectoryname
```

Change to parent directory:

```
/
```

Change to directory at some drive:

```
Work:Programs/Internet
```

#### Running script file

When there is textfile, like clone.sh , that has one command per line, like this:

```
git clone git@github.com:wekan/wekan.git
git clone git@github.com:wekan/hx.git
```

Then you can run that script text file with:

```
execute clone.sh
```

There is also possibility to set script executeable, but it did not work at MorphOS:

```
protect clone.sh +e
```

It`s possible to list files, to see what permissions it has:

```
list
```

#### File locations

```
System:HOME/.ssh/config
System:HOME/.ssh/authorized_keys
System:HOME/.ssh/id_rsa
System:HOME/.ssh/someserver.pem
```

#### File format of System:HOME/.ssh/config

```
Host c2
	Hostname 192.168.0.100
	User root
	IdentityFile ~/.ssh/id_rsa

Host z
	Hostname cloud.com
	User ubuntu
	IdentityFile ~/.ssh/ubuntu.pem
```

#### SSH to remote server

```
ssh c2
```

##### MorphOS System:Applications/Transfer GUI file transfer

Transferring files like ssh/scp.

GUI like FileZilla.


#### Transfer one file at Shell

```
scp music.mod c2:/root/music/
```

#### Transfer many files recursively from local to remote server

```
scp -r filesdir c2:/root/

rsync -aur --progress filesdir c2:/root/
```

#### Transfer many files recursively from remote

```
scp -r c2:/root/filesdir .

rsync -aur --progress c2:/root/filesdir .
```

#### S:user-startup

Add these:

```
setenv HOME "System:HOME"

Assign T: System:HOME
```

Then reboot with command `reboot` at Shell , or from top menu Shutdown / Reboot.

#### Git config

This will save settings to System:HOME/.gitconfig

```
git config --global user.name "Firstname Lastname"

git config --global user.email someone@example.com

git config --global push.default simple
```

#### Cloning repo

```
git clone git@github.com:wekan/wekan.git
```

#### Committing changes and pushing to GitHub

```
git add --all

git commit -m "Fixed typo"

git push
```

#### Making a new git branch

```
git checkout -b feature-something
```

#### Listing remotes

```
git remote -v
```

#### Adding new remote

```
git remote add upstream https://github.com/wekan/wekan
```

#### Listing all branches

```
git branch -a
```

#### Getting newest changes from remote

```
git fetch upstream
```

#### Merging branch from remote

```
git merge upstream/main
```

#### Adding all changes, committing and pushing

```
git add --all && git commit -m "Fix typo" && git push
```

#### Git status, is there anything not yet committed

```
git status
```

#### Git differences, is there any changes in files

```
git diff
```

#### Git differences, is there any changes in specific file

```
git diff CHANGELOG.md
```
