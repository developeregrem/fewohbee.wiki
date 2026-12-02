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

 - PHP 8.4 or higher with the extensions `intl` (with full ICU data), `gd`, `pdo_mysql`, `exif`, `ctype`, `iconv` and `zip`
 - a web server, e.g. nginx or Apache
 - MySQL 8.0+ or MariaDB; set `DB_SERVER_VERSION` in `.env` to match your server
 - [Composer](https://getcomposer.org/download/)

Optional:

 - **Redis** for caching and sessions (`USE_REDIS_CACHE=true` and the `REDIS_*` variables in `.env`). Not required: the file cache works fine for a single instance.
 - **HTTPS and `RELYING_PARTY_ID`** for passkey login, see [Webauthn / Passkey Login](https://github.com/developeregrem/fewohbee/wiki/Konfiguration#webauthn--passkey-login)
 - **An OpenID Connect provider** for single sign-on, see [Single Sign-On (OIDC)](https://github.com/developeregrem/fewohbee/wiki/Konfiguration#single-sign-on-oidc)
 - **S3-compatible storage** instead of local files, see [Image storage](https://github.com/developeregrem/fewohbee/wiki/Image-Storage)

 It is recommended to use the fewohbee-dockerized version of the application which is a pre-build setup with all necessary dependencies and configurations, see [Docker-Setup](https://github.com/developeregrem/fewohbee/wiki/Docker-Setup).

 If you need a custom setup (without docker), see detailed installation guide [here](https://github.com/developeregrem/fewohbee/wiki/Manual-Installation).