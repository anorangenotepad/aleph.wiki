# Introduction
While there are likely better solutions (some of the self-contained development environments available from other Github users look very interesting), This wiki will be primarily be used to document the process I used (and continue to use) to set up a development environment for Aleph and my methods of working with it.

While I have faced some difficulties, Aleph is by far my favorite piece of gear (even if I do not totally understand it yet) because of the almost limitless possibilities it offers, and the fact that the source code is primarily written in C.

## Current development environment 
* OS: Arch Linux (VM)
* Kernel version: 5.14.3
* GCC version: 4.9.4 (switched when working with Aleph)

# Getting Started
The following sections outline my process for setting up a development environment and starting to work with Aleph. 

**PLEASE NOTE:** I am not a professional, and it is highly recommended that users refer to, and familiarize themselves with the official documentation. This guide is primarily a way for me to document my experiences, and should not be viewed as an authoritative reference. 

## Installing and using GCC 4.9
Although I had looked through the items in the official Aleph repository prior to finding an actual unit, I never actually tried working through any of the procedures. The first time I did, I immediately experienced several issues (especially when trying to 'make' the DSP modules). Initial troubleshooting, close reading of the official documentation, and information available on lines seemed to indicate that compatibility issues between my default version of GCC (probably GCC 10 or 11) could be the cause, and I decided to try an older version of GCC.

At the time, GCC 4.9.4 was the oldest version I could build/install successfully. And I was able to download a stable version from the Arch User Repository.
* **UPDATE 2021-09**: [It seems that GCC 4.9 will no longer be supported by the Linux Kernel after version 5.14](https://www.phoronix.com/scan.php?page=news_item&px=Linux-5.15-Raising-GCC). Users that decide to try and build GCC 4.9 should probably continue to use 5.14 (or an earlier version) for their Aleph development environment. 


The download and installation process for AUR are described in the Arch wiki:
* [Arch User Repository: Installing and upgrading packages](https://wiki.archlinux.org/title/Arch_User_Repository#Installing_and_upgrading_packages)

The process for easily switching between versions of GCC can be found on Stack Overflow
* [How to temporarily change default version of GCC in Arch Linux](https://unix.stackexchange.com/questions/384780/how-to-temporarily-change-default-version-of-gcc-in-archlinux)

1. Check GCC version
<pre><code>gcc -v</code></pre>

2. Create a symlink
<pre><code>sudo ln -s $(which gcc-4.9) /usr/local/bin/gcc
sudo ln -s $(which g++-4.9) /usr/local/bin/g++</code></pre>

3. Rehash gcc (remove old gcc location)
<pre><code>hash -r</code></pre>

4. To switch back (after you have finished working with Aleph), delete symlink and rehash
<pre><code>sudo rm /usr/local/bin/gcc /usr/local/bin/g++
hash -r</code></pre>

5. Confirm the switch
<pre><code>gcc -v</code></pre>



