# Intro
This repository is aimed to provide the packages which I strongly believe should be in Gentoo main repository but for some reason are not yet there. My main goal is to allow Gentoo users to use the stable and working latest versions (as much as it is possible) of software. Usually the software found in here is the software I myself use, thus you may be certain that at least for one person that software compiles and works. There are some exceptions regarding usage - e.g. at the time of writing I am not the owner of any AMD graphics card but I did want to provide the users of those the possibility to use ollama, for example, thus I created an ollama-amd package - it compiles, installs - however I have no way to test if it works perfectly, thus your feedback is appreciated. For the same reasons some USE keys cannot be tested by myself due to lack of relevant hardware - e.g. I can test on selected Intel CPUs (Desktop: i7-4790, i5-8500, i5-4590, i5-11400, i5-10600KF, Laptop: i5-11400H, Server: Xeon E5-2680) and on selected video cards (Desktop: NVIDIA GeForce RTX 3050, NVIDIA GeForce RTX 3090, potentially Intel UHD Laptop: NVIDIA GeForce RTX 3060 ) but that is pretty much it. So, again - if smth doesn't work - please don't hesitate to issue a ticket.
P.S. I have created some scripts working locally which check for updates of packages on a weekly basis and if there are such I get an email about those on Saturday - thus there is a big chance a new version will appear the same weekend - e.g. typical updates happen during every weekend - information for reference, updates are typically taken care of with a maximum delay of 1 week (not a commitment but I try to do that though).

# Description of packages

## acct-group and acct-user
(TBW)

## dev-python
(TBW)

## dev-util
(TBW)

## media-gfx
(TBW)

## media-video
(TBW)

## sci-ml
(TBW)

## sys-kernel
(TBW)

## www-misc
(TBW)

## x11-misc
(TBW)

# Why this repo exists (history)
As it typically happens I had no plans to create anything like this. One day though I ran into an issue with XFE file manager, tried to find the solution but realized the fix is already there and just not in the main repo. After looking for solutions I realized that the best one would be to create a local repo and add it there, trying to just bump the version and call it a day if everything goes well. Well, that worked great and opened a rabbit hole of possibilities of what can be done. I started experimenting and .... well, results are in this repo. Sharing is caring, they say, so I shared my repo and thus - enjoy!