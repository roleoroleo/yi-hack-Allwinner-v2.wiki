To build the firmware you need a linux system with a specific toolchain.
A linux Debian distro is recommended.

Below an example using Debian 11.

## Get dependencies
```
sudo apt-get update
sudo apt-get install git unzip build-essential libtool bison bisonc++ libbison-dev autoconf autotools-dev automake libssl-dev zlib1g-dev libzzip-dev flex libfl-dev yui-compressor closure-compiler optipng jpegoptim libtidy5deb1 node-less sassc sass-spec libhtml-tidy-perl libxml2-utils rsync cmake
```

## Get toolchain
```
git clone https://github.com/lindenis-org/lindenis-v536-prebuilt
sudo mkdir -p /opt/yi/toolchain-sunxi-musl
sudo cp -r lindenis-v536-prebuilt/gcc/linux-x86/arm/toolchain-sunxi-musl/toolchain /opt/yi/toolchain-sunxi-musl/
```

## Get yi-hack
```
git clone https://github.com/roleoroleo/yi-hack-Allwinner-v2
cd yi-hack-Allwinner-v2/
git submodule update --init
```

## Compile
```
sudo ./scripts/compile.sh
```

## Package
```
sudo ./scripts/pack_fw.all.sh
```

## Alternative: Using DevContainer (Recommended)

The easiest way to build the firmware is using the provided DevContainer configuration:

1. Install [Docker](https://docs.docker.com/get-docker/) and [VS Code](https://code.visualstudio.com/)
2. Install the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
3. Clone the repository and open in VS Code
4. When prompted, click "Reopen in Container"
5. All dependencies will be installed automatically


## Verification

After successful compilation, you should have:
- 349 files in `build/yi-hack/`
- 20 firmware packages in `out/[model]/[model]_[version].tgz`
- Each package around 6.9MB in size


## Troubleshooting

**Missing cmake error during onvif_simple_server compilation:**

./compile.onvif_simple_server: line 60: cmake: command not found

Solution: Install cmake with `sudo apt-get install cmake`

**zlibc package not found on Debian 11+:**
This is expected. The package is no longer needed as `zlib1g-dev` provides all required functionality.
