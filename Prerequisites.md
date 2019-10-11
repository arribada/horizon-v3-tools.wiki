### Hardware:

* 1 x Plastic Tracker board rev 1.0
* 1 x SARA-U270 cellular module rev 1.0
* 1 x micro A USB cable
* 1 x PC running Ubuntu Linux (recommend Ubuntu 16.04 LTS)
* 1 x J-Link JTAG programmer or equivalent (required for programming nRF52840 device)

### Software

The following release packages should be downloaded and installed:

* Python tools software package arribada_tools-1.0.0.zip
* nRF52840 bootloader file v5 Plastic_Tracker_Bootloader_v1.bin with md5sum: xxxxx
* nRF52840 firmware image DFU file v1 Plastic_Tracker_DFU_v1.zip with md5sum: xxxxx

Run the following commands to install necessary software and check the version numbers are correct. 
 
For the first command the time on the computer must match local time otherwise updates for the repository will not be applied.  

For second command scroll right to copy whole path.  

For third and fourth command, requirement may already be satisfied if the install of Ubuntu already has that package.

```
sudo apt-get update
sudo apt-get install -y git python python-pip libglib2.0-dev libyaml-dev libpython2.7-dev usbutils
sudo -H pip install setuptools
sudo -H pip install 'six==1.11.0' --force-reinstall
pip install chevron==0.12
mkdir tools
cd tools
unzip arribada_python_tools_x.y.z.zip
cd arribada_python_tools_x.y.z
sudo python setup.py install
```