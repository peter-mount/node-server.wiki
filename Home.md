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
      1. [[Reject Handler]]
      1. [[Status Handler]]
