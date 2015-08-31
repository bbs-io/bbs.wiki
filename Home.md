# BBS-io Server (v0.0.0)

**WORK IN PROGRESS**  This suite is a work in progress, features and implementation details will change as this progresses.

## Pre-Requisites

You will need the following in order to run this software at least until a 1.0 release is close.

* [docker](https://www.docker.com/) >= 1.7.1
* [docker-compose](https://docs.docker.com/compose/install/) >= 1.3
* git - for initial integration points

## Features

BBS-io Server aims to be a full BBS Software Suite with the following features.

* Service oriented using docker-compose.
  * Single-Server default, custom cluster options
  * [RethinkDB](http://www.rethinkdb.com/) data store
  * [NodeJS](nodejs.org) based services
  * [DOSemu](http://www.dosemu.org/) for legacy DOS based door support
* API used for all interactions
  * Authentication
    * OAuth2 Support
    * Multiple login options to a single profile
    * SysOp Limitations
      * Limit logins per IP
      * Limit access from TOR exit nodes
      * Email Validation
* Door Runner - DOS Door Support
  * Able to have multiple door-runner instances
    * Each runner will have its' own door configuration
* Web UI
  * Redux / React
  * [HTMLTerm](https://github.com/rickparrish/HtmlTerm) integration for transparent door support
  * Interactive features (private message online users)
  * [shout](https://github.com/erming/shout) integration for IRC (future)
* Terminal UI (SSH, Telnet)
  * US-ASCII (initial baseline)
  * ANSI-BBS detection (initial)
  * Virtual Terminal (future)
    * Allow for pause/resume of interactions for use with multi-node chat interactions

## Services & Modules

* Data
  * `bbs-data` - data interaction interfaces
    * Will be the default named container running RethinkDB
  * `bbs-session` - active session data
    * Will be teh default named container running Redis
* Web
  * `bbs` - BBS Primary API and Web Interface(s)
* Door Runner
  * `door-runner-dosemu` - will be configured to use dos-emu, this will likely be the most supported version.
* Terminal
  * `bbs-terminal` - will run the services for actual terminal connections, this includes a transport (rlogin) interface for use with the door runners and the HTMLTerm front end.
* IRC
  * `bbs-irc` - Custom IRC server to integrate with `bbs-data`, `bbs-session` and shout front end (integrated with `sbbs-web`)
* NNTP
  * `bbs-nntp` - NNTP Server to integrate with `bbs-data` and `bbs-data-forums`
