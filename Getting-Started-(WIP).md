- `OnlineManager.lobby` holds all the lobby information you need
- `OnlineManager.players` lists everyone in your session

## How do I get a specific online player from in-game?

```csharp
// Class: Player (self)

// Option 1
self.abstractCreature.GetOnlineCreature().owner

// Option 2, can be ran outside Player class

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

// Option 3
self.isLocal() # Is it me running this code?
```

## How does the state networking work?
1. Every object has an owner
2. Every owner reports their object's state data to the resource owner
3. Resources can be RoomSessions, WorldSessions, OverworldSessions, or Lobby
4. The resource owner broadcasts the state you're sending them to everyone subscribed (participating) in the resource
5. Think of this like a starfish. An individual arm reports to the core body, the body then reports to all other appendages 

## How do I get the networked room/world/lobby?
- `RoomSession.map.TryGetValue(abstractRoom, out var roomSession)`
- `WorldSession.map.TryGetValue(world, out var worldSession)`
- `if (OnlineManager.lobby.state is Lobby.LobbyState ls)`


## How do I get a networked object?
- `abstractPhysicalObject.GetOnlineObject()`
- `OnlinePhysicalObject.map.TryGetValue(abstractPhysicalObject, out var opo)`

## How do I add new data?
Read [State vs RPCs](https://github.com/henpemaz/Rain-Meadow/wiki/State-vs-RPC-(WIP))