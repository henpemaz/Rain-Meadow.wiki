## How do I set my mod as high impact?
You need to add a `RainMeadow.json` to the directory of your mod  (same directory as modinfo.json), you can then specify your mod as high impact by putting it's id in the `sync_required_mods` array.

It should look something like this:
```json
{
    "sync_required_mods": [
        "my_cool_mod",
    ],

    "banned_online_mods": [
        "incompatible_icky_mod",
    ]
}
```

If you need any more help you can ping forthfora, since the worked on the mod compatibility stuff.


## How do I make meadow a soft dependency?
If you want your mod to work with meadow but only as a solf dependency, you need to make *sure* that you don't call libraries that don't exist ! 
So we first of all need a way to detect if meadow is loaded.
```csharp
public static bool meadowEnabled = false;
public static void CheckMods()
{
    meadowEnabled = ModManager.ActiveMods.Any(x => x.id == "henpemaz_rainmeadow"); // Set meadowEnabled to true if it's loaded.
}
```

You'll then need a (or multiple) dedicated .cs file that loads all the Meadow libraries that you need. 
Be sure it's in a **separated place** than the rest of your code to avoid accidentally running it when Meadow is not enabled.
> [!NOTE]
> For Steam users you can get the reference for Meadow in `Steam\steamapps\workshop\content\312520\3388224007\plugins`. To check the functions, we recommend using the [GitHub Page](https://github.com/henpemaz/Rain-Meadow) as it contains all the source code for the Rain Meadow project.
```csharp

using RainMeadow;
using MyPlugin;

public class MeadowCompat
{
    // All your code that has to do with Rain Meadow

    public static void ApplyHooks()
    {
        // All the hooks you'll need to add if Rain Meadow is enabled
    }
}
```
> [!CAUTION]
> Be sure to call `MeadowCompat` ONLY, and ONLY if you are SURE that Meadow is loaded (aka `Plugin.meadowEnabled` is true). ONLY use Meadow librairy here, or the game WILL softlock when Rain Meadow is disabled, with NO log or error to tell you anything about what happened.

You can then hook all the functions your want from MeadowCompat on `PostModsInit`
```csharp
public void OnEnable()
{
    // Your code
    On.RainWorld.PostModsInit += PostModsLoad;
}
public static void ApplyMeadowHooks()
{
    if (meadowEnabled)
    {
        MeadowCompat.ApplyHooks();
    }
}
```

> [!TIP]
> Hooking on `On.RainWorld.PostModsInit` will guarantee that Rain Meadow, was indeed loaded, skipping the problematic nature of mod load order.

## How do I check if cheats are enabled/disabled in my lobby?
If your mod allows players to cheat consider restricting certain functionality based on whether or not the user's lobby has cheats enabled. You can check this with `OnlineManager.CheatsAllowed`, which will return true if cheats are enabled in the user's lobby, if the user is the lobby host or if the user is offline.

If you do not wish to use Rain Meadow as a soft dependency, you can use the following snippet to safely check the value regardless of whether Rain Meadow is currently loaded. As reflection is computationally expensive this variable should be statically set in `ProcessManager.PostSwitchMainProcess`, where it only gets called once after a process switch.
```csharp
// Use this boolean to control the functionality of your mod based on the lobby's cheat setting.
meadowCheatsAllowed = (bool?)Type.GetType("RainMeadow.OnlineManager, Rain Meadow")?.GetProperty("CheatsAllowed", BindingFlags.Static | BindingFlags.Public)?.GetValue(null) ?? true;
```

Lastly in your modinfo.json add Meadow (`henpemaz_rainmeadow`) to your "priorities". This will ensure Rain Meadow always gets loaded before your mod preventing any issues with load order. This will NOT make Rain Meadow a required mod.
```json
{
  "id": "yourmodid",
  "name": "Your Mod",
  "version": "1.0.0",
  "authors": "You",
  "description": "",
  "requirements": [],
  "requirements_names": [],
  "priorities": [ "henpemaz_rainmeadow" ],
  "checksum_override_version": true
}
```

## How does the state networking work?
1. Every object has an owner
2. Every owner reports their object's state data to the resource owner
3. Resources can be RoomSessions, WorldSessions, OverworldSessions, or Lobby
4. The resource owner broadcasts the state you're sending them to everyone subscribed (participating) in the resource
5. Think of this like a starfish. An individual arm reports to the core body, the body then reports to all other appendages 

## How do I get the networked room/world/lobby?
Every ressources is mapped in a static ConditionalWeakTable. You can get your resource with those functions :
```csharp
// From Room to RoomSession
RoomSession.map.TryGetValue(room.abstractRoom, out var roomSession);
room.abstractRoom.GetResource();

// From RoomSession to AbstractRoom
roomSession.absroom;

// From RoomSession to Room
roomSession.absroom?.realizedRoom;

// From World to WorldSession
WorldSession.map.TryGetValue(world, out var worldSession);
world.GetResource();

// From WorldSession to World
worldSession.world;

// Get the Lobby 
OnlineManager.lobby

// Get the Lobby State
OnlineManager.lobby?.state
```
> [!CAUTION]
> Those functions are not garanteed to return an object (for example : the ressource hasn't been created yet), so be sure to check if everything exists.

> [!TIP]
> `OnlineManager.lobby` holds all the lobby information you need. Lobby will only exist if you're currently online so it can be used to check if the user is in an online session.


## How do I get a networked object?
All PhysicalObject are also mapped and can be obtained with those functions :
```csharp
// From PhysicalObject to OnlinePhysicalObject
OnlinePhysicalObject.map.TryGetValue(physicalObject.abstractPhysicalObject, out var onlinePhysicalObject);
physicalObject.abstractPhysicalObject.GetOnlineObject();

// From OnlinePhysicalObject to AbstractPhysicalObject
onlinePhysicalObject.apo;

// From OnlinePhysicalObject to PhysicalObject
onlinePhysicalObject.apo?.realizedObject;

// From Creature to OnlineCreature
OnlineCreature.map.TryGetValue(creature.abstractCreature, out var onlineCreature);
creature.abstractCreature.GetResource();

// From OnlineCreature to Creature
worldSession.world;
```


## How do I get a specific online player from in-game?

An `OnlinePlayer` is the client of someone, not to be mistaken with the `OnlineCreature` of a `Player` object !

The `OnlinePlayer` is the owner of the online objects in Meadow. You can get the owner of a creature by finding its online counterpart, then getting the `OnlinePlayer` that owns it.

`OnlineManager.players` lists everyone in your current session.
`OnlineManager.mePlayer` gets well... your client !

If you don't own an object, you won't be able to do certain actions on it (for example : moving the object) as it will be overwritten by it's actual owner.

```csharp
// Getting the owner of an OnlineEntity
onlineEntity.owner

// Getting the owner of an Player (the slugcat !)
player.abstractCreature.GetOnlineCreature().owner

// Getting the owner of an object
physicalObject.abstractPhysicalObject.GetOnlineObject().owner

// Finding if you own that object. Be careful, this is a meadow extention !
physicalObject.isLocal()

// Example on how to iterate over in-game avatars (the slugcat !) and link to a player (the OnlinePlayer)

foreach (var playerAvatar in OnlineManager.lobby.playerAvatars.Select(kv => kv.Value))
{
    if (playerAvatar.type == (byte)OnlineEntity.EntityId.IdType.none) continue; // not in game
    if (playerAvatar.FindEntity(true) is OnlinePhysicalObject opo && opo.apo is AbstractCreature ac)
    {
        if (opo.id == OnlineManager.mePlayer.id)
        {
            RainMeadow.Debug("Found me!");
            break;
        }
    }
}
```

## How do I add new data to be synced ?
Read [State vs RPCs](https://github.com/henpemaz/Rain-Meadow/wiki/State-vs-RPC)