# Find command

for files and folders/directories

`find` looks recursively from current pwd

- or the given path `find <pathtosearch> <options like name...>`
- can also be several paths in a space-delimited list `find <pathtosearch> <anotherpath> <options like name...>`

`find -type f` is for finding only *files*

`find -type d` is for finding only *directories*

`find -type l` is for finding only *symbolic links*

`find -name "*.txt"` looks for patterns in name (glob), case-sensitive
==> without the quotes (not sure difference single vs. double) the shell would attempt to interpret *.txt

`-iname` would be case-insensitive

`-path` is like name but on the entire path. * will match both / and leading dots in filename

`-ipath` then case-insensitive

Each expression is true or false for the current file. Many those expressions are chained as `-and` per default. `$ find -name "*.js" -type f` would do the and for the name and type file.

`-or` would allow for several tests: `find -name "*.js" -or -name "*.css" -type f`

`-not` to negate expression

paranthesis group expressions, but require escaping in bash.

`-exec` to do something with the results

`2>/dev/null` to direct stderr to nowhere, thus not shown in terminal any more (e.g. access denied messages)

`-ls` is an option to show results (see man for sizes 1K usually)

nicer maybe: `find ./BH21E_HA_40* -name "*_1445*" | xargs ls -lh` then with human-readable sizes (more examples online for tricky cases)

Look for recent files:
`find /path/to/directory -type f -printf '%T@ %p\n' | sort -n | tail -n 20`  
=> can be lengthy if large tree  
==> ncdu with `-e`, then m and M, would read out mtime and sort by mtime


-printf options (in single quotes):
`%T@` is seconds since the epoch, I guess this would sort properly.

Then a `ls -l` on dir would allow to check more

`-empty` to look for empty files or directories

## Do more after finding things
`find <foldername> -user <shortname> -ls`
gives a ls -l  for each result

## Examples for `find`:

Find a specific filename in only some of the present directories `find ./BH2* -name somefile.ext`
