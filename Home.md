# BBS-io Server (v0.0.0)

**WORK IN PROGRESS**  This suite is a work in progress, features and implementation details will change as this progresses.

## Pre-Requisites

You will need the following in order to run this software at least until a 1.0 release is close.

* `node` - main runtime for the software
* build-tools - for npm install of binary modules
* `.Net` or `Mono` - used with `EdgeJS` for some use cases
* git - for initial integration points

## Features

BBS-io Server aims to be a full BBS Software Suite with the following features.  I'm planning on starting with the `bbs-data` and `bbs-api` to get far enough to implement the login options.  I'll follow that with `bbs-web`, `bbs-terminal`, `bbs-server`

* API used for all interactions
  * Support for embedded (TingoDB) and separate (MongoDB) support.
    * TingoDB (default)
      * Will serialize many API data requests on a per-collection basis
      * Not recommended for popular sites
      * Should support < 25 simultaneous users
   * MongoDB (optional)
     * Will allow for many more simultaneous users
     * Setup is outside the scope of this software
     * Hosted options (MongoHQ, MongoLab, etc)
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
    * Able to run separately from the BBS-io server.
  * Multiple implementation options
    * dosemu (Linux)
    * Synchronet (As Door Server, with interface script)
    * SBBSExec.dll wrapper (32-bit windows)
    * DosBox (64-bit windows, OSX, not recommended)
* Web UI
  * Flux / React
  * [HTMLTerm](https://github.com/rickparrish/HtmlTerm) integration for transparent door support
  * Interactive features (private message online users)
  * [shout](https://github.com/erming/shout) integration for IRC (future)
* Terminal UI (SSH, Telnet)
  * US-ASCII (initial baseline)
  * ANSI-BBS detection (initial)
  * Virtual Terminal (future)
    * Allow for pause/resume of interactions for use with multi-node chat interactions

## Services & Modules

* Configuration and Data
  * `bbs-config` - configuration with sane defaults
    * Will mainly have the configuration options for `bbs-data` as well as it's storage config
    * Will default to `/etc/bbs/config.json` or use `BBS_CONFIG` environment variable for the configuration path.
    * Will have a data configuration entry, either a MongoDB connection string/url or a directory path for TingoDB (default: "tingo": `/var/bbs/data/db/`).
    * Will have a data directory for additional configuration files (default: `/var/bbs/data/`)
  * `bbs-data` - data interaction interfaces
    * If tingo is used, there will be a single request handler/worker per database collection
    * If mongo is used, there can be many request handlers in a common pool, default to 100 connections.
  * `bbs-data-forums` - forum interfaces, exposed via API
  * `bbs-session` - Interfaces for live/interactive sessions, this will include multi-user chat, and access points for door-runners to be able to interact with.
  * `bbs-data-server` - will use `bbs-config` for storage and interface parameters.
    * Acts as a ZeroMQ host
    * Binding settings configured in `bbs-config` (default: "localhost:31337")
* `bbs-api` - API endpoints, will be exposed by `bbs-web-server`
* Door Runners - will run separately for more variable configuration options, will connect with `bbs-data-server` using a shared secret as part of its' configuration.
  * `door-runner-synchronet` - will be a door-runner server configured to interact with synchronet.
    * This will be the first available door-runner option.
  * `door-runner`sbbsexec` - will be a door-runner server configured to use `sbbsexec.dll` directly.
  * `door-runner-dosemu` - will be configured to use dos-emu, this will likely be the most supported version.
  * `door-runner-dosbox` - this will not be recommended, and should only be used in OSX, Windows (x64) or other environments where other options won't work.
* Web
  * `bbs-web` - BBS UI Interface
    * During development, will be its' own module
    * Once an installer phase is reached, the installer will copy the `bbs-web` as a "base" web UI, so a given sysop can modify it to their own needs.
  * `bbs-web-server` - Web server service, will run `bbs-web` server, configured to use `bbs-data` service.
* Terminal
  * `bbs-terminal` - Terminal based UI scripts
  * `bbs-terminal-service` - will run the services for actual terminal connections, this includes a transport (rlogin) interface for use with the door runners and the HTMLTerm front end.
* IRC
  * `bbs-irc-server` - Custom IRC server to integrate with `bbs-data`, `bbs-session` and shout front end (integrated with `sbbs-web`)
* NNTP
  * `bbs-nntp-server` - NNTP Server to integrate with `bbs-data` and `bbs-data-forums`
* Files - file access will be an adjunct to the bbs-terminal-service, and not available in the near future.