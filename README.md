# LinuxUserConsole

A Whiptail menu for everyday Linux user and group administration, so you do not have to
remember the flags for `useradd`, `chage`, `groupdel` and the rest.

## What it does

- Add, modify and delete users
- Add and delete groups
- List users and groups
- Change a user's password

## Requirements

- Linux with `whiptail` installed (the `newt` package)
- Root, because it calls `useradd`, `userdel`, `groupadd`, `groupdel` and `chpasswd`

## Run

    sudo ./project-script

## Notes

Built as a practice project for RHCSA preparation. Passwords are set with `chpasswd`, so it
is meant for lab and small-server use.
