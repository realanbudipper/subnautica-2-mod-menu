# Security Policy

## Reporting a Vulnerability

Open a new issue in this repository and describe what happened: the Windows build,
the version shown in the overlay, and the steps that reproduce the problem.
We aim to answer within 48 hours.

Please do not publish proof-of-concept code for a problem that could affect other
users before a fix is available.

## Scope

This tool is a local, single-player utility.

It does:

- read and write the memory of the single-player game process it is attached to
- read and write game configuration and save files on the local machine
- keep a timestamped backup of files before it changes them

It does not:

- inject DLLs into protected multiplayer or anti-cheat protected sessions
- collect telemetry, analytics or crash reports
- contact any remote server
- install drivers, services or scheduled tasks
- modify the game installation or download additional components

Every file the tool creates stays inside its own folder. Removing that folder
removes everything it wrote.

## Supported Versions

| Version | Supported |
| ------- | --------- |
| 1.0.0   | Yes       |