# Hardware Requirements

The following hardware is needed:
1. Jetson Nano 4gb
2. Micro SD Card (32gb minimum)
3. USB WebCam

# Flash the Image

Flash the Micro SD card on your dev kit with belenaEtcher and the image from https://github.com/Qengineering/Jetson-Nano-Ubuntu-20-image.

# Install JayRadar

First clone the repository, and navigate into that folder.

```bash
git clone https://github.com/BlueJayADAL/SCARP2023-JayRadar
cd ./SCARP2023-JayRadar
```

Then install dependencies. Feel free to create a virtual environment first.

```bash
pip3 install -r requirements.txt
```

Finally, update constants.py with your ip address, and networktable ip address.

Then you can run main.py in backend. Make sure to navigate to the backend directory first though.

```bash
cd /absolute_path_here/SCARP2023-JayRadar/backend
python3 ./main.py
```

# Development notes

You can run main.py with the --localhost or -l flag to host on your local machine regardless of the constants.py ip address.