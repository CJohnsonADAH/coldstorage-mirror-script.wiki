`coldstorage.ps1` is a command-line tool which is designed to be used within **Command-Line Interface** environments. It typically used from a [PowerShell](https://en.wikipedia.org/wiki/PowerShell) command-line environment or from within other PowerShell scripts.

### Command-Line Conventions ###

Command-line interfaces (or "shells") often use common conventions and abbreviations. Sometimes they use these to save keystrokes; sometimes, they inherit or mimic conventions from other CLI environments so that users can continue to use familiar commands that they learned in another shell. PowerShell uses a number of conventions that it ultimately inherits from [DOS][] and from [Unix][] command-line shells like [bash][]. 

[DOS]: https://en.wikipedia.org/wiki/DOS
[Unix]: https://en.wikipedia.org/wiki/Unix
[bash]: https://en.wikipedia.org/wiki/Bash_(Unix_shell)

Here is a cheat sheet with some common command abbreviations and conventions:

Command/Alias | Meaning | Synonyms | Example Syntax
-- | -- | -- | --
`cd` | **C**hange **D**irectory | `Set-Location`, `chdir` | `cd X:\PATH\TO\DIR`
`rmdir` | **REM**ove **DIR**ectory | `Remove-Item` | `rmdir X:\PATH\TO\DIR`
`dir` | **DIR**ectory listing | `Get-ChildItem`, `ls` | `dir X:\PATH\TO\DIR`
`ls` | Directory **L**i**S**ting | `Get-ChildItem`, `dir` | `ls X:\PATH\TO\DIR`
`cp` | **C**o**P**y | `Copy-Item`, `copy` | `cp FROMFILE TOFILE`
`mv` | **M**o**V**e | `Move-Item`, `move` | `mv FROMFILE TOFILE`
`del` | **DEL**ete | `Remove-Item`, `rm` | `del FILE1 [FILE2]...`
`rm` | **R**e**M**ove | `Remove-Item`, `del` | `rm FILE1 [FILE2]...`
`.` | the current working directory | &nbsp; | `dir .`, `cd .\SUBDIRECTORY`
`..` | the parent of the working directory | &nbsp; | `cd ..`, `dir ..\SIBLING`

