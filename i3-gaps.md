
To replicate my i3-gaps settings:

1. [Install i3-gaps](https://github.com/Airblader/i3/wiki/installation)

	On Arch Linux:

	`pacman -S i3-gaps`

2. [Install pywal](https://github.com/dylanaraps/pywal/wiki/Installation)

	On Arch Linux:

	`pacman -S python-pywal`

3. Have the pywal generated colors in the .Xresources file (i3-gaps read colors from here)

	Check [here](https://github.com/dylanaraps/pywal/wiki/User-Template-Files) to find out how to do this or look at [my pywal configuration]() which includes [my .Xresources file]().

4. Install needed fonts
	- SF Pro

	Check the wiki page for [fonts]().

5. Install the i3-gaps config files

	Place [my i3 config file](https://github.com/dev-math/dotfiles/blob/master/config/i3/config) on ~/.config/i3/config

	```shell
	mkdir -p ~/.config/i3 # Create the folder if it does not exist
	cp -r (i3 config file) ~/.config/i3/config
	```
	Replace (i3 config file) with the path to my config file you saved. Example:
	```shell
	cp -r ~/Downloads/i3config ~/.config/i3/config
	```
	Remember: you can download this entire repository with:

	`git clone https://github.com/dev-math/dotfiles`