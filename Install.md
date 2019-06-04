```

git clone https://github.com/timvideos/HDMI2USB-mode-switch.git
cd HDMI2USB-mode-switch

sudo make install-deps

make install-udev
sudo udevadm control --reload-rules
sudo udevadm trigger

make conda

make config
export PATH=$PWD/bin:$PWD/conda/bin:$PATH
```