# Intro
This repository is aimed to provide the packages which I strongly believe should be in Gentoo main repository but for some reason are not yet there. My main goal is to allow Gentoo users to use the stable and working latest versions (as much as it is possible) of software. Usually the software found in here is the software I myself use, thus you may be certain that at least for one person that software compiles and works. There are some exceptions regarding usage - e.g. at the time of writing I am not the owner of any AMD graphics card but I did want to provide the users of those the possibility to use ollama, for example, thus I created an ollama-amd package - it compiles, installs - however I have no way to test if it works perfectly, thus your feedback is appreciated. For the same reasons some USE keys cannot be tested by myself due to lack of relevant hardware - e.g. I can test on selected Intel CPUs (Desktop: i7-4790, i5-8500, i5-4590, i5-11400, i5-10600KF, Laptop: i5-11400H, Server: Xeon E5-2680) and on selected video cards (Desktop: NVIDIA GeForce RTX 3050, NVIDIA GeForce RTX 3090, potentially Intel UHD Laptop: NVIDIA GeForce RTX 3060 ) but that is pretty much it. So, again - if smth doesn't work - please don't hesitate to issue a ticket.
P.S. I have created some scripts working locally which check for updates of packages on a weekly basis and if there are such I get an email about those on Saturday - thus there is a big chance a new version will appear the same weekend - e.g. typical updates happen during every weekend - information for reference, updates are typically taken care of with a maximum delay of 1 week (not a commitment but I try to do that though).

# Description of packages

## acct-group and acct-user
### genai
This package creates a user called "genai" which will be the proud owner and executing one of AI-related packages.
### media
This package creates a user called "media" for the media servers and media-related packages. Why? Sanboxing of the packages and providing the ability to manage the data inside media servers without creating an insecure 777 rights hack whenever possible.

## dev-python
### asyncgiu
AsyncGui - Minimalistic Async Library
### Kivy
Kivy Open source UI framework written in Python
### Kivy-Garden
Kivy garden installation script - basically a set of addons and extensions for Kivy
### Kivy-MD
KivyMD is a collection of Material Design compliant widgets for use with Kivy, a framework for cross-platform, touch-enabled graphical applications.
### asynckivy
Kivy: Asynckivy is an async library that saves you from ugly callback-style code, like most of async libraries do.
### buildozer
Kivy-friendly tool for packaging Python to mobile and desktop.
### distro
Reliable machine-readable Linux distribution information for Python
### fastapi
FastAPI is a modern, fast (high-performance), web framework for building APIs with Python based on standard Python type hints.
### flet
Flet is a Python framework that enables you to easily build real-time apps.
### materialyoucolor
Material You color algorithms for python.
### node-semver
Python version of node-semver, the semantic versioner for npm. Yes, not serVer, seMver.
### python-gettext
This implementation of Gettext for Python includes a Msgfmt class which can be used to generate compiled mo files from Gettext po files and includes support for the newer msgctxt keyword.
### repath
A port of the node module path-to-regexp to Python.
### six
Python 2 and 3 compatibility library. Yes, it is still sometimes needed. Yes, I've seen the calendar.
### toml
Python library for handling TOML files.

## dev-util
### conan
This package exists in main repo, however there are cases when the version 1.x is required, and it was dropped from the main repo - only 2.x exist there at the time of writing. Some packages still require this outdated version of conan - thus here we go.

## media-gfx
### orcaslicer
Just a 3D slicer Orca Slicer.
### orcaslicer-bin
3D Orca Slicer binary package if you'd prefer not to wait for it to compile.
### ultimaker-cura
Just a 3D slicer Ultimaker Cura.

## media-video
### davinci-resolve
This is a video editing application DaVinci Resolve. I found an [ebuild](https://bugs.gentoo.org/718070) and merged it with the library fixes performed by Arch Linux users, added some of my fixes as well and it worked. P.S. I posted my changes there and hope they will be applied and this version finally appears in the main repo. In order to install it you have to perform one manual action though - go to [official website](https://www.blackmagicdesign.com/event/davinciresolvedownload) and download the latest version. They require to fill the form before downloading an app. P.S. if the version will be increased and you'd like to use the previous version - you can use their [support page](https://www.blackmagicdesign.com/support/family/davinci-resolve-and-fusion) where there are links to download previous versions. After downloading the file please put it - don't unpack anything, just copy/move it to the Gentoo Distfiles directory - typically it is `/var/cache/distfiles`. Then install the package as usual.
### video2x and video2x-x11
This is an upscaling video application which can perform two things - increase the resolution of the video (e.g. upscaling itself) and increase video fps. the x11 version is a GUI over the CLI video2x. I know, you can also just download an app image from the developer page and use it as it is, however this one is just more convenient as for me (plus compiling with some code optimizations is fun, isn't it? ;) - squeezing some more from your hardware is always a good thing). X11 package uses QT6.

## sci-ml
### comfyui
ComfyUI - The most powerful and modular diffusion model GUI, api and backend with a graph/nodes interface. User-friendliness is arguable though. Provides its own web server for interactions.
### kohyas-gui
Kohya's GUI Web application. it provides a Gradio GUI for [Kohya's Stable Diffusion trainers](https://github.com/kohya-ss/sd-scripts). It uses my fork with some patches in order to make it work and _can_ be outdated more often than I'd prefer. Provides its own web server for interactions.
### llama-cpp
Llama.cpp - LLM inference in C/C++. Basically an AI LLAMA Chatbot with _a lot_ of ways to customize it.
### ollama and ollama-amd
Ollama - AI LLM chatbot - based on llama.cpp and adapted for easy usage with open-webui. In comparison to llama.cpp - way less ways of customization though. ollama-amd - additional libraries to be installed for the AMD card users.
### sd-swarmui-web
So called Stable Swarm - Stable Diffusion SwarmUI web application for generating images and videos. Provides its own web server for interactions.

## sys-kernel
gasket-driver
This package provides a driver for the Coral Edge TPU.

## www-misc
### Funkwhale
A local sound server - installation is quite straightforward. It supports substreamer by the way.
### peertube
Basically a local version of Youtube.
### kiwix-tools
I'd call it a way to have websites like Wikipedia or similar available locally on your server. Let's imagine you are concerned of Wikipedia going down. Just install kiwix and feed it with a snapshot of Wiki. Boom - you have your very own copy of Wikipedia. By the way, there exists also a snapshot of Gentoo wiki - that's convenient.
### open-webui
This is basically a web server working with llama/ollama AI llm engine - e.g. you can install a console version of an AI LLM chatbot llama/ollama but that is sometimes not very convenient - one may want to use it in via browser. This package is providing exactly this - some sort of a web based interface which proxies your interaction with it to a console chatbot. Other perks are also there but you get the main idea.

## x11-misc
### xfe
A simple and quick file manager with built-in text editor and other perks.

# Why this repo exists (history)
As it typically happens I had no plans to create anything like this. One day though I ran into an issue with XFE file manager, tried to find the solution but realized the fix is already there and just not in the main repo. After looking for solutions I realized that the best one would be to create a local repo and add it there, trying to just bump the version and call it a day if everything goes well. Well, that worked great and opened a rabbit hole of possibilities of what can be done. I started experimenting and .... well, results are in this repo. Sharing is caring, they say, so I shared my repo and thus - enjoy!