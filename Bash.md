## Modernish – A library for writing programs for POSIX-based shells and utilities

- https://github.com/modernish/modernish
- https://news.ycombinator.com/item?id=44636534

## Getting decent error reports in Bash when you're using `set -e`

- https://utcc.utoronto.ca/~cks/space/blog/programming/BashGoodSetEReports
- https://news.ycombinator.com/item?id=44666984

## Moving files

Could also work with other CLI shells.
```
mv '/some/long/path/to/a/file/you/want/to/rename/'{old,new}
```
This will expand into both file paths, so you don't need to type the long path a second time. Like this:
```
mv '/some/long/path/to/a/file/you/want/to/rename/old' '/some/long/path/to/a/file/you/want/to/rename/new'
```
This will work with any command, of course.