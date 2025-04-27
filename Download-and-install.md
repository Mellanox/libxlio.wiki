# Install a binary package

## With DOCA-host
Libxlio is included in the DOCA-host binary distribution. To install please refer to our installation guide in [XLIO main page](https://docs.nvidia.com/networking/software/accelerator-software/index.html#xlio) and follow the provided instructions.

## With the package manager
To install libxlio using the default package managers for different Linux distributions, you can follow these steps:

For Debian-based distributions (e.g., Ubuntu):
```bash
sudo apt update
sudo apt install libxlio
```

For Red Hat-based distributions (e.g., CentOS, Fedora):
```bash
sudo yum install libxlio
```

For distributions that use DNF (e.g., Fedora):
```bash
sudo dnf install libxlio
```
> :memo: **Note:** The libxlio package availability depends on the package manager mirrors configured on your system.

## With binary package
For distributions that use dpkg (e.g., Debian):
```bash
sudo dpkg -i /path/to/libxlio.deb
```

Please note that you may need administrative privileges (use `sudo`) to install packages system-wide. Replace `/path/to/libxlio.deb` with the actual path to the libxlio package file if you are using dpkg to install.

For RPM-based distributions (e.g., CentOS, Fedora):
```bash
sudo rpm -ivh /path/to/libxlio.rpm
```

Replace `/path/to/libxlio.rpm` with the actual path to the libxlio RPM package file. The `-ivh` flags are used to install the package with verbose output (`v`), show progress (`h`), and install it or upgrade it if already installed (`i`).

# Build from source
> :memo: **Note:** For best performance it is recommended to use [DPCP](https://github.com/Mellanox/libdpcp#dpcp).

To build DPCP, use the following or consult the DPCP [README](https://github.com/Mellanox/libdpcp#readme).

```bash
git clone https://github.com/Mellanox/libdpcp.git
cd libdpcp
./autogen.sh
./configure
make -j
make install
```

To build XLIO, use the following commands or read the [XLIO build instructions](https://github.com/Mellanox/libxlio#building-xlio):
```bash
git clone https://github.com/Mellanox/libxlio.git
./autogen.sh
./configure --prefix=/where/to/install --with-dpcp=/where/dpcp/installed --enable-utls
make -j
make install
```