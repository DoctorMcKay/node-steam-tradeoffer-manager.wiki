`node-steam-tradeoffer-manager` is a node.js module for managing [Trade Offers](https://steamcommunity.com/my/tradeoffers) within the [Steam](https://steamcommunity.com) platform.

When you `require()` the module, the [`TradeOfferManager`](TradeOfferManager) class is returned.

# Support

To report an issue or bug, please use the [issue tracker](https://github.com/DoctorMcKay/node-steam-tradeoffer-manager/issues). For questions and help, please use the dedicated subforum in the [SteamRE Steam Group](https://steamcommunity.com/groups/SteamRE/discussions/3/).

# Examples

There are some examples available in the [examples](https://github.com/DoctorMcKay/node-steam-tradeoffer-manager/tree/master/examples) directory.

# SteamID

`node-steam-tradeoffer-manager` uses `SteamID` objects in a few places. These are objects provided by the [SteamID](https://github.com/DoctorMcKay/node-steamid) module. Due to potential version mismatches, use the `SteamID` module exported as a `SteamID` property from the main module.

Example:

```js
var TradeOfferManager = require('steam-tradeoffer-manager');
var SteamID = TradeOfferManager.SteamID;

var sid = new SteamID('[U:1:46143802]');
// do something with it...
```

# Static Methods

Static methods are methods which are called directly as properties of the root `TradeOfferManager` object, without it being instantiated.

### getStateName(state)
- `state` - A value from [`ETradeOfferState`](https://github.com/DoctorMcKay/node-steam-tradeoffer-manager/blob/master/resources/ETradeOfferState.js)

Gets the English name of a value from `ETradeOfferState`. Example:

```js
var TradeOfferManager = require('steam-tradeoffer-manager');
console.log(TradeOfferManager.getStateName(3)); // "Accepted"
```