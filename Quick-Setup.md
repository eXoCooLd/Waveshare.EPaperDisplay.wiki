# Quick Setup your Raspberry Pi to use the Waveshare E-Paper Display library

1. Download and install Raspberry Pi OS on your Raspberry
2. Open the config.txt on the Raspbery Pi boot partition and add:
```
dtparam=spi=on
```

3. wget ARM32 .NET SDK from https://dotnet.microsoft.com/download/dotnet/5.0
4. mkdir /opt/dotnet
5. tar zxf dotnet-sdk-*.tar.gz -C /opt/dotnet
6. vi /etc/profile.d/dotnet.sh with content:
```
export DOTNET_ROOT=/opt/dotnet
export PATH=$PATH:/opt/dotnet
```

7. apt-get install libgdiplus
8. reboot
9. run dotnet --version to check if it is working
10. Compile the example with your Display and copy the published files to the Raspberry Pi
11. Go into the example directory and run: dotnet Waveshare.Example.dll
12. Your display should start to flicer and show the image
13. Have fun :-)