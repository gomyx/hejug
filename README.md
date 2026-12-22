# hejug

PATH variable diagnostic tool: hejug shows which executable actually runs for a command and what is wrong with your search path.

## Which python is this

Version managers, package managers and language installers all prepend their own directory, and the winner depends on the order in which startup files ran. You install an upgrade and the old version still answers. The `which` command shows the first match and leaves out the reason.

## Usage

```sh
hejug python3
hejug --doctor
hejug --trace node
```

The first lists every match in order with version, size and symlink target.

## Doctor

- Entries that do not exist or are not directories.
- Directories listed twice.
- An empty entry, which means the current directory.
- Directories writable by other users placed before system ones.
- Relative paths.

The empty entry deserves attention: a stray colon at the end of the variable lets a file in whatever folder you are standing in run as a command.

## Tracing

`--trace` starts a login shell with command tracing switched on and records which startup file added each directory. This turns an afternoon of commenting out lines into one command. Because it runs your startup files, anything they do happens again, which the tool states before proceeding.

## Aliases and functions

A binary on disk is irrelevant if the shell has an alias or function of the same name. hejug asks an interactive shell and reports those first, along with stale entries in the shell's command hash table. `hash -r` clears the latter.

## Cron and services

Scheduled jobs get a much shorter path than your terminal, which is why a script works by hand and fails at night. `--as cron` shows what would be found with that environment.

## Suggested fix

The doctor can print a cleaned value preserving the order of valid entries. It does not edit dotfiles, since the correct place for the change depends on your shell and habits.

## Exit status

0 when no problems were found, 1 when there are warnings and 2 when the named command does not exist anywhere.

## Portability

It works with bash, zsh and fish on Linux and macOS. Fish stores its path as a list, and the output is adapted to that form.

## Installing

Copy the single script to a directory that is, ideally, already on the path, or run it by its full location when the path itself is what you are repairing.

## Comparing machines

`--export` writes the ordered list of directories and the resolved version of common tools to a file, and `--compare` shows how another machine differs. This settles the usual argument about why something builds on one laptop only.

## Containers

Inside a container the path is set by the image and the entrypoint, not by your profile, and login files are often not read at all. hejug notes when it is running in one and skips advice about shell startup files.

## Lookup cost

Very long lists with directories on network mounts slow every command that is not already cached. The doctor times each entry and names the slow ones.

## Windows

Native Windows shells use different separators and lookup rules and are not handled.

## Spaces in names

Entries containing spaces or quotes are printed with escaping so that the boundaries stay obvious.
