# How to Install Ubuntu Desktop

Follow these steps to install Ubuntu Desktop on your machine.

## Requirements

- USB drive (at least 4 GB)
- Internet connection
- PC with minimum 4 GB RAM and 25 GB of free storage
- [Ubuntu Desktop ISO](https://ubuntu.com/download/desktop)
> If you are installing Ubuntu on a PC or laptop you have used previously, it is always recommended to back up your data prior to installation.


## Steps

### 1. Download the Ubuntu Desktop ISO

1. Go to the official [Ubuntu website](https://ubuntu.com/download/desktop) and download the latest Ubuntu Desktop ISO image.
2. Make sure to save it to a memorable location on your PC! For this tutorial, we will use the latest Ubuntu 24.04 LTS release.

![Download Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/b/b/bb8147f0d63925b1b415c34c6afe154e68520940.png)

### 2. Create a Bootable USB Drive

To install Ubuntu Desktop, you need to write your downloaded ISO to a USB stick to create the installation media. This is not the same as copying the ISO, and requires some bespoke software.

For this tutorial, we’ll use [balenaEtcher](https://etcher.balena.io/), as it runs on Linux, Windows and Mac OS. Choose the version that corresponds to your current operating system, download and install the tool.
![Download balenaEtcher](https://assets.ubuntu.com/v1/4d1a1dbd-create-a-bootable-usb-stick.png)

1. Insert your USB drive.
2. Open balenaEtcher.
3. Select the downloaded Ubuntu ISO.
4. Choose the USB drive as the target.

![Etcher](https://assets.ubuntu.com/v1/a40f15d2-select-iso.png)

5. Start the process to create a bootable drive.

### 3. Boot from the USB Drive

Insert the USB flash drive into the laptop or PC you want to use to install Ubuntu and boot or restart the device. It should recognise the installation media automatically. If not, try holding F12 during startup and selecting the USB device from the system-specific boot menu.
1. Restart your computer.
2. Access your system's boot menu by pressing a key like `Esc`, `F2`, `F10`, `F12`, or `Del` during startup (varies by manufacturer).
3. Select the USB drive from the boot options.

### 4. Start the Installation Process

1. Once Ubuntu starts, you’ll see the option to either try Ubuntu without installing or install Ubuntu directly. Choose **Install Ubuntu**.
2. Once the installer has initialised you will be invited to choose your language
![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/3/a/3a7fffa914037195d7242fc7edce07242756186f.jpeg)
And then presented with the option to select any accessibility settings your require.
![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/e/0/e0a488479c69165ce348d43b877ff131ab4b1d02.jpeg)
Your keyboard layout.
![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/2/0/205b12c3c5c62477fc1975c5f55c133443efbb43.jpeg)
A connect to your network. This will allow Ubuntu to download updates and third party drivers (such as NVIDIA graphics drivers) during installation.
![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/9/9/99680bc1faae75b38af82bc83b1586bf2276eae2.jpeg)
You are then offered the choice to try or install Ubuntu.
![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/e/0/e03b2b35eb840b7bc31dcb3b21a2395ad4671713.jpeg)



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
