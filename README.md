#!/bin/bash

wget http://www.scilab.org/download/6.1.0/scilab-6.1.0.bin.linux-x86_64.tar.gz
tar xzvf scilab-6.1.0.bin.linux-x86_64.tar.gz

echo -n "[Desktop Entry]\nType=Application\nName=SciLab-6.1.0\nExec=$(pwd)/scilab-6.1.0/bin/scilab" >> ~/.local/share/applications/scilab-6.1.0.desktop
