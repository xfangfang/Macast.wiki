# Windows
support Windows 7 and higher.  
At present, there is no installation package. Click **Macast-*.exe** directly to run automatically in the taskbar

# macOS
support macOS 10.15 and higher.  
Open the DMG file, drag the **Macast.app** on the left to the Application folder on the right, and then the installation is completed. Then you can run **Macast** in the launchpad to Application folder.  
This program can also run on M1 mac, but there is no native support at present


# Linux
Please refer to: [#selecting-a-backend](https://pystray.readthedocs.io/en/latest/usage.html#selecting-a-backend) for Linux support information.  
We provide Debian users with a DEB package(amd64) and a binary(amd64) file for other linux amd64 users. Or you can refer to the [development documentation](https://github.com/xfangfang/Macast/blob/main/docs/Development.md) to build your own application from the source code.  
The binary and DEB package provided in release require glibc version to be higher than or equal to 2.28. Use `ldd --versiono` to check glibc version of your operating system.

### Tested with these system
**Please modify the following to add your operating system**

- Ubuntu 20.04(need libappindicator3-dev installed)
- Ubuntu 21.04(need libappindicator3-dev installed)
- Kbuntu 21.04
- Deepin 20.2.3
- UOS Home 21.0 Beta
- Raspberry Pi OS Sep 24 2019 (without notification)


