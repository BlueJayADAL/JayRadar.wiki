# Flash the Operating System

Follow the instructions [here](https://developer.nvidia.com/embedded/learn/get-started-jetson-xavier-nx-devkit#write) to install the latest jetpack release (5.1.1)


# Update, Upgrade, Auto-Remove Cycle

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get auto-remove
```

# Install Pip

```bash
sudo apt install -y python3-pip
pip3 install --upgrade pip
```

# Install nano (Optional)

I recommend installing nano for some simple text editing

```bash
sudo apt install nano
```

# Install Pytorch

Then visit [the nvidia website](https://developer.download.nvidia.com/compute/redist/jp/) and select the newest version number.
As of writing this, that's [this one](https://developer.download.nvidia.com/compute/redist/jp/v511/pytorch/). Please ensure that this matches your torchvision version!

```bash
wget https://developer.download.nvidia.com/compute/redist/jp/v511/pytorch/torch-2.0.0+nv23.05-cp38-cp38-linux_aarch64.whl
pip3 install ./torch-2.0.0+nv23.05-cp38-cp38-linux_aarch64.whl
```

# Install Torchvision

Visit the [torchvision github](https://github.com/pytorch/vision) and check the tags. Select the latest one, or the one compatible with your pytorch version (v0.15.1 as of writing this) Make sure to specify that branch, then build from source.

```bash
sudo apt install libjpeg libpng
git clone --branch v0.15.1 https://github.com/pytorch/vision torchvision
cd torchvision
python3 setup.py install --user
```

# Install Remaining dependencies

```bash
cd ../api
pip3 install -r requirements.txt
```

# Client Installation

To install the client you need to install npm and node js then install and run the build.

```bash
cd ../client
sudo apt-get install npm
sudo npm install
sudo npm run build
```

# Troubleshooting

You may need to update numpy with:

```bash
pip3 install numpy --upgrade
```

# Notes for Development

If you use vscode for development, it won't launch. As a workaround, launch it from the terminal after installing it with:

```bash
code . --no-sandbox
```