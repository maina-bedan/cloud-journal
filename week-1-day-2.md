# Week 1, Day 2: Linux basics

## What I practised
- Moving around and managing files:
  `pwd`, `mkdir`, `cd`, `ls`, `cat`, `cp`, `rm`
- File permissions with `ls -l` and `chmod`
- Writing and running a small script
- Searching a practice log with `grep`
- Finding and stopping a process with `ps` and `kill`

## A problem I solved
My script `greet.sh` returned "Permission denied".
I checked it with `ls -l`, saw there was no execute
permission, ran `chmod u+x greet.sh`, and it worked.

## What I learned
- `r` is read, `w` is write, `x` is execute.
- `grep` shows the lines that match a word,
  and `grep -c` counts those lines.
- A PID identifies a running process.
- A `>` prompt can mean I left a quote open.
  Ctrl+C cancels it.

## Blocked
CloudShell wouldn't start because AWS was still verifying my new account. I practised on Ubuntu instead.
