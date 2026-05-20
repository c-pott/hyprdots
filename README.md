## c-potts dots
Uploading mainly as boiler plate dotfiles for myself for when I decide to wipe my arch install again and start over.

#### Install packages
```
sudo pacman -S --needed git base-devel && git clone https://aur.archlinux.org/yay.git && cd yay && makepkg -si
yay -S awww
sudo pacman -S rofi waybar fastfetch kitty python-pywal bluetui pulseaudio pulseaudio-bluetooth pavucontrol neovim
```

some additional setup will have to be done to get awww and pywal to be nice to each other, also no fonts are included in this but FA5 will need to be installed for waybar to not look like trash

arch btw
