The quickest way to use TruckSim Navigator is to:

1. install the [`scs-sdk-plugin`](https://github.com/truckermudgeon/scs-sdk-plugin) for ATS
2. download the [official TruckSim Navigator telemetry client](https://github.com/truckermudgeon/maps/releases)
3. run the client and visit the URL that it prints out

But if you prefer running everything from source and connecting to your own servers, then follow the directions below.

> [!NOTE]
> 
> These directions assume you're on macOS or Linux, are comfortable running commands in a terminal, and have experience
> setting up web servers.
> 
> If you're on Windows and run into problems, try installing and using [WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

## Overview

TruckSim Navigator is made up of three packages from the [`maps` repo](https://github.com/truckermudgeon/maps):

| package           | description                                                                                                                           |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| `apis/navigation` | the backend server that handles browser and telemetry client connections, calculates routes, and performs searches                    |
| `apps/navigator`  | the webapp that runs on a browser (e.g., on your tablet, or phone, or second monitor, or...) and communicates with the backend server |
| `clis/navigator`  | a command-line telemetry client that runs on the same computer as ATS and sends telemetry data to the backend server                  |

To run everything from source, you'll need to:

1. download the source and install its dependencies
2. install the `scs-sdk-plugin` for ATS
3. parse the ATS and ETS2 game files and generate data required by `apis/navigation` and `apps/navigator`
4. run the `apis/navigation` backend server
5. run a web server to serve the `apps/navigator` webapp
6. run the `clis/navigator` telemetry client and visit the URL that it prints out

## Prerequisites

1. Ensure the following are installed on your system:
    - [Node and npm](https://nodejs.org/en/download)
    - [node-gyp](https://github.com/nodejs/node-gyp?tab=readme-ov-file#installation)
    - [make](https://www.gnu.org/software/make/)
    - [zip](https://infozip.sourceforge.net/Zip.html) (preinstalled on macOS and most Linux distros)
2. Follow the `maps` repo's [installation instructions](https://github.com/truckermudgeon/maps?tab=readme-ov-file#installation) to download the source code and install its dependencies.
3. Install the [`scs-sdk-plugin`](https://github.com/truckermudgeon/scs-sdk-plugin) for ATS
4. Both **American Truck Simulator** and **Euro Truck Simulator 2** must be installed — the navigation backend
   requires data from both maps to start up. Edit the `Makefile` and update the
   [`ATS_DIR`](https://github.com/truckermudgeon/maps/blob/fae070830eb4e3509410b099acc30ca1b8595dd4/Makefile#L6) and
   [`ETS2_DIR`](https://github.com/truckermudgeon/maps/blob/fae070830eb4e3509410b099acc30ca1b8595dd4/Makefile#L7)
   constants to point to your installations.

## Running everything locally, e.g., for development

```shell
# parse the ATS and ETS2 game files and generate data for `apis/navigation`
# and `apps/navigator`. this may take a few minutes. produces
# `out/usa-navigation.zip` and `out/europe-navigation.zip` for the backend,
# plus the loose files `apps/navigator` needs.
make navigation-data navigator-data-dev

# start the backend server. it reads `out/{usa,europe}-navigation.zip`
# from the `out/` directory by default.
npm run start -w packages/apis/navigation

# start the development webapp server in a separate terminal.
npm run start -w packages/apps/navigator

# start the telemetry client in development mode in a separate terminal.
npx navigator-client
```

## Deploying to a production server

### Deploying `apis/navigation`

To run the `apis/navigation` backend server on a production server:

1. Follow Prerequisite Steps 1 and 2, listed above, to download and install the code on your production server.
2. Run `make navigation-data` on your local machine that has ATS and ETS2 installed. It will create an `out/`
   subdirectory containing `usa-navigation.zip` and `europe-navigation.zip` — one self-contained bundle per map,
   holding the parser data, graph data, and search data the backend needs.
3. Copy the two zip files to your production server. Your production server's file layout should look something like:
    ```
    maps/                              # the directory containing the `maps` source
    ├── node_modules/
    ├── out/                           # only the two zips need to be copied here
    │   ├── usa-navigation.zip
    │   └── europe-navigation.zip
    ├── packages/
    ├── eslint.config.mjs
    ├── LICENSE
    ├── Makefile
    └── ...
    ```
    The backend opens each zip in place — no need to unpack them. The path it scans is `out/` by default; pass a
    different directory as the first CLI argument to `npm run start -w packages/apis/navigation` if your bundles live
    elsewhere.

    > [!NOTE]
    > Both bundles are required: the backend loads USA and Europe data on startup and will fail to start if either
    > zip is missing.
4. Create the `packages/apis/navigation/.env.local` on your production server. It should look something like:
    ```dotenv
    # the URL of where you'll be deploying the `apps/navigator` webapp.
    ALLOWED_ORIGIN=https://navigator.example.com
    # 'true' or 'false', depending on whether or not `apis/navigation` will be served behind a proxy.
    TRUST_PROXY=true
    ```
5. Run `npm run start -w packages/apis/navigation` on your production server
6. Do whatever you'd normally do to expose port 62840 on your production server to the outside world (caddy, nginx,
   Cloudflare Tunnel, etc.) on some domain, e.g., `api.example.com`.

If everything is set up correctly, you should be able to visit https://api.example.com/health and see the word `ok`.

### Building and deploying `apps/navigator`

To run the `apps/navigator` webapp on a production web server:

1. Follow Prerequisite Steps 1 and 2, listed above, on your local machine
2. Create `packages/apps/navigation/.env.production.local`. It should look something like:
    ```dotenv
    VITE_TILE_ROOT_URL=
    VITE_PIXEL_ROOT_URL=

    # navigator api websocket url.
    # the hostname (e.g., api.example.com) should match whatever used when deploying `apis.navigation`.
    VITE_WS_URL=wss://api.example.com/navigator
    ``` 
3. Run `make navigator` on your local machine. It will create a `navigator.truckermudgeon.com` sibling directory.
4. Copy the files generated by `make` to your production server. The file layout should look something like:
    ```
    navigator.truckermudgeon.com/
    ├── assets/
    │   ├── index-BiQWLqnd.js
    │   ├── index-wcV1rBgv.css
    │   ├── inter-cyrillic-400-normal-BLGc9T1a.woff2
    │   └── ...
    ├── ats.pmtiles
    ├── ats-footprints.pmtiles
    ├── extra-labels.geojson
    ├── index.html
    ├── sprites.json
    ├── sprites.png
    ├── sprites@2x.json
    ├── sprites@2x.png
    └── world.pmtiles
    ```
5. Do whatever you'd normally do to start a web server that serves the webapp files (caddy, nginx, a Cloudflare R2
   bucket linked to a domain, etc.) from some URL, e.g., `navigator.example.com`. If you've set it up correctly, you
   you should be able to visit `https://navigator.example.com` and see the TruckSim Navigator pairing screen.

### Building `clis/navigator`

To build a version of `clis/navigator` that connects to your own `apis/navigation` backend server:

1. Follow Prerequisite Steps 1 and 2, listed above, to download and install the code on your local machine with ATS.
2. Edit `packages/clis/navigator/constants.ts` and update the production URLs to point to your `apis/navigation` and
   `apps/navigator` deploys:
   ```ts
   export const NODE_ENV = process.env.NODE_ENV ?? 'development';
   export const apiUrl =
     NODE_ENV === 'development'
       ? 'ws://localhost:62840/telemetry'
       : 'wss://api.example.com/telemetry';  // edit this
   export const healthUrl =
     NODE_ENV === 'development'
       ? 'http://localhost:62840/health'
       : 'https://api.example.com/health';   // and this
   export const navigatorUrl =
     NODE_ENV === 'development'
       ? 'http://localhost:5173'
       : 'https://navigator.example.com';    // and also this.
   ```
3. Run `npm run build -w packages/clis/navigator '--' --outfile out/trucksim-navigator` to build the client executable
   `trucksim-navigator` in the `out/` subdirectory.

Run `out/trucksim-navigator`. It should print out URLs that point to the `apps/navigator` webapp you deployed above.

Alternatively, instead of doing Step 3, you can run the client in production mode without building an executable by
running the command:

```shell
NODE_ENV=production npx navigator-client
```
