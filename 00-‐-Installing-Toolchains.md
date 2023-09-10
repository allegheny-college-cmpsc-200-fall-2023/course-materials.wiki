## Toolchains

### Isolating your installations

To isolate the impact of downloading tools which may replace others central to the function of your operating system, we need to install tools in a separate location. This ensures that you have a unique installation of the pieces of the "toolchain" dedicated to building and cross-compiling the binaries we need in a safe, "uncontaminated" way.

* in a memorable, accessible location, make a folder called `VSARM`

Use this folder for the remainder of our setup unless otherwise dictated.

### OS-specific instructions

* [Mac OSX](#mac-osx)
* [Windows](#windows)
* [*nixes](#nixes)

### Mac OSX

Some tools that we need may already be installed by `brew`. If they are, your installation will update rather than reinstall.

#### `picoprobe`

* `clone` the `picoprobe` repository using the following command:

```bash
git clone -b master --recurse-submodules
```

* edit your terminal profile file (likely `~/.zshrc`) to include the following line (replacing `PATH_TO_VSARM` with the path to where you made the `VSARM` folder):

```bash
export PICO_SDK_PATH="PATH_TO_VSARM/VSARM/pico-sdk"
```



#### `ARM` cross-compiler



#### `C` tools

##### `picoprobe`



### Windows

### *nixes