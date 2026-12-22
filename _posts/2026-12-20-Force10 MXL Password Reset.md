---
title: Force10 MXL Password Reset
description: >-
  Don't have physical access to your Force10 MXL switches and need to reset the password? This is how I did it.
categories: [infra]
tags: []
pin: true
media_subpath: '/assets/img/posts/Force10 MXL Password Reset'
---

## Introduction
The coach of our CCDC team is a professor at BYU and BYU requires professors to do research. He's recently gotten into simulating Lorcana matches and wants to use that for a research project. He vibe coded simulation software and set it up to run on old lab machines in his office. Eventually, his office started getting hot from all the extra compute. The CCDC team had a blade chassis (Dell M1000e) that was sitting in his office to provide spare parts for our CCDC chassis. We decided to rack it so he could move his simulations there.

## The Problem
The problem is that all the CCDC team's hardware is surplus from the university's virtualization cluster. In many cases, we don't have access to the passwords for the hardware, so we have to reset everything (though me working on the university's Platform team has definitely saved us a couple of times). The downside is that we have to be in-person in our server room to reset the hardware. Our coach purchased the cables to get networking and power set up and reset the password on the Chassis Management Controller. That's when he reached out to me to configure the switches, as I had configured the switches in the other blade chassis. 

According to all the support information I (and ChatGPT) could find online, I was supposed to be able to connect from the CMC to the switch, powercycle the switch, stay connected to the serial connection, and interrupt the startup process to enter BOOT USER mode. Unfortunately, any time I powercycled a switch, I would lose the serial connection, and the connection wouldn't restore before the boot process had started. 

Frustrated, I tried a CTRL+C after it had started booting. I figured if I could interrupt the boot process *somewhere* maybe I could get some sort of access. This presented me with:

```
# 
```

## The Solution

At first, I was curious what sort of operating system I had access to. I cd'ed to `/` and ran `ls`. The filesystem looked Linux-ish. 

```
.platform.rc cr-usr       f10          lib          sbin         var
.profile     dev          force10      mnt          tmp
bin          etc          kern         mnt2         usr
```

Since I was looking for credentials, I first looked in `/etc` for `/etc/shadow`. I didn't find it, but did find `master.password`, whose format looked like `/etc/shadow`. 
```
root:<redacted>:0:0::0:0:Charlie &:/f10:/bin/ksh
daemon:*:1:31::0:0:The devil himself:/:/sbin/nologin
operator:*:2:5::0:0:System &:/usr/guest/operator:/sbin/nologin
bin:*:3:7::0:0:Binaries Commands and Source:/:/sbin/nologin
named:*:14:14::0:0:& pseudo-user:/var/chroot/named:/sbin/nologin
ntpd:*:15:15::0:0:& pseudo-user:/var/chroot/ntpd:/sbin/nologin
sshd:*:16:16::0:0:& pseudo-user:/var/chroot/sshd:/sbin/nologin
nobody:*:32767:39::0:0:Unprivileged user:/nonexistent:/sbin/nologin
f10agent:<redacted>:101:100::0:0::/nonexistient:/sbin/nologin
```

What intrigued me was the "Charlie &" in the root user line. Looking it up, Google search AI told me that came from NetBSD and was a reference to Charlie Root, the baseball player. According to Google, it did not have a default password, but that didn't stop me (or my wife) from trying to brute force the password hash. When that didn't turn up anything, I continued looking.

Poking around, I found a `.profile` script in the root directory, which I assumed was like `bash_profile` on Linux for the root user. If I ran it, the output looked identical to the output the Dell switch printed during a normal boot. After resetting and getting back into the NetBSD shell, I took a closer look. `.profile` called `/etc/rc.cpload`. `rc.cpload` called `/sbin/rpmAppLoad` which, according to it's output, extracts the Dell binaries to set up the system. `rc.cpload` also ran `iomCPLibStartup.sh` which seemed to continue the rest of the boot process. That was definitely the script I wanted to look at next. After some experimentation, I discovered you could run `/sbin/rpmAppLoad` by hand to extract the binaries and then run a modified version of the script to stop just before running `iomCPLibStartup.sh` This is the version of the script I ran:

```bash
IF="xlpge0"
BOOTDEV=`bootinfo -b get`
ipaddr=`bootinfo -i get`
ipmask=`bootinfo -m get`
ntaddr=`bootinfo -n get`
gwaddr=`bootinfo -g get`
ethaddr=`bootinfo -e get`
export ipaddr ipmask ntaddr gwaddr ethaddr

mv /force10/rd/tgtimg/rlsrecord /f10
mkdir -p /f10/rd
mkdir -p /f10/rd/tgtimg/runtime
mkdir -p /f10/rd/tgtimg/boot
mkdir -p /f10/rd/tgtimg/bootSel
mv /force10/rd/tgtimg/boot/CPRPLP-RPM-BT-* /f10/rd/tgtimg/boot/UbootImg.bin > /dev/null 2>&1
mv /force10/rd/tgtimg/bootSel/CPRPLP-RPM-SL-* /f10/rd/tgtimg/bootSel/XLoaderImg.bin > /dev/null 2>&1

fname=""
fname=`ls /force10/rd/tgtimg/runtime/NBSDLIBCP-*`

if [ $? -ne 0 ];
then
    echo "Missing NBSD CP Library in release record.  Aborting."
fi

cd /
mv $fname $fname.lzma
xz --format=lzma -d $fname.lzma
tar -xf $fname

if [ $? -ne 0 ];
then
    echo "Error decompressing/untarring library.  Aborting."
fi

rm $fname

cd /f10

if [ ! -f ./iomCpLibStartup.sh ];
then
    echo "Startup file not found in /f10.  Aborting."
fi

#./iomCpLibStartup.sh

if [ $? -ne 0 ];
then
    echo "Startup script returned error.  Aborting."
fi
```

Doing this filled /f10 with all sorts of useful files, including the script I wanted to look at:

```
.profile                  f10passwd.conf            pkgIndex.tcl.expect
PhoneHome                 f10tcpdump                rd
auto.tcl                  f10tcpdump_remolddir      rlsrecord
bin                       history.tcl               safe.tcl
cfg_compress.tcl          init.tcl                  sbin
clish                     install.sh                sshd
clock.tcl                 iomCpLibStartup.sh        sudoers
cpuinfo.sh                memcleanup                sync_scripts.sh
dbgsetup                  misc                      tclIndex
defaultInterface.tcl      nbsdlibcpmips64eb         tm.tcl
f10Diagsh                 package.tcl               uninstall.sh
f10Services               pam_webui_config          usr
f10inetd.conf             pamd_config               word.tcl
f10inetd_external.conf    parray.tcl
```

I poked around at many of these files. f10passwd.conf only included password hashing configs, and I got lost pretty quickly in any of the tcl files. I didn't find what I was looking for until I looked at `iomCPLibStartup.sh`. Inspecting that long file with the help of ChatGPT, I noticed that it was mounting one of the system devices and reading from a file named `startup-config`, which I recognized from the ubiquitous switch command `copy running-config startup-config`. So, copying the script, I ran:

```bash
mkdir -p /f10/flash
mount -o rw /dev/ld0e /f10/flash
```

and could now see these files in /f10/flash:

```
ADMIN_DIR                 RUNTIME_PATCH_DIR         last-cold-st-config
CONFD_LOG_DIR             TRACE_LOG_DIR             normalReload
CORE_DUMP_DIR             boots.txt                 pdtrc.lo0
FTOS-XL-9.13.0.3P1.bin    earlyCliParserDbg         startup-config
```

There's probably lots of cool things to look at here, but I was interested in startup-config. Printing it to console, I saw something familiar:

```
! Version 9.13(0.3P1)
! Last configuration change at Sat Dec 19 00:08:45 2026 by default
! Startup-config last updated at Sat Dec 19 00:10:01 2026 by default
!
boot system stack-unit 0 primary system://B
boot system stack-unit 0 secondary system://A
!
hostname Dell
! 
protocol lldp 
!
redundancy auto-synchronize full
!
enable password level 15 7 <redacted>
!
username admin password 7 <redacted> privilege 15 role sysadmin
...
```
<small>_It didn't look exactly like this. I am writing this after the fact._</small>

Perfect! It looked just like the output from the `show startup-config` command. From previous experience, I knew that a Dell's switch config is basically composed of valid Dell switch shell commands, so I guessed that the switch on startup was reading the config line by line and configuring itself. In order to change the passwords, I would just have to change the startup-config file. 

While I could see the password hashes, I initially didn't have a way to edit them. The NetBSD install on the switch lacked vim, vi, nano or any other editor. I figured I could use `sed`, but I didn't want to look up the syntax and ChatGPT refused to help me circumvent "the switch's stored password verifier". It insisted I use "Dell’s supported password recovery and changing the account through the switch CLI" which didn't work. Big sad. I launched an incognito session of Chat and asked for the commands without telling it why I needed them. It gave me what I needed right away :D

I initially looked at cracking the hashes, but couldn't find any good resources on it (something about it using a proprietary version of DES. I didn't want to figure it out.) Next, I tried setting the hashes to a known password, but it didn't work for the previous reasons I mentioned. I ended up blanking out the enable password and setting the admin account to nopassword.

```
sed 's/^enable password level 15 7 <redacted>$/!/' startup-config > startup-config.tmp && mv startup-config.tmp startup-config
sed 's/^username admin password 7 <redacted> privilege 15$/username admin nopassword privilege 15/' startup-config > startup-config.tmp && mv startup-config.tmp startup-config
```
<small>*This version of sed lacks an in-place edit argument*</small>

After doing that, I rebooted the switch and let it boot normally. I could log in successfully with the username of `admin` and no password and reset the switch back to factory defaults. I then repeated the process on the second switch and added them to the switch stack with our other chassis switches. We haven't set up Proxmox yet on the new compute nodes, but the new switches were able to recieve their config from the stack so, so far, so good.
