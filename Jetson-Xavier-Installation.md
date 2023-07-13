# Installation Instructions for the Jetson Xavier NX

## Flash the Operating System

Follow the instructions here to install the latest jetpack release (5.1.1)
https://developer.nvidia.com/embedded/learn/get-started-jetson-xavier-nx-devkit#write

## Update, Upgrade, Auto-Remove Cycle

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get auto-remove
```

## Install Pip

```bash
sudo apt install -y python3-pip
pip3 install --upgrade pip
```

## Install nano (Optional)

I recommend installing nano for some simple text editing

```bash
sudo apt install nano
```

## Install Pytorch

Then visit https://developer.download.nvidia.com/compute/redist/jp/ and select the newest version number.
As of writing this, that's https://developer.download.nvidia.com/compute/redist/jp/v512/pytorch/.

```bash
wget https://developer.download.nvidia.com/compute/redist/jp/v512/pytorch/torch-2.1.0a0+41361538.nv23.06-cp38-cp38-linux_aarch64.whl
pip3 install ./torch-2.1.0a0+41361538.nv23.06-cp38-cp38-linux_aarch64.whl
```

## Install Torchvision

Visit https://github.com/pytorch/vision and check the tags. Select the latest one (v0.15.2 as of writing this) Make sure to specify that branch, then build from source.

```bash
sudo apt install libjpeg libpng
git clone --branch v0.15.2 https://github.com/pytorch/vision torchvision
cd torchvision
python3 setup.py install --user
```

## Install Remaining dependencies

```bash
pip3 install ultralytics fastapi uvicorn[standard] pynetworktables python-multipart
```

## Troubleshooting

You may need to update numpy with:

```bash
pip3 install numpy --upgrade
```

## Notes for Devleopment

If you use vscode for development, it won't launch. As a workaround, launch it from the terminal after installing it with:

```bash
code . --no-sandbox
```