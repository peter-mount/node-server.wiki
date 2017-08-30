# Docker

The webserver is intended to be run within a docker container, so it's advisable to use the available builds.

There are three sets of builds, one each for the supported architectures:
1. amd64 - The default build for intel/amd based installations
1. arm64v8 - 64 bit arm used by some cloud providers
1. rpi - 32bit arm (arm32v6) suitable for the Raspberry PI

Each of these images are based on our node v8 images for those architectures and are shown below. latest will be against the latest node image whilst the numbered version would be against that specific node version.

## Build status
| | | Build Status ||
| Image | Architecture | latest | 8.2.1 |
| -------- | :---------------: | ---------------- | ------------- |
| [area51/node-server](https://hub.docker.com/r/area51/node-server/) | amd64 | xxx | xxx |
| [area51/amd64v8-node-server](https://hub.docker.com/r/area51/amd64v8-node-server/) | amd64 | xxx | xxx |
| [area51/rpi-node-server](https://hub.docker.com/r/area51/rpi-node-server/) | amd64 | xxx | xxx |

# Standalone

This will be added later.