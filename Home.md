# Introduction
While there are likely better solutions (some of the self-contained development environments available from other Github users look very interesting), This wiki will be primarily be used to document the process I used (and continue to use) to set up a development environment for Aleph, and my methods of working with it.

While I have faced some difficulties, Aleph is by far my favorite piece of gear (even if I do not totally understand it yet) because of the almost limitless possibilities it offers, and the fact that it makes heavy use of the C programming language.

## Official Documentation
* [Monome Aleph Docs](https://monome.org/docs/aleph/)
* [Monome Aleph Github Repository](https://github.com/monome/aleph)
* [Lines forum](https://llllllll.co/)

# Getting Started
The following sections outline my process for setting up development environments and starting to work with Aleph.* 
I have mainly been using Arch Linux, but I was also recently able to set up a working development environment in Ubuntu Server 20.04, and procedures for both are explained in the subsections below.

***PLEASE NOTE:** I am not a professional, or affiliated with Monome. This guide is primarily a way for me to document my experiences, and ***should not*** be used as an authoritative reference. It is highly recommended that users refer to, and familiarize themselves with the [official documentation](https://monome.org/docs/aleph/) before attempting to perform any operations on personal computers, or Aleph. 

## Ubuntu Server 20.04
An overview of my current Ubuntu development environment is contained in the table below.

| Resource  | Version |
| ------------- | ------------- |
| OS  | Ubuntu Server 20.04  |
| Kernel  | 5.4.0-89-generic  |
| GCC | 9.3.0 |

### Necessary Packages
Unlike Arch Linux, set-up on Ubuntu Server does not appear to require an alternate version of GCC to be installed. Simply installing the following packages and following the steps for setting up the toolchains as described in the official documentation enabled successful test compile of both the `waves` and `acid` modules.

<pre><code>sudo apt install gcc
sudo apt-get install build-essential
sudo apt-get install gcc-multilib
sudo apt-get install lib32z1*
</code></pre>
* `ia32-libs` was no longer available, and apt said that lib32z1 was the replacement.

I also installed two supplementary tools:
<pre><code>sudo apt install unzip
sudo apt install udisks2
</code></pre>

Then, I set up the avr toolchain:
<pre><code>unzip atmel-headers-6.1.3.1475.zip 
tar -xzf avr32-gnu-toolchain-3.4.2.435-linux.any.x86.tar.gz
mv avr32-gnu-toolchain-linux_x86/ avr32-gnu-toolchain
cd atmel-headers-6.1.3.1475/
cp avr ~/avr32-gnu-toolchain/avr32/include/ -R
cp avr32 ~/avr32-gnu-toolchain/avr32/include/ -R
</code></pre>

Then, Blackfin:
<pre><code>sudo cp blackfin-toolchain-elf-gcc-4.3-2014R1-RC2.i386.tar.bz2 /
cd /
sudo tar -xjvf blackfin-toolchain-elf-gcc-4.3-2014R1-RC2.i386.tar.bz2
</code></pre>

Finally, I did an update, and reboot:
<pre><code>sudo apt-get update
sudo apt-get upgrade
reboot
</code></pre>

After reboot, I added necessary items to $PATH:
<pre><code>PATH=$PATH:~/avr32-gnu-toolchain/bin/
export PATH=$PATH:/opt/uClinux/bfin-elf/bin
</code></pre>

And everything appears to be working great!


## Arch Linux
An overview of my current Arch development environment is contained in the table below.

| Resource  | Version |
| ------------- | ------------- |
| OS  | Arch Linux  |
| Kernel  | 5.14.3  |
| GCC | 4.9.4 <br /> (When working with Aleph)|

### Installing and using GCC 4.9
Although I looked through the items in the official Aleph repository prior to finding an actual unit, I never actually tried working through any of the procedures. The first time I did, I immediately experienced several issues (especially when trying to 'make' `aleph/modules/`). 

Initial troubleshooting, close reading of the official documentation, and information available on lines seemed to indicate that compatibility issues between my default version of GCC (probably GCC 10 or 11) could be the cause, and I decided to try an older version of GCC.

At the time, GCC 4.9.4 was the oldest version I could build/install successfully. And I was able to download a stable version from the [Arch User Repository](https://aur.archlinux.org/).
* **UPDATE 2021-09**: [It seems that GCC 4.9 will no longer be supported by the Linux Kernel after version 5.14](https://www.phoronix.com/scan.php?page=news_item&px=Linux-5.15-Raising-GCC). Users that decide to work with GCC 4.9 should probably continue to use 5.14 (or an earlier version) for their Aleph development environment. 


The download and installation process for AUR packages are described in the Arch wiki:
* [Arch User Repository: Installing and upgrading packages](https://wiki.archlinux.org/title/Arch_User_Repository#Installing_and_upgrading_packages)

The process for easily switching between versions of GCC can be found on Stack Overflow
* [How to temporarily change default version of GCC in Arch Linux](https://unix.stackexchange.com/questions/384780/how-to-temporarily-change-default-version-of-gcc-in-archlinux)

1. Check GCC version
<pre><code>gcc -v</code></pre>

2. If not set to GCC 4.9, create symlinks
<pre><code>sudo ln -s $(which gcc-4.9) /usr/local/bin/gcc
sudo ln -s $(which g++-4.9) /usr/local/bin/g++</code></pre>

3. Rehash gcc (remove old gcc location)
<pre><code>hash -r</code></pre>

4. To switch back (after you have finished working with Aleph), delete symlinks and rehash
<pre><code>sudo rm /usr/local/bin/gcc /usr/local/bin/g++
hash -r</code></pre>

5. Confirm the switch
<pre><code>gcc -v</code></pre>

It might be desirable to create and compile a simple program in C just to make sure everything is working at this point, but that may not be necessary.

### Setting up toolchains
Comprehensive instructions for getting and setting up the toolchains are included in readme.md file in the [official Aleph project repository](https://github.com/monome/aleph) (under the _AVR32_ and _Blackfin_ sub-headings). Overall, I found the instructions very helpful, and was able to complete the process without issue. Some things I noticed:
* It was **EXTREMELY** difficult to find/get `avr32-gnu-toolchain-3.4.2.435-linux.any.x86.tar.gz` and `atmel-headers-6.1.3.1475.zip`, but I did manage to do it eventually.
* Getting the Blackfin toolchain was much easier, and I grabbed it using `wget` (I think I ended up using a slightly different version, though, and yes, the one I use for Arch is the 64 bit version) 
<pre><code>wget https://downloads.sourceforge.net/project/adi-toolchain/2014R1/2014R1-RC2/x86_64/blackfin-toolchain-elf-gcc-4.3-2014R1-RC2.x86_64.tar.bz2</code></pre>
* I was able to add the toolchains to `$PATH` using the commands included in readme.md, and confirm they had been included.
<pre><code>PATH=$PATH:~/avr32-gnu-toolchain/bin
PATH=$PATH:/opt/uClinux/bfin-elf/bin
echo $PATH</code></pre>
* BUT (and this is probably just due to lack of experience) I did not realize that the settings were only valid for the terminal they were made in initially. In other words, (unless changes are made to .bashrc) it will be necessary to perform the `$PATH` settings again each time a new terminal is opened. 

## Memory Cards
Unfortunately, [it seems like usability may differ by manufacturer](https://llllllll.co/t/aleph-micro-sd-card-adapter-screen-flicker/6763/2). In some cases, everything may appear to load (more-or-less) normally on Aleph start-up, but odd issues will occur (i.e. no entries listed on the `Modules` page) even if the data from a working card has been copied over, and the card has been properly formatted. 


In my experience, memory cards with the following specifications appear to work without issue so far:

| Manufacturer  | Card Type | Flash Memory Type | Capacity |
| ------------- | ------------- | ------------- | ------------- |
| SanDisk  |  Micro SD w/ adapter  | SD, Micro SD, MMC | 2 GB |
| SanDisk  | SanDisk Extreme microSD | SDHC UHS-I Card, Video Speed Class V30, A1 | 32 GB |



# DSP
After the toolchains have been set up successfully, it will be possible to start interacting with/building/creating DSP modules for Aleph.

## Helpful resources
* [Aleph DSP Dev guide](https://monome.org/docs/aleph/dev/dsp/)
* [Aleph DSP Dev tutorial](https://monome.org/docs/aleph/dev/tutorial/)
* [The audio programming book](https://mitpress.mit.edu/books/audio-programming-book)
* [DSP Related.com](https://www.dsprelated.com/code.php)

## 'make'-ing existing modules (aleph/modules)
I have had good luck with `make clean` and `make deploy` (I know that regular `make` can be used, but I just prefer to do it this way). It is really easy to tell when a module has been successfully compiled, and (when an issue occurs) messages are typically helpful in troubleshooting (GCC's way of expressing itself can take some getting used to, though).

* On my Arch system, I have to use `sudo` to compile. I know this is probably an easy fix, but `sudo make clean` and `sudo make deploy` work for now (this is not necessary in Ubuntu Sever).
* When non-code issues occur, it usually means I forgot to add the toolchains to `$PATH`, and it is easy to confirm with `echo $PATH`. 
* In Arch, if the toolchains have been added, I usually check which version of GCC I am using with `gcc -v`. In my experience, versions higher than 4.9 will cause all sorts of odd errors. (I will try to add some example output to this guide at some point.)
* There is also an option for `make sim`. I have read a bit about this (and more information can be found in discussions on lines), but I have not tried it yet. (I am not a big fan of Jack, PortAudio, or PulseAudio as these tend to cause problems for me in Arch, but, since I have a working instance of Ubuntu Server, I might try in there at some point.)
* NOTE: currently, the `.lds` file for the mix module seems to be incomplete. Copying the `waves.lds` file from the `waves` directory to the `mix` directory and renaming it as `mix.lds` seems to prevent errors from occurring during compile. 

I also created a [YouTube video](https://youtu.be/Pz1lcXbiR-0) demonstrating the compile process for the mix module (and simple troubleshooting that may be necessary).

# Bees

## Compiling
* [YouTube video](https://youtu.be/3KVSsIk_pf0) showing the process
* Compiling bees will not be possible unless the contents of the `libavr32` directory are also copied when downloading the project directory from Github. Without the contents of the directory, it will not be possible to compile bees. The following method seems to work, and I was able to eliminate the avr32 related errors by doing: 
<pre><code>git clone --recursive https://github.com/monome/aleph.git</code></pre>
* May be necessary to `export LC_ALL=C` after adding avr32 and blackfin to `$PATH`.

## Loading
* Interestingly enough, it seems like having over a certain number of dsp modules in the `modules` directory on the SD card will prevent access to the setting screen to reload bees (this appears to happen with `fmsynth`, but that could just be the one that put me over the limit for modules). Deleting a couple of the modules (`.dsc`,`.ldr`) from the `modules` directory and then re-trying seems to work well.

## Example patches
Since I am still trying to figure out the best way to keep track of these, I have created a [new page](https://github.com/anorangenotepad/aleph/wiki/Bees-patch-examples), and plan to update as I am able to build more.

# Midi

## General considerations
Adding a midi device/controller can greatly expand the functionality of Aleph. The following sections contain general information for setting up controllers.

## Monome devices
For information on how to set up the Grid controller with Aleph, please refer to [Aleph Tutorial 3: Connecting a controller](https://monome.org/docs/aleph/tutorial-3/).

## Other devices
While many of the steps necessary to set up Monome midi devices/controllers (Grid, Arc) seem to be included in the [official Aleph tutorials](https://monome.org/docs/aleph/tutorial-0/) the process for setting up controllers from other manufacturers can be challenging (especially for older devices). For a list of devices, including notes and (basic) documentation, please refer to [Specific Midi device info](https://github.com/anorangenotepad/aleph/wiki/Specfic-Midi-device-info)

For other devices, [Alsa](https://www.alsa-project.org/wiki/Main_Page) can be used to to simplify the process of confirming channels, mappings, and values.

### Necessary Alsa packages*
<pre><code>alsa
alsa-utils
</code></pre>
* For Ubuntu and/or Arch Linux.
* Make sure to reboot after install to prevent error(s), such as
<pre><code>ALSA lib seq_hw.c:466:(snd_seq_hw_open) open /dev/snd/seq failed: No such device
Cannot open sequencer - No such device
</code></pre>


### Checking Midi mappings/values
* NOTE: The information bellow was copied from [USB Midi Keyboards (Arch Wiki)](https://wiki.archlinux.org/title/USB_MIDI_keyboards). Please refer to the Arch Wiki for more comprehensive information.

1. Plug the midi controller into the computer (for Virtual Machines, make sure to enable USB pass-through)

2. Output of `lsmod | grep usb` should contain the following modules: 
<pre><code>usb_midi               25348  0
snd_usb_audio          70592  0
snd_usb_lib            16640  1 snd_usb_audio
</code></pre>

3. Now type `aconnect -i` to list all MIDI input ports. The output should contain: 
<pre><code>client 72: 'MK-361 USB MIDI keyboard' [type=kernel]
    0 'MK-361 USB MIDI keyboard MIDI 1'
</code></pre>
* NOTE: The client number will likely differ.

4. Type `aseqdump -p ##`. Replace `##` with the client number of your keyboard. You should see: 
<pre><code>72:0   Active Sensing
</code></pre>

5. Press a key, or turn a knob to confirm the channel, mapping, and value
<pre><code> 72:0   Note on                 0  65  94
 72:0   Note on                 0  65   0
</code></pre>


