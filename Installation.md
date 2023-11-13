## ARG Installation and Upgrade Script

This repository contains a batch script, `install.bat`, designed for the seamless installation and upgrade of the ARG software in a Windows environment.

### **For Installation**

1. Download or clone this repository onto your machine.
2. Open a Command Prompt with elevated privileges (Run as Administrator).
3. Navigate to the directory where `install.bat` is located.
4. Run the script with: `install.bat`

The script will:
- Check for administrative permissions.
- Install Python, if not already present on the machine.

During the installation, you will be prompted to insert the path where you want the installation, e.g., C:\ARG. 
If the path doesn't exist, the script will automatically create it.

### **For Upgrades**
To update an existing installation:

1. Open a Command Prompt with administrative rights.
2. Navigate to the directory where `install.bat` is present.
3. Run the script with the upgrade argument, followed by the version you wish to upgrade to. For example: `install.bat upgrade <version>`.
