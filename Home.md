Welcome to the gentooplusplus wiki!

# What is this
This is a GentooPlusPlus repository. If you would like to enable it, please follow the official Gentoo [manual](https://wiki.gentoo.org/wiki/Ebuild_repository#Installing_packages_from_other_repositories) - the repository name is "gentooplusplus".

# Is this a verified Gentoo repository?
Yes, it is. [Proof](https://repos.gentoo.org/#gentooplusplus)

# How to enable it, I don't want to read the manual.

Okay, here are the steps:
1. `sudo emerge -av app-eselect/eselect-repository`
2. `sudo eselect repository enable gentooplusplus`
3. `sudo emerge --sync`

# Broken dependencies or there is another issue with this repository
Please post a new [issue](https://github.com/Eugeniusz-Gienek/gentooplusplus/issues/new).
