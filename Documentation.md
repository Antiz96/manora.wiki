## SYNOPSIS
zaman [OPTION] [MAN PAGE TO DISPLAY]

## DESCRIPTION
A simple tool that prints man pages in a PDF file (with vim keys support) via [Zathura](https://pwmt.org/projects/zathura/) for an easier reading.  
It also allows you to select the man page to display through a list of all the available man pages on your system generated via [Dmenu](https://tools.suckless.org/dmenu/).

## OPTIONS

If no option is passed, print the list of all the available man pages on the system, allowing you to search and select the one to print as a PDF.  
  
You can also specify the man page to open directly in the command:
```
zaman ls
```

### -v, -version
Print the current version

### -h, --help
Print the help

## EXIT STATUS

### 0
if OK

### 1
if problems (user tried to open a non-existing man page...)