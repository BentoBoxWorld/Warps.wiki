## Introduction

**Addon Requests** allow plugins and addons to access to internal addon data without necessarily injecting or overwriting the said addon.

This is especially useful for plugins, whose access to addon's classes is restricted by [Java's ClassLoader visibility principle](https://www.javatpoint.com/classloader-in-java) (which can be summed up as the following: *child ClassLoader can see all the classes loaded by the parent ClassLoader, but the parent ClassLoader cannot see the classes loaded by the child ClassLoader*).

## Available Addon Requests

### Get a Sign Info: `getSignInfo`

```java
/**
 * Since v1.6.2
 * Gets the warp sign text and material type for player's UUID in world
 * @param playerUUID UUID of the player, not null.
 * @param worldName Name of the world (Overworld) the island is in, not null.
 * @return SignCache object that contains sign's content and type
 */
public SignCache getSignInfo(UUID playerUUID, String worldName) {
    return (SignCache) new AddonRequestBuilder()
        .addon("WelcomeWarps")
        .label("getSignInfo")
        .addMetaData("world", worldName)
        .addMetaData("uuid", playerUUID)
        .request();
}
```

Possible values returned:
* `SignCache` object that contains empty `List<String>` and material `AIR`.
* `SignCache` object that contains `List<String>` with each line of sign, and material type of sign.

### Get Sorted Warps: `getSortedWarps`

```java
/**
 * Since v1.6.2
 * Returns a sorted list of warps with most recent players listed first.
 * @param worldName Name of the world (Overworld) the island is in, not null.
 * @return a List containing the UUIDs of the island owners whose island has a warp sign,
 *         or an empty list if the specified world doesn't exist or doesn't contain warps.
 */
public List<UUID> getSortedWarps(String worldName) {
    return (List<UUID>) new AddonRequestBuilder()
        .addon("WelcomeWarps")
        .label("getSortedWarps")
        .addMetaData("world", worldName)
        .request();
}
```

Possible values returned:
* an empty List if the specified world doesn't exist or doesn't contain warps;
* a List containing the UUIDs of the island owners whose island has a warp sign ordered by most recent added.

### Get Player Warp Location: `getWarp`

```java
/**
 * Since v1.6.2
 * Returns the location of the warp for player or null if one is not found
 * @param playerUUID UUID of the player, not null.
 * @param worldName Name of the world (Overworld) the island is in, not null.
 * @return a Location that represents warp sign location,
 *         or null if one is not found.
 */
public Location getWarp(UUID playerUUID, String worldName) {
    return (Location) new AddonRequestBuilder()
        .addon("WelcomeWarps")
        .label("getWarp")
        .addMetaData("world", worldName)
        .addMetaData("uuid", playerUUID)
        .request();
}
```

Possible values returned:
* null if player does not has warp in given world;
* a Location of the warp sign.

### Get all warp in World: `getWarpMap`

```java
/**
 * Returns the players whose island has a warp sign in given world mapped to the warp sign location.
 * @param worldName Name of the world (Overworld) the island is in, not null.
 * @return a Map containing the UUIDs of the island owners whose island has a warp sign, mapped to the warp sign location,
 *         or an empty map if the specified world doesn't exist or doesn't contain warp sign.
 */
public Map<UUID, Location> getWarpMap(String worldName) {
    return (Map<UUID, Location>) new AddonRequestBuilder()
        .addon("WelcomeWarps")
        .label("getWarpMap")
        .addMetaData("world", worldName)
        .request();
}
```

Possible values returned:
* an empty Map if the specified world doesn't exist or doesn't contain warp signs;
* a Map containing the UUIDs of the island owners whose island has a warp sign, mapped to the warp sign location.

### Check if player has a warp sign: `hasWarp`

```java
/**
 * Since v1.6.2
 * Returns if given player in given world has a warp sign.
 * @param playerUUID UUID of the player, not null.
 * @param worldName Name of the world (Overworld) the island is in, not null.
 * @return {@code true} if player has a warp sign in given world,
 *         otherwise {@code false}.
 */
public boolean hasWarp(UUID playerUUID, String worldName) {
    return (boolean) new AddonRequestBuilder()
        .addon("WelcomeWarps")
        .label("hasWarp")
        .addMetaData("world", worldName)
        .addMetaData("uuid", playerUUID)
        .request();
}
```

Possible values returned:
* false if player does not has warp in given world;
* true if player has a warp sign in given world.


### Get Set of all Warps: `listWarps`

```java
/**
 * Since v1.6.2
 * Returns a Set that contains all known warps in given world
 * @param worldName Name of the world (Overworld) the island is in, not null.
 * @return a Set containing the UUIDs of the island owners whose island has a warp sign,
 *         or an empty Set if the specified world doesn't exist or doesn't contain warps.
 */
public Set<UUID> listWarps(String worldName) {
    return (Set<UUID>) new AddonRequestBuilder()
        .addon("WelcomeWarps")
        .label("listWarps")
        .addMetaData("world", worldName)
        .request();
}
```

Possible values returned:
* an empty Set if the specified world doesn't exist or doesn't contain warps;
* a Set containing the UUIDs of the island owners whose island has a warp sign.