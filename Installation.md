### Table of contents

* [Introduction](#vorwort)
* [Requirements](#requirements)
* [Hardware](https://github.com/developeregrem/fewohbee/wiki/Hardware)
* [Software](https://github.com/developeregrem/fewohbee/wiki/Software)

<a name="vorwort"></a>
## Introduction

Before the application can be used, you need a web server on which the application can run. 
> The pension management software is a web application that can be accessed with any modern browser or smartphone. It is **not** desktop software that is simply installed with an .exe file, for example.

<a name="requirements"></a>
## Requirements

To use the tool, you need a small web server that meets the following requirements:

 - PHP 8.4 or higher (php-intl extension must be installed)
 - a webserver e.g. nginx or apache
 - a database server (mysql or mariadb is recommended)

 It is recommended to use the fewohbee-dockerized version of the application which is a pre-build setup with all necessary dependencies and configurations, see [Docker-Setup](https://github.com/developeregrem/fewohbee/wiki/Docker-Setup).

 If you need a custom setup (without docker), see detailed installation guide [here](https://github.com/developeregrem/fewohbee/wiki/LAMP-Stack:-Apache,-MySQL,-PHP-(Ubuntu-22)).