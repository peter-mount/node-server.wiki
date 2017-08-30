# node-server an extensible web server supporting http, https and http/2 (h2) protocols

> Note: This is a work in progress so some parts of the documentation will change.

## Introduction
This project came about whilst writing the new microservices backing [area51.onl](https://area51.onl), [uktra.in](http://uktra.in) & [departureboards.mobi](https://departureboards.mobi). Over time I ended up writing the same boiler plate express server code for each service and it soon became impossible to maintain each one. More so when uktra.in required h2 support as well.

So, I've split out the common code into two projects, this being the first one which handles the underlying webserver.

## Contents
1. [[Installing|Installing]]
1. [[Configuring|Configuring]]
   1. Servers
      1. [[http|Http Server]]
      1. [[https|Https Server]]
      1. [[h2|H2 Server]]
   1. [[Handlers]]
      1. [[Class Handler]]
      1. [[Reject Handler]]
      1. [[Status Handler]]

## Build status

First there's a dummy build which runs lint to check the code base is save, then builds the server to make certain it does build.
[![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=Public/node-server)](http://jenkins.area51.onl/job/Public/job/node-server/)

### Docker images

| Image | Tag | Status | Description |
| ----- | :-: | ------ | ----------- |
| area51/node-server | latest | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=Public/node-server-amd64)](http://jenkins.area51.onl/job/Public/job/node-server-amd64/) | Docker image for amd64 / intel
| area51/arm64v8-node-server | latest | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=Public/node-server-arm64v8)](http://jenkins.area51.onl/job/Public/job/node-server-arm64v8/) | Docker image for arm64v8
| area51/rpi-node-server | latest | [![Build Status](http://jenkins.area51.onl/buildStatus/icon?job=Public/node-server-rpi)](http://jenkins.area51.onl/job/Public/job/node-server-rpi/) | Docker image for the Raspberry Pi
