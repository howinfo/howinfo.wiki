[Version](Version)

## Fossil Week Forever

- https://forum.lunduke.com/t/fossil-as-version-control/1029/7
- [Forever](Forever)
- [X] Use SQLite at Amiga
- [X] Use SQLite at FreeDOS
- [X] Branch
- [X] Git to Fossil
- [ ] Subversion to Fossil
- [ ] All Git repos to Fossil
- Use SQLite from shell scripts like this: Git script using Fossil repo SQLite files from shell like this: https://github.com/wekan/minio-metadata/blob/main/transfer.sh , and kanban menus like w.sh and W.BAT like this: https://github.com/wekan/wedos
  - [ ] Amiga: AmigaShell
  - [ ] FreeDOS/DOS/CMD.EXE: BAT script
  - [ ] Linux/BSD: Bash script
- [ ] All issues from GitHub => Gitea => Fossil
- [ ] All issues from [Git-Bug](https://github.com/git-bug/git-bug) => Fossil
- [ ] Wiki from GitHub => Fossil
- [ ] Website from GitHub => Fossil
- [ ] Add CGI scripts to use Fossil login
- [ ] Add kanban to Fossil

## Docs

- Fossil Debian Packaging
  - https://fossil.chungy.name/fossil-debian-packaging/index
  - https://forum.lunduke.com/t/custom-fossil-debian-packaging/4106
- [Git to Fossil](https://fossil-scm.org/home/doc/trunk/www/gitusers.md)
- [Fossil to GitHub](https://fossil-scm.org/home/doc/trunk/www/mirrortogithub.md)
- [Git vs Fossil, how it works](https://fossil-scm.org/home/doc/trunk/www/gitusers.md)
- [CGI](https://fossil-scm.org/home/doc/trunk/www/serverext.wiki)
- Fossil as a version control https://forum.lunduke.com/t/fossil-as-version-control/1029/10

## Subversion to Fossil

- ???

## Branch

From someone:

Converting Git repo of Git to fossil caused me to notice, that fossil disables symlink support by default, pretty much based on poor support from Windows. You can use `fossil settings allow-symlinks on` to change that (the WebUI admin page also has a checkbox for it, if you'd like to do it in the GUI). I've learned the "intended" way to perform branches, is doing it at the same time as the commit: https://fossil-scm.org/home/doc/trunk/www/branching.wiki#branching . I've only so far done the second form, `fossil branch new ...`, which was the closest that I figured mapped to my `git checkout -b ...` mental model. The second form will record the branch creation as a separate event from its first commit. It works, but the first form is a bit cleaner. Git's branches are just references to commits, so you can create them before or after commits and it doesn't matter.

## OpenBSD

```
su
pkg_add fossil tcl tk
/var/www/bin/fossil
/usr/local/bin/tclsh8.6
/usr/local/bin/wish8.6
```
Finding files, for example tcl:
```
ls /*/tcl*
ls /*/*/tcl*
ls /*/*/*/tcl*
```

## Mac

```
brew install tcl-tk
```

## Issues download from GitHub with Git-Bug

1. Install newest Go from https://go.dev/dl and install https://go.dev/doc/install

Docs: https://github.com/git-bug/git-bug/blob/trunk/doc/usage/third-party.md
```
cd ~/repos

git clone https://github.com/git-bug/git-bug

cd git-bug

make

sudo cp git-bug /usr/bin/

cd ~/repos

git clone git@github.com:wekan/wekan

cd wekan

git-bug bridge new wekan

git-bug bridge pull wekan
```

## Issues push from Git-Bug to GitLab

```
# You can generate a new token by visiting https://gitlab.com/-/user_settings/personal_access_tokens.
# Choose 'Create personal access token' and set the necessary access scope for your repository.
# scope: api, read_repository, write_repository

git config git-bug.bridge.gitlab.url "https://gitlab.com/"
git config git-bug.bridge.gitlab.project "wekan/wekan"
git config git-bug.bridge.gitlab.login "xet7"
git config git-bug.bridge.gitlab.token "glpat-__________"

git remote add gitlab git@gitlab.com:wekan/wekan

git bug push gitlab
```
I will test later does this work...

## Git repo to Fossil repo

Re-encoding is needed because fossil complained about character sets, that are not UTF-8.
```
mkdir -p ~/repos/fo

cd ~/repos

git clone https://github.com/wekan/wekan

cd wekan

git fast-export --all --reencode=yes | fossil import --git ../fo/wekan.fossil

cd ~/repos/fo/

fossil ui wekan.fossil
```

## Clone some Fossil repos

```
fossil clone https://fossil-scm.org fossil.fossil

fossil clone https://chiselapp.com/user/charlie/repository/fossil-kanban fossil-kanban.fossil

fossil clone https://chiselapp.com/user/sgolovan/repository/ttk-themes ttk-themes.fossil

fossil clone https://www3.sqlite.org/src sqlite.fossil

fossil clone https://www3.sqlite.org/docsrc sqlitedocs.fossil
```

## Sync some Fossil repos

You can `fossil all sync` if you want it to automatically sync all your repositories known in ~/.fossil

```
fossil sync https://fossil-scm.org -R fossil.fossil

fossil sync https://chiselapp.com/user/charlie/repository/fossil-kanban -R fossil-kanban.fossil

fossil sync https://chiselapp.com/user/sgolovan/repository/ttk-themes -R ttk-themes.fossil

fossil sync https://www3.sqlite.org/src -R sqlite.fossil

fossil sync https://www3.sqlite.org/docsrc -R sqlitedocs.fossil
```

## Tile Themes

https://chiselapp.com/user/sgolovan/repository/ttk-themes/home
```
sudo apt -y install git gitk fossil tcl tk

fossil clone https://chiselapp.com/user/sgolovan/repository/ttk-themes ttk-themes.fossil

mkdir ttk-themes

cd ttk-themes

fossil open ../ttk-themes.fossil

cd demo

wish demo.tcl
```
https://wiki.tcl-lang.org/page/Tile+themes

## Fossils Preserve Both Skin and Scales from an Ancient Sea Monster

- https://archive.ph/WRbhV
- https://news.ycombinator.com/item?id=42974896
