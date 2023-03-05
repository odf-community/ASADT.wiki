# Installing ASADT

## Required Script Dependencies

The following packages are required in order for ASADT to properly function. These packages are included in both Kali Linux & Parrot Linux .DEB repositories. It is not recommended to operate the ASADT script on a non Kali/Parrot System, or you may lose full compatibility, end even harm your operating system.

`sudo apt-get install` `zenity` `nmap` `nikto` `wpscan` `dnsmap` `dmitry` `assetfinder` `msfpc` `sqlmap` `thc-ssl-dos` `bash` `curl` `unzip` `wget`

> The packages `curl` `unzip` & `wget` are required to update the program via the script update argument or use the quick install command via the terminal, The `bash` package is required to operate the entire script, as it is written in `Bash-Prog Framework`. It is also suggested you have the `sudo` package installed and properly configured. The package `expr` is also used within this project, this package should automatically come installed on most Debian operating systems, if not, please find and install it parents to be used.

> If you are building within a Kali Linux or Parrot Linux Docker Image, a window manager & desktop environment are required to use `GTK_DISPLAY`. To add these required elements, please execute `sudo tasksel` within your Docker terminal

<br>

## Building ASADT

### Method 1 - Quick Build Terminal Command

To automatically build the most recent release package, please execute the following command within your bash terminal;

`sudo` `bash` `< <(curl -L https://raw.githubusercontent.com/odf-community/ASADT/main/builder.sh)`

> If you are concerned about code execution, please note our entire project is open-source and licensed under GNU_GPL V3, and all code is viewable via the github website, or by downloading a local copy.

<br>

### Method 2 - Manual Clone & Build

To manually build the most recent release package, please complete the following steps within your bash terminal;

1. cd ~/Downloads && git clone https://github.com/odf-community/ASADT.git
2. cd ASADT
3. chmod +x builder.sh
4. bash builder.sh
5. Complete on-screen prompts.
6. DONE!