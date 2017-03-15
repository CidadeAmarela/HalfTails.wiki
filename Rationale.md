
All project's choices have some rationale.

## Preliminar choices and foundations

* short-term perspectives = use Tails as simple inspiration.
* long-term perspectives = build a Tails Without Tor.

<!--
Principles 

1. [generalized Darwinism](https://en.wikipedia.org/wiki/Universal_Darwinism) and maximal user-confirmation: good and secure software need good and trusted community.

2. [Convention over configuration](https://en.wikipedia.org/wiki/Convention_over_configuration):  to reduce options and cost of the project.

3. [Linus's Law](https://en.wikipedia.org/wiki/Linus's_Law) and *transparency*: applyes to reliable software and reliable distributions... And "open standars" are most reliable tham non-standard systems or protocols. 

4. [Shortest path](https://en.wikipedia.org/wiki/Shortest_path_problem) and [fewest assumptions](https://en.wikipedia.org/wiki/Occam%27s_razor): over connection or over installation processes, less is "less risk". Simpler is better.

Conclusions for a [Security-focused operating system](https://en.wikipedia.org/wiki/Security-focused_operating_system) (S-FOS): we can discard most of the "supposed S-FOS" systems applying P3 and some P1, and we can reduce candidates applying P1 and P4 principles. 

PS: the principle P2 will be used only for minor project decisions.

- - - - - 
* Supposed "S-FOS (as Kali) is better when developpers are safety experts" is *false* when we can't apply precedence of P3 (they are "experts into a black box").
* Supposed "good S-FOS (as or Tin Hat Linux) developed by specialized *.com*" are not transparent, so lost  P3. 
* Systems like TrustedBSD not survived ...  P1
-->

### Informal and contextualization

Live USB pendrives are used for the purposes of **secure transactions** e.g. banking, payments, secure e-mail, SSH conection, etc.

*Less secure than a CD-ROM*

> The value of a Live USB or Live CD for secure transactions comes from the fact that they create a non-persisting in memory system based on a read only ISO image. That prevents all malware attacks to the local file system from being effective beyond the single session of the attack.
>
>Upon reboot nothing from any previous session exists as it is all recreated again from that same read only ISO image that started previous session in memory. 
> <br/> [Zedman at security.stackexchange.com](https://security.stackexchange.com/a/73547/140435)

That fact also prevents patching of a Live USB stick. While the system might act as if it were taking a patch during the session there would be no persistent change in the media thus no updated behavior on the next boot.

You are right to want the latest browser etc. for your session so you are faced with two choices. You could update your browser every time you boot knowing it would not persist or you could periodically update your ISO image by creating a custom Ubuntu Live USB using their tools and instructions.


*The HalfTails users and aims*

As showed by [reference use cases](https://github.com/CidadeAmarela/HalfTails/wiki/Best-Practices#reference-use-cases), the needs are simple and objective:
* use pendrive as an "alternate system" to secure access to Internet or similar (protocols) net.
* access internet by home, office or a reliable place, from reliable broadband provider.
* access online services by HTTP, HTTPS, FTP, SFTP and SSH, only "standard basic" connections... Perhaps sobe peer-to-peer (in study to list the most used).
* access online "classic" services as Webmail, Online-banking, and SSH terminals. 

All with maximum safety and minimum cost.

### Curatory process
...

### Tails choice

Tails was used [by Snowden and many others](<https://en.wikipedia.org/wiki/Tails_(operating_system)>)... [Tails aims](https://tails.boum.org/index.en.html) at preserving user's privacy and anonymity, and helps users to:

* use the Internet anonymously and circumvent censorship; (HalfTails **not need**)
* all connections to the Internet are forced to go through the Tor network; (HalfTails **not need**)
* leave no trace on the computer you are using unless you ask it explicitly;  (**half need**)
* use state-of-the-art cryptographic tools to encrypt your files, emails and instant messaging. (**half need**)

## Technical choices

### USB maker choice and instructions

* from all [Live USB](https://en.wikipedia.org/wiki/Live_USB), Linux is the most popular and secure... From [all Linux Live USB makers](https://en.wikipedia.org/wiki/List_of_tools_to_create_Live_USB_systems), `mkusb` is today the most recomended, even tham UNetbootin.  
* `mkusb` installation  as https://help.ubuntu.com/community/mkusb/install-to-ubuntu-14.04.1

### ISO choice

As [Tails 2.X](https://tails.boum.org/news/version_2.0/index.en.html):
* Debian 8 (Jessie)
* GNOME Shell.

So, today, the most near Live is `debian-live-8.7.1-amd64-gnome-desktop.iso`

----

NOTES

* for future check "lean ISO", perhaps [*blend*s](http://cdimage.debian.org/cdimage/blends-live/8.5.0/amd64/iso-hybrid/).

* [old Tails discussions](https://tails.boum.org/blueprint/usb_install_and_upgrade/archive/) can be util for us.

* Comparing: [lifehacker.com/linux-security-distros-compared]http://lifehacker.com/linux-security-distros-compared-tails-vs-kali-vs-qub-1658139404) and [bestvpn.com/blog/linux-distributions-built-for-security](https://www.bestvpn.com/blog/10314/linux-distributions-built-for-security-and-anonymity/),

   * https://www.privacy-cd.org  (Ubuntu Privacy Remix ..  No network connection?)
   * https://www.kali.org/downloads
   * ...

