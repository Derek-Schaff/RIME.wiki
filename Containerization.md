# Docker
Containerization strategy used to modularly deploy _Rime_ to CentOS.
### Basic Docker Setup
Docker is native to Linux, but can be run through Windows via the WSL feature.
1. 

### Docker information
[JFDI Guide](https://cloudconfusion.co.uk/JFDI-guide-to-docker) (Goes over the basics of Docker)

## QT Framework Docker Image
[qt-build](https://github.com/darkmattercoder/qt-build)

### Usage (from link)
Download qt-build from dockerhub:
`docker pull darkmattercoder/qt-build:latest` 

Provide your qmake project that you want to build in a separate directory and build it with qt-build:
`docker run --rm -u $UID -v /path/to/your/project/directory:/var/build darkmattercoder/qt-build:latest build`

You will find your built project in a new sub directory named build in your project directory. You can safely omit the -u $UID part in most environments, where your user has the standard UID=1000.