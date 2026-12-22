<!--
# -----------------------------------------------------------------------------
# AEL//bin README
# -----------------------------------------------------------------------------
# author     : Pascal Malouin (https://github.com/EGOUID0)
# assited by : ChatGPT (OpenAI)
# project    : https://github.com/alterEGO-Linux/ael-documentation
# created    : 2026-09-15
-->

# AEL//bin

AEL//bin is a collection of small command-line utilities and applications part 
of AlterEGO Linux.

## Installation

In an AEL ecosystem, AEL//bin utilities and applications are installed in 
`~/.local//bin/`.

Outside this ecosystem, we recommand installing in `~/.local/bin/`.

## List of utilities and applications.

|||
| :---------------- | :--------------------------|
|[arch-pkg](commands/arch-pkg.md)|Arch Linux package utils.|
|[busy](commands/busy.md)|A small terminal command that makes the screen look impressively busy.|
|[cheat](commands/cheat.md)|Provides an interactive interface to https://cheat.sh using `ael-fuzz`.|
|[deep-nmap](commands/deep-nmap.md)|Runs a comprehensive Nmap scan against a target using service detection, OS detection, default NSE scripts, and traceroute.|
|[deep-scan](commands/deep-scan.md)|Performs a fast port discovery with RustScan followed by a detailed Nmap scan of the discovered ports.|
|[delete](commands/delete.md)|Safely deletes one or more directories with an interactive confirmation before each deletion.|
|[dicom-tag](commands/dicom-tag)|Provides an interactive DICOM tag reference using `ael-fuzz`.|
|[directory-size](commands/directory-size)|Displays the size of the current directory and its largest immediate child directories.|
|[docker-info](commands/docker-info)|Docker status helper.|
|[easyrdp](commands/easyrdp.md)|Lightweight wrapper around FreeRDP.|
|[elevate](commands/elevate.md)|Repeats last command with sudo, if forgotten.|
|[emojis](commands/emojis.md)|Provides an interactive emoji picker for the terminal using `ael-fuzz`.|
|[extractor](commands/extractor.md)|Compressed files universal extractor.|
|[find-ls](commands/find-ls.md)|Simple file find and list.|
|[geoip](commands/geopip.md)|A lightweight Python command-line utility for retrieving IP address geolocation and network information using [ip-api.com](https://ip-api.com/).|
|[network-switch](commands/network-switch.md)|Enable or disable network connectivity.|
|[pacman-reset](commands/pacman-reset.md)|Re-initialize pacman sync, mirrorlist and keyring.|
|[processes](commands/processes.md)|Displays a detailed list of all currently running processes.|
|[ports](commands/ports.md)|Displays all listening and active TCP/UDP ports, including the processes associated with them.|
|[ps-grep](commands/ps-grep.md)|Search and inspect running processes using a compact and readable interface around `ps`.|
|[py-cleaner](commands/py-cleaner.md)|Cleans Python-generated cache files from the current directory and its subdirectories.|
|[py-server](commands/py-server.md)|Starts a Python HTTP server in the current directory.|
|[reverse-ssh](commands/reverse-ssh)|Reverse SSH connections manager.|
|[shell-info](command/shell-info.md)|Inspects the current Bash environment and displays detailed information about aliases, functions, variables, builtins, and shell keywords.|
|[show-utc](commands/show-utc.md)|Show UTC time in terminal.|
|[termbin](commands/termbin.md)|A simple AEL//bin command-line utility for sending text to [termbin.com](https://termbin.com), with optional persistent URL history.|
|[virtual-boxes](commands/virtual-boxes.md)|VirtualBox vm launcher.|
|[whoisweb](commands/whoisweb.md)|Query WHOIS web if whois port 43 is blocked on your network.|
|[word-frequency](commands/word-frequency.md)|Counts word occurrences from a file or standard input and displays them by frequency or alphabetically.|

## Source

- AEL//documentation - <https://github.com/alterEGO-Linux/ael-documentation>
- AEL//bin - <https://github.com/alterEGO-Linux/ael-bin>
