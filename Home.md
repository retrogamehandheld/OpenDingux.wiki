 _________________________
< Welcome to OpenDingux ! >
 -------------------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||

# What is OpenDingux?

OpenDingux is a Linux-based embedded operating system for MIPS processors, designed primarily for portable game consoles. it's designed to have low latency and minimal overhead for very high responsiveness. 

# How is it different from Cent/Ubuntu/Gentoo/MyFavDistro?

OpenDingux has been sharply pared down to use minimal resources and have minimal latency. There's only a single runlevel, effectively runlevel 1. Only a single user-facing program runs at a time, either the user interface (by default Gmenu2x) or the currently running application. Desktop package formats are not supported. The entire root filesystems is mounted read-only except for /media/data, where app packages are placed, and /media/local, where home is located.  App packages are actually miniature read-only filesystem images which are mounted as-is and run.  There are even more changes beyond this, but this is what is visible to most experienced Linux users. 

# What packages does OpenDingux use?

OpenDingux uses the OPK package format, which is a compressed file containing software which is mounted to the system, making installed software difficult to break through accidental deletions. Any OPK file stored in /media/data/apps will automatically "install" itself. Removing the file from that directory "uninstalls" the program. Note that files in /media/data/apps can't generally be overwritten in-place. 

# What about IPKs?

You're thinking RetroFW. OpenDingux doesn't use IPKs, though much of the same software for RetroFW is also re-packaged as OPKs for OpenDingux. 

# What hardware can run OpenDingux?

Device | CPU | RAM | Photo
-------|-----|-----|------
[Bittboy New PocketGo](https://github.com/retrogamehandheld/PocketGo2/wiki) | JZ4770 | 512 MB | ![](https://lh3.googleusercontent.com/8_7YVuLBzYfFYY69hbNxqBR5mf9BOn7a8EVCxLrHL-iomVTRyo5CUun9H13WDKZQqdPz7y5dI2Ntnu4y0BIlaUFji4G4FWuGFF2yyWz_htXVPktdGfz-Lb3V-IFzseMiq3cVD9t31A=w120-h64)
[Anbernic RG-350](https://github.com/retrogamehandheld/RG-350/wiki) |  JZ4770 | 512 MB | ![](https://lh5.googleusercontent.com/5rlLg3yKQGFcS-aIVa0LLbqKaVyT0-SEnvHfIAR7X9zw3kQEBxDC6jOA7Zno1bnzz7ABOiGcBSBVnhnz1WEp6Rn5mP_kM9mo3agA5GIWnIPHM3_6-VM3ByeY4M_V_IuDlEu4LIBPdQ=w120-h64)
[GameKiddy GKD350h](https://www.aliexpress.com/item/4000465231333.html) | X1830 | 128 MB | ![](https://lh3.googleusercontent.com/zda-XFjyH4xZxNChpKvDnB2AjvyozBydyAlFptokUUh6E3u3eeNW6TPJoph-L1F0nqlPZblF-GUN3BwdTfZ_LtRwYv1MjpGo08fmXidiY_3izLD5h9OMw2TfmKmEDFHZiFbHjL1xgQ=w120-h64)
[GCW Zero](http://www.gcw-zero.com/) | JZ4770 | 512 MB | ![](https://lh4.googleusercontent.com/JHnF2CpEXocIelV4VW81C3sdnNNHXr337ST2NJZGs0e4p0Gzp0E4IFA7XEzUtsF8Yoe5EnFZ0M5z9KrP3wLkpUJEf6jIcPL9kkqhFRBK2FXvNnSy9RgyqldbliOt1RN1OU_6WJaawA=w120-h64)
[RetroMini RS90](https://www.retromini.com/)| JZ4725B | 32 MB | ![](https://lh6.googleusercontent.com/6ZYnK1_becwl6yT2BRIxcajwZ7MBgo_l0XwtwxigHr0kkDMOoJUjx8SzCskh_mNH3Lfrn7gAfRaCGuf29IkPi44p3n40JwXysZarqdvgxtSk411Jz224jFPAE0ZSvYrQ6r4iuspk7Q=w120-h64)
RitMix RZX50 | JZ4755 | 64 MB | ![](https://lh6.googleusercontent.com/CUek7JxnvrDqzd8zhSCT3b17rnn4558s5BEqRfJmlvWETc0oQm76cZmY-UtBy3KiaEPf-n6tMF_YGfXhxNJX3QjlME92NKZqV3pGrtdPkvMdlCgG_sa7seWRl6NNcIZ64geLEbibew=w120-h64)

# How can I manage packages on my OpenDingux machine?

There are actually several ways to do this:<br>
1. Simply move files between /media/data/apps and your external SD card
2. Use the [GCW Zero manager](https://github.com/retrogamehandheld/OpenDingux/blob/master/Utilities/GCW%20Zero%20Manager.zip) software on your PC (someone really needs to change the name to OpenDingux Manager)
3. Follow the instructions on the [Connecting from your PC](https://github.com/retrogamehandheld/OpenDingux/wiki/Connecting-from-your-PC) page