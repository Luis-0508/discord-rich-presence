<div align="center">

# Discord Rich Presence

**A small Node.js script that shows your own text, image and two buttons on your Discord profile.**

[![Node.js](https://img.shields.io/badge/Node.js-5fa04e?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![discord-rpc](https://img.shields.io/badge/discord--rpc-3-5865f2?logo=discord&logoColor=white)](https://www.npmjs.com/package/discord-rpc)
[![License](https://img.shields.io/badge/license-Apache--2.0-4d6b2f)](LICENSE)

<img src="docs/images/presence-layout.webp" alt="Illustration of where each config.json field appears on the presence card" width="600">

<sub>Illustration of the card layout, not a Discord screenshot.</sub>

</div>

## Overview

Fill in `config.json`, start the script while the Discord desktop app is running, and your profile shows a custom activity.

## Quick start

1. Install [Node.js](https://nodejs.org/).
2. Create an application in the [Discord Developer Portal](https://discord.com/developers/applications). Its name is the name shown in the presence.
3. Under **Rich Presence → Art Assets**, upload an image and remember its asset name.
4. Fill in `config.json`:

   | Field | Meaning |
   |---|---|
   | `clientId` | Application ID from the portal |
   | `details` | Text under the application name |
   | `large_image` | Name of the uploaded art asset |
   | `large_text` | Tooltip of the image |
   | `label`, `url` | First button |
   | `label2`, `url2` | Second button |

5. Install and run:

   ```bash
   npm i
   node status.js
   ```

   On Windows you can also double-click `startRPC.bat` after installing.

## Project status

An old hobby project, not maintained. It depends on `discord-rpc` 3 and has not been tested against current Discord clients.

## License

[Apache-2.0](LICENSE)
