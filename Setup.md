Error: 
`ImportError: libopencv_core.so.3.1: cannot enable executable stack as shared object requires: Invalid argument`
when running 
`%pylab notebook
import cv2`

Solution:
`**johnson@DESKTOP-UVQQJ47:~$** sudo apt-get install execstack`

`[sudo] password for johnson:`
`Reading package lists... Done`
`Building dependency tree`
`Reading state information... Done`
`The following NEW packages will be installed:`
  `execstack`
`0 upgraded, 1 newly installed, 0 to remove and 30 not upgraded.`
`Need to get 74.4 kB of archives.`
`After this operation, 233 kB of additional disk space will be used.`
`Get:1 http://archive.ubuntu.com/ubuntu bionic/universe amd64 execstack amd64 0.0.20131005-1 [74.4 kB]`
`Fetched 74.4 kB in 1s (138 kB/s)`
`Selecting previously unselected package execstack.`
`(Reading database ... 62790 files and directories currently installed.)`
`Preparing to unpack .../execstack_0.0.20131005-1_amd64.deb ...`
`Unpacking execstack (0.0.20131005-1) ...`
`Setting up execstack (0.0.20131005-1) ...`
`Processing triggers for man-db (2.8.3-2) ...`

`**johnson@DESKTOP-UVQQJ47:~$** sudo execstack -c /home/johnson/anaconda3/lib/libopencv_*`
`**johnson@DESKTOP-UVQQJ47:**~$ sudo apt-get install gtk2.0-0`
`Reading package lists... Done`
`Building dependency tree`
`Reading state information... Done`
`Note, selecting 'libgtk2.0-0' for regex 'gtk2.0-0'`
`libgtk2.0-0 is already the newest version (2.24.32-1ubuntu1).`
`0 upgraded, 0 newly installed, 0 to remove and 30 not upgraded.`
