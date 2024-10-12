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
5. Click **flash** and which will Start the process to create a bootable drive.

![Etcher](https://assets.ubuntu.com/v1/a40f15d2-select-iso.png)



### 3. Boot from the USB Drive

Insert the USB flash drive into the laptop or PC you want to use to install Ubuntu and boot or restart the device. It should recognise the installation media automatically. If not, try holding F12 during startup and selecting the USB device from the system-specific boot menu.
1. Restart your computer.
2. Access your system's boot menu by pressing a key like `Esc`, `F2`, `F10`, `F12`, or `Del` during startup (varies by manufacturer).
3. Select the USB drive from the boot options.

### 4. Start the Installation Process

 Once the installer has initialised you will be invited to choose your language

![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/3/a/3a7fffa914037195d7242fc7edce07242756186f.jpeg)

And then presented with the option to select any accessibility settings your require.

![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/e/0/e0a488479c69165ce348d43b877ff131ab4b1d02.jpeg)

Your keyboard layout.

![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/2/0/205b12c3c5c62477fc1975c5f55c133443efbb43.jpeg)

A connect to your network. This will allow Ubuntu to download updates and third party drivers (such as NVIDIA graphics drivers) during installation.

![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/9/9/99680bc1faae75b38af82bc83b1586bf2276eae2.jpeg)

You are then offered the choice to try or install Ubuntu. To proceed, click **Install Ubuntu**.

![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/e/0/e03b2b35eb840b7bc31dcb3b21a2395ad4671713.jpeg)


### 5. Installation setup

You will be prompted to choose between Interactive installation and Automated Installation. The interactive option is the standard route. 
For the tutorial we will choose Interactive installation.
![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/f/7/f735c2969c6a39079e02bcf7245ad42a928dd7f7.jpeg)

choose the Default selection

![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/d/1/d1d320d5b877f4381179e75c5475124dca6ef812.jpeg)

It is recommended to check both of the following boxes.
![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/f/f/ff8b742c5b79efaaed137928080a48b7ad260ba7.jpeg)

### 6. Type of installation

This screen allows you to configure your installation. If you would like Ubuntu to be the only operating system on your hard drive, select Erase disk and install Ubuntu.

If your device currently has another operating system installed, you will receive additional options to install Ubuntu alongside that OS rather than replacing it.
![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/0/9/099483354b97a42b0e7e0f00ce88938aca58d215.jpeg)

[Installing Ubuntu alongside another operating system](https://ubuntu.com/tutorials/install-ubuntu-desktop#installing-ubuntu-alongside-another-operating-system)
If you select this option you will be given a simple interface that allows you to select the drive you want to install Ubuntu on and a slider to determine the amount of disk space you would like Ubuntu to use. The available space is limited by the existing contents of the disk and is designed to avoid overwriting existing files.

This view automatically selects the largest partition on the drive. For more fine-grained control you can switch to the Manual partitioning option that is detailed further down.
![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/f/7/f7edda3590591d72273283dc9682d490a686abef.png)

[Erase disk and install Ubuntu](https://ubuntu.com/tutorials/install-ubuntu-desktop#erase-disk-and-install-ubuntu)
If you select this option Ubuntu will take up the entire disk space on the selected drive.

![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/3/c/3cd054f6bf81483f0ef13a1717126f9c2428be7f.png)

If your PC has multiple hard drives then this option allows you to install Ubuntu alongside an existing OS as long as they each have their own drive. Take care to ensure that you are selecting the right drive in this instance!

This option also allows you to encrypt your entire drive using LVM, ZFS or using the Trusted Platform Module on the device. To do this open the Advanced features option before proceeding to the above screen and select ‘Encrypt the new Ubuntu installation for security’
![Ubuntu](https://ubuntucommunity.s3.us-east-2.amazonaws.com/original/3X/b/5/b594aa3fe512474c8210e3d125b5557406d77654.jpeg)
![Ubuntu]()
![Ubuntu]()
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
