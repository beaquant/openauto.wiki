### Prerequisites
* aasdk [see aasdk build instructions](https://github.com/f1xpl/aasdk/wiki/Build-instructions)
* Qt libraries (multimedia, bluetooth, connectivity)
* C++ compiler with support of C++14 standard

### Raspberry PI 3 (stretch)
1. Install needed software
> $ sudo apt-get install -y libqt5multimedia5 libqt5multimedia5-plugins libqt5multimediawidgets5 qtmultimedia5-dev libqt5bluetooth5 libqt5bluetooth5-bin qtconnectivity5-dev pulseaudio

2. Build ilclient from Raspberry PI 3 firmware
> $ cd /opt/vc/src/hello_pi/libs/ilclient

> $ make

3. Clone openauto repository
> $ git clone -b master https://github.com/f1xpl/openauto.git

3. Create openauto_build directory at the same level as openauto dir
> $ mkdir openauto_build

> $ cd openauto_build

4. Generate cmake files

**Note: You must replace paths according to your aasdk location.**

> $ cmake -DCMAKE_BUILD_TYPE=Release -DRPI3_BUILD=TRUE -DAASDK_INCLUDE_DIRS="/path/to/aasdk/include" -DAASDK_LIBRARIES="/path/to/aasdk/lib/libaasdk.so" -DAASDK_PROTO_INCLUDE_DIRS="/path/to/aasdk_build" -DAASDK_PROTO_LIBRARIES="/path/to/aasdk/lib/libaasdk_proto.a" ../openauto

5. Build openauto
> $ make