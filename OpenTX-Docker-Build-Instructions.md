# OpenTX Docker Build Instructions

With Docker and the prepared build machine config,
a reliable and cross-platform way of compiling the firmware exists.

This little tutorial will enable you to produce your own firmware binary files,
which can be written to the radion via the OpenTX Companion app.

Pre-requisite: having a local Docker host running.

### build the docker image

The provided image ensures consistent libraries and tooling is used,
in order to create reliable binaries. 
Assuming you already cloned the sources, first, you need to build the docker image. 

```shell script
cd radio/util
docker build -t opentx
```

### prepare the build config

The following example assumes you've checked out the "2.3" development branch
and want to compile the firmware for an X-Lite S radio.

```shell script
# assuming you're in the project root folder of opentx,
# which is /your/project/root/folder/opentx --> this needs to be mounted as volume under /opentx
mkdir build-xlites
cd build-xlites
docker run -v /your/project/root/folder/opentx:/opentx -e "OPENTX_VERSION_SUFFIX=2.3" -w /opentx/build-xlites opentx cmake -DPCB=XLITES -DGVARS=YES -DLUA=YES -DLUA_COMPILER=YES -DHELI=NO -DDEBUG=NO -DCMAKE_BUILD_TYPE=Release ../
docker run -v /Users/maki/projects/opentx:/opentx -e "OPENTX_VERSION_SUFFIX=2.3" -w /opentx/build-xlites opentx make firmware
```

The firmware file is now ready to be written to the radio: ```firmware.bin```.

You can look up the ```-D...``` compiler options in the wiki: [[OpenTX Compilation Options]].
As an alternative, you can run the docker command with ```cmake -LH``` to get all options.