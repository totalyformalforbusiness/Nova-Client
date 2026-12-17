# Nova Client

Fabric client mod for Minecraft 1.21.4.

## Features
- Sus chunk: scans chunks the server sends you and scores them by signs of player activity (storage, beds, furnaces, underground lights, unnatural blocks, redstone). Results save per world.

## Build with GitHub
1. Push this repo to GitHub (include the hidden `.github` folder).
2. Open the **Actions** tab, then the latest **build** run.
3. Download the `nova-client` artifact, unzip it, and put the jar in your mods folder next to Fabric API.

## Other Minecraft versions
Edit `gradle.properties` (and the `minecraft` range in `src/main/resources/fabric.mod.json`).
