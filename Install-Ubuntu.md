# How to Install Ubuntu Desktop

Follow these steps to install Ubuntu Desktop on your machine.

## Requirements

- USB drive (at least 4 GB)
- Internet connection
- PC with minimum 4 GB RAM and 25 GB of free storage
- [Ubuntu Desktop ISO](https://ubuntu.com/download/desktop)

## Steps

### 1. Download the Ubuntu Desktop ISO

Go to the official [Ubuntu website](https://ubuntu.com/download/desktop) and download the latest Ubuntu Desktop ISO image.

### 2. Create a Bootable USB Drive

Use software like [Rufus](https://rufus.ie/) (Windows) or [Etcher](https://www.balena.io/etcher/) (Linux/Mac) to create a bootable USB drive.

1. Insert your USB drive.
2. Open Rufus/Etcher.
3. Select the downloaded Ubuntu ISO.
4. Choose the USB drive as the target.
5. Start the process to create a bootable drive.

### 3. Boot from the USB Drive

1. Restart your computer.
2. Access your system's boot menu by pressing a key like `Esc`, `F2`, `F10`, `F12`, or `Del` during startup (varies by manufacturer).
3. Select the USB drive from the boot options.

### 4. Start the Installation Process

Once Ubuntu starts, you’ll see the option to either try Ubuntu without installing or install Ubuntu directly. Choose **Install Ubuntu**.

### 5. Select Keyboard Layout

Choose your preferred keyboard layout and click **Continue**.

### 6. Prepare Installation

You’ll have options to:

- **Download updates while installing**: Check this to get the latest updates.
- **Install third-party software**: Check this to install additional drivers and codecs.

Click **Continue**.

### 7. Installation Type

Choose one of the following options:

- **Erase disk and install Ubuntu**: This will delete everything on your hard drive and install Ubuntu.
- **Something else**: Allows manual partitioning for more control.

Click **Install Now** after making your selection.

### 8. Set Up User Information

Fill out your name, computer name, and choose a username and password. Click **Continue**.

### 9. Complete the Installation

The installation will take several minutes. Once done, you’ll be prompted to restart your system.

### 10. Remove USB and Reboot

When the system asks you to remove installation media, remove the USB drive and press Enter. Your computer will reboot into Ubuntu Desktop.

## Additional Setup

After installation, you may want to:

- Update your system by running:
  ```bash
  sudo apt update && sudo apt upgrade
