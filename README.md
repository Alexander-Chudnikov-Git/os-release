# My `os-release` collection

A centralized collection of `os-release` files from various operating systems and distributions.

## About The Project

This project was born out of the need to have a single, comprehensive repository of `os-release` files. While working on a side project, I found that collecting these files was a scattered effort. I had to pull from several existing collections ([I credited them in a separate file](CREDITS.md)), dig through old forums for historical versions, and browse through distribution-specific GitHub repositories.

## Why This Project Exists

While several other collections of `os-release` files exist, none of them quite fit the organizational structure I needed for my purposes. Rather than trying to adapt to existing formats, I decided to create my own repository.

### What is the `os-release` file?

The `/etc/os-release` and `/usr/lib/os-release` files are a standard on many Linux distributions and other operating systems. They contain key-value pairs that identify the operating system, including its name, version, and other distribution-specific information. This information is invaluable for scripting, system identification, and debugging.

Here's an [freedesktop specification](https://www.freedesktop.org/software/systemd/man/latest/os-release.html) that defines the format of the `os-release` file.

## How to Use

Simply browse the directories to find the `os-release` file for the distribution and version you are interested in. The directory structure is organized as `/<distribution_name>/<version>`.

In future, I plan to add a few scripts to automatically find required `os-release` files. And another one to automatically add them.

## Contributing

Contributions are welcome! But as it's more of a personal project, I'm not actively seeking for them. If you have an `os-release` file that is not yet in this collection, or if you find an error in an existing file, please feel free to open a pull request.

## Credits and Attributions

Thanks to all the people who gathered their own collections, without their work, this project could not exist.

### Short list of collections I used
- [distro-watch](https://github.com/which-distro/os-release)
- [chef progress](https://github.com/chef/os_release)
- [zygoon](https://gitlab.com/zygoon/os-release-zoo)

[Credits](CREDITS.md)
