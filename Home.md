`node-steam-tradeoffer-manager` is a node.js/io.js module for managing [Trade Offers](https://steamcommunity.com/my/tradeoffers) within the [Steam](https://steamcommunity.com) platform.

It's currently a work-in-progress.

# SteamID

`node-steam-tradeoffer-manager` uses `SteamID` objects in a few places. These are objects provided by the [SteamID](https://github.com/DoctorMcKay/node-steamid) module. Due to potential version mismatches, use the `SteamID` module exported as a `SteamID` property from the main module.

Example:

```js
var TradeOfferManager = require('steam-tradeoffer-manager');
var SteamID = TradeOfferManager.SteamID;

var sid = new SteamID('[U:1:46143802]');
// do something with it...
```