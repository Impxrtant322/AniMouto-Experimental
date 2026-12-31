# AniMouto Experimental [![GitHub package.json version](https://img.shields.io/github/package-json/v/Impxrtant322/AniMouto-Experimental?style=flat-square)](https://github.com/Impxrtant322/AniMouto-Experimental/releases/latest) [![GitHub](https://img.shields.io/github/license/Impxrtant322/AniMouto-Experimental?style=flat-square)](https://en.wikipedia.org/wiki/MIT_License) [![Discord](https://img.shields.io/discord/1311848924239106098?logo=discord&logoColor=white&label=Discord&style=flat-square)](https://discord.gg/bpEGPyH55Q)

<a><img align="right" src="https://animouto.moe/logo_128px_bg.png"></a>

### Experimental version of AniMouto with new features and bug fixes. NOT THE ORIGINAL, DEVELOPED SEPARATELY.

AniMouto Experimental is a continuation of [AniMouto](https://github.com/TehNut/AniMouto) by **Bicky** ([TehNut](https://github.com/TehNut)), **maintained with permission from the original developer.**

As the original developer of this application has said that they are focusing on other projects and not this,
I have decided to take on the challenge of maintaining this project for years to come. If you have questions, pop into my [discord server](https://discord.gg/bpEGPyH55Q) and @ Genesis.

Some notable changes and updates:
1. Finally added the anime editor, so you can edit your anime statuses directly from the web extension.
2. Fixed notifications tab from being blank.

#### Click below to get your respective extension from their web store:

[Firefox](https://addons.mozilla.org/en-GB/firefox/addon/animouto-experimental/)

[Chromium](https://chromewebstore.google.com/detail/animouto-experimental/cbhiciobopkafdkekindhidajdhkioef)

(YOU DO NOT NEED THE ORIGINAL ANIMOUTO EXTENSION FOR THIS EXTENSION TO WORK)

### All credit for the original design and codebase goes to Bicky. The original developer may request changes to, or the privating of, this repository at any time.

### AniMouto original description:

AniMouto is an unofficial AniList extension which allows quick access to many features of AniList including your current Airing, Anime, and Manga lists, notifications, and search.

AniMouto is designed to feel like a true extension to AniList by providing a very similar look and feel.

## Images

<img src="https://animouto.moe/preview/list.png" width="280"> <img src="https://animouto.moe/preview/search.png" width="280"> <img src="https://animouto.moe/preview/details.png" width="280"> <img src="https://animouto.moe/preview/notifications.png" width="280"> <img src="public/images/animoutoEditor.png" width="280">

## Contributing

Make sure you have [Node.js](https://nodejs.org/) installed.

Run these commands to get the project locally:

```sh
git clone https://github.com/Impxrtant322/AniMouto-Experimental.git # or clone your own fork
cd AniMouto-Experimental
npm install
npm run codegen:graphql
```

The dependencies should now all be installed. Next, run the `watch:*` script. This will watch for file changes and rebuild the extension for each supported browser environment. You can either install the built directories as temporary extensions, or run the relevant `serve` command to launch temporary browser environments with the extension pre-installed.

### Packaging

#### `npm run build:*`

Builds the project for all supported browser environments and places them into `/dist/`.
