These instruction are for Arch Linux:

1. Download the convpot package from AUR
```
git clone https://aur.archlinux.org/convpot.git
```
2. Build the package with makepkg and install dependencies
```
cd convpot
makepkg -s
```
3. Install the freshly built package
```
sudo pacman -U convpot-1.1.7-1-x86_64.pkg.tar.xz
```
4. Convpot needs an unixODBC source for MDBTools to work. To add a ODBC driver source for Microsoft Access databases, you add a [MDBToolsODBC] section to /etc/odbcinst.ini.
```
[MDBToolsODBC]
Description=MDBTools Driver
Driver=libmdbodbc.so
Setup=libmdbodbc.so
FileUsage=1
UsageCount=1
```

That's it. Now you can go ahead and test Convpot using the provided sample files.
