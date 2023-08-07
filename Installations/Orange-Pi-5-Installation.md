# Flash the Operating System

First step is to visit the [ORange Pi Website](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-5.html) and download the image. Then install the image using [BelenaEtcher](https://etcher.balena.io/)

# Update, Upgrade, Auto-Remove Cycle

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get auto-remove
```

# Install dependencies

Clone the repository, and run 

```bash
pip3 install -r requirements.txt
```

# Troubleshooting

You may have to install pip with:

```bash
sudo apt install -y python3-pip
pip3 install --upgrade pip
```