# Overview

Meadow's Engine is mainly built on two different networking structures: States, and RPCs.

## When to use State vs RPC
### RPC:
- can be sent directly to anyone
- is sent in full every tick until acknowledged. The client *will* receive it as fast as possible.
- doesn't have any compression fancies, think before using with big datastructures or lots of objects.

### State:
- is sent to all clients that are subscribed to the resource/entity, always goes from entity-owner to resource-owner ("feed"), then resource-owner to subscribers ("subscription").
- because state stops sending once the resource/entity ceases existing (or client unsubscribes) some state-changes near end-of-life might never been seen (or even long-living ones given enough lag)
- once the client has acknowledged state at least once, delta-encoding kicks in, state that doesn't change doesn't take any bandwidth (does take a bit of processing and allocation tho)
- the delta encoding system ain't the brightest and quite a few things can break it
- don't store reference-types and change their content, make new refs (otherwise old-data and new-data refcompare the same and nothing is sent)
- if you need list-like and dict-like structures that will be changed during gameplay, have a look at the Meadow.Generics namespace for some delta-aware datatypes (they don't re-send in full on change!)
- stuff that implements idelta needs to be in a field marked as nullable, I haven't made it smart enough to only use nullable mode in delta mode

### In general:
- Use RPCs for changing data that you don't own: "I damaged your creature", "the lobby's food is now +1"
- Use RPCs for things that "happen" and might not be observable through state alone (state is non-guaranteed delivery, something that goes 0->1->0 or 0->1->destroyed might never be 1 on the receiving end, ie. bombs exploding, input-dependant things)

- Use state for everything else, it's the most efficient choice.

### Keep in mind:
- When using RPCs to a client directly be mindful of the data-path that States take if your logic depends on other state on the receiving end. It's usually better practice to let the resource-owner broadcast RPCs that are relative to a resource's state (if not resource-owner, send rpc to resource-owner, if resouce-owner, process and send rpc to everyone else but entity-owner), if other, just process.

# States

## Delta Support Levels
- `None` == no delta support, send in full every time
- `FollowsContainer` == what does the parent delta do. If RealizedCreatureState is Full, and you mark EggBug as followcontainer, it’ll follow realizedCreature
- `Nullable` == send in full on change. If it’s null, send a boolean null bit.
- `Full` == deep comparison, uses the most CPU

## Field Groups
Example: `OnlineField("group='myGroup'")`

Field-groups are a way to organize fields in groups that each have that boolean flag for sent-or-skipped.

Each group means an extra bool that is continuously sent on every message about that resource/entity.

If any field in the field-group has changed, that entire field-group will be re-sent (because that's more efficient that just supporting every single field be optional).

## State Examples (for an entity)

Here is another example for an entity state instead :

```csharp
public class MyNewEntityData : OnlineEntity.EntityData
{
    [UsedImplicitly]
    public MyNewEntityData() { }

    public override EntityDataState MakeState(OnlineEntity entity, OnlineResource inResource)
    {
        return new State(entity);
    }

    public class State : EntityDataState
    {
        [OnlineFieldHalf]
        public float MyFloat;
        [OnlineField]
        public int MyInt;
        [OnlineField]
        public bool MyBool;
        [OnlineField]
        public Color MyColor;

        [UsedImplicitly]
        public State() { }
        
        public State(OnlineEntity onlineEntity)
        {
            // Optional checks

            this.MyFloat = GetMyFloatForEntityData(onlineEntity);
            this.MyInt = GetMyIntForEntityData(onlineEntity);
            this.MyBool = GetMyBoolForEntityData(onlineEntity);
            this.MyColor = GetMyColorForEntityData(onlineEntity);
        }
      
        public override void ReadTo(OnlineEntity.EntityData data, OnlineEntity onlineEntity)
        {
            if (ThisDataIsInvalid(onlineEntity)) { return; }

            SetMyFloatForEntityData(onlineEntity, this.MyFloat);
            SetMyIntForEntityData(onlineEntity, this.MyInt);
            AnotherClass.ImportantBoolToBeSynced = this.MyBool;
            SetMyColorForEntityData(onlineEntity, this.MyColor);
        }

        public override Type GetDataType()
        {
            return typeof(MyNewEntityData);
        }

    }
}
```

To add that state to your creature/item, you can as well use `onlineEntity.AddData(new MyNewEntityData())` on the ctor of your object.

## State Examples (for a Resource)

For when you want to leverage the state-system for syncing variables. Consider adding "group=<someGroup>" to your state variable. Let's add new data to the lobby-level resource
### LobbyData Example
```csharp
internal class MyCoolLobbyData : OnlineResource.ResourceData
    {
        public MyCoolLobbyData() { }

        public override ResourceDataState MakeState(OnlineResource resource)
        {
            return new State(this, resource);

        }

        internal class State : ResourceDataState
        {
            [OnlineField(group = "myGroup")]
            public bool isInGame;

            public State() { }
            
            // takes the current value in the State
            // This runs every engine tick (20 FPS)
            // This is written to by the owner of the resource. So if I own the lobby, I write data here
            public State(MyCoolLobbyData data, OnlineResource onlineResource) 
            {
                ArenaOnlineGameMode arena = (onlineResource as Lobby).gameMode as ArenaOnlineGameMode;
                bool myMode = MyCoolNewGameMode.isMyCoolGameMode(arena, out var coolMode);
                if (myMode)
                {      
                    this.isInGame = coolMode.isInGame;
                }   
            }
            
            // read the value in the State and applies it
            // ReadTo is what the subscriber's are seeing on their end from the broadcasting sender!
            public override void ReadTo(OnlineResource.ResourceData data, OnlineResource resource) 
            {
                var lobby = (resource as Lobby);
                bool myMode = MyCoolNewGameMode.isMyCoolGameMode(arena, out var coolMode);
                if (myMode)
                {
                    coolMode.isInGame = this.isInGame;
                }
            }

            public override Type GetDataType() => typeof(MyCoolLobbyData);
        }
    }
```
> [!CAUTION]
> Likewise with RPCs, setup your ReadTo function defensively to avoid parsing malformed data.
> [!TIP]
> Use `OnlineFieldHalf` for floating point values that you don't need to have a high precission on such as float and Vector2 values to save on bandwidth.

# RPCs
## RPC Examples:

An RPC divides itself in two : the calling and the function executed.

The call uses `onlinePlayer.InvokeRPC(delegate, arguments)` (or `onlinePlayer.InvokeOnceRPC(delegate, arguments)` if you don't need to guarantee that the other client will receive it). `delegate` takes the RPC function, while the `arguments` takes the arguments of it, with the exception of the first one, which should be always an `RPCEvent`.

The RPC function takes either the `[RPCMethod]` tag, which indicates that this method is an RPC, or the `[SoftRPCMethod]` tag, which indicates that this RPC may not be present across all clients. It can takes as many argument as you wish, as long as the first one is an `RPCEvent`. This argument contains information about the RPC (for example, who sent it) and doesn't need to be passed in the call.

> [!CAUTION]
> ALWAYS pass the online counterpart of rooms, objects and creatures. The object directly cannot be compared to the one in another client.

> [!TIP]
> If the function of the RPC depends on the room or the world (example : you want to replicate an effect in the room for all clients to see), be sure to only solicitate the clients that are in the room. You can list all the `OnlinePlayer` that are subscribed to the room with `roomSession.participants`. If you are dealing with an online object, you can even use `onlinePhysicalObject.BroadcastRPCInRoom(delegate, arguments)`

Here is a few examples from the Meadow engine :

### No parameters
```csharp
public static void BanUser(OnlinePlayer steamUser)
{
    steamUser.InvokeRPC(RPCs.KickToLobby); // We tell the target user to run the RPC on themselves
    if (!OnlineManager.lobby.bannedUsers.list.Contains(steamUser.id))
    {
        OnlineManager.lobby.bannedUsers.list.Add(steamUser.id);
    }
}

[RPCMethod]
public static void KickToLobby(RPCEvent rpc)
{
    RainMeadow.Debug($"{rpc.from} is trying to kick {rpc.to}");
    if (OnlineManager.lobby.owner != rpc.from) return; // Only respond if its the host kicking the player
    if ((RWCustom.Custom.rainWorld.processManager.currentMainLoop is RainWorldGame game && game.manager.upcomingProcess is not null))
    {
        if (RWCustom.Custom.rainWorld.processManager.musicPlayer != null)
        {
            RWCustom.Custom.rainWorld.processManager.musicPlayer.DeathEvent();
        }
        game.ExitGame(asDeath: true, asQuit: true);
    }

    RWCustom.Custom.rainWorld.processManager.RequestMainProcessSwitch(RainMeadow.Ext_ProcessID.LobbySelectMenu);
    BanHammer.ShowBan(RWCustom.Custom.rainWorld.processManager);
    OnlineManager.LeaveLobby();
}
```

###  Multiple parameters 
```csharp
// The params are referencing AbstractPhysicalObjects that have been converted to OnlinePhysicalObjects. 
// You must get the Online component of the APOs by the following extension: abstractPhysicalObject.GetOnlineObject()

// Method #1 for getting an OPO
if (OnlinePhysicalObject.map.TryGetValue(po.abstractPhysicalObject, out var opo))
{
    if (opo.isMine) return;
    // Method #2 for getting an OPO
    var saint = self.abstractCreature.GetOnlineCreature();
    if (saint != null)
    {
        // Don't ascend our friends!
        if (po is Creature c && self.FriendlyFireSafetyCandidate(c)) return;
        opo.owner.InvokeOnceRPC(RPCs.Creature_Die, opo, saint);
    }
    else
    {
        opo.owner.InvokeOnceRPC(RPCs.Creature_Die, opo, null);
    }
    
}


[RPCMethod]
public static void Creature_Die(OnlinePhysicalObject opo, OnlinePhysicalObject saint)
{
    if (!(RWCustom.Custom.rainWorld.processManager.currentMainLoop is RainWorldGame game && game.manager.upcomingProcess is null)) return;

    if (saint != null && (opo.apo as AbstractCreature)?.realizedObject != null && (saint.apo as AbstractCreature)?.realizedCreature != null)
    {
        // Don't kill our friends!
        if ((saint.apo as AbstractCreature).realizedCreature.FriendlyFireSafetyCandidate((opo.apo as AbstractCreature).realizedCreature)) return;
    }

    (opo.apo as AbstractCreature)?.realizedCreature?.Die();
    if (saint != null)
    {
        DeathMessage.PvPRPC(saint.apo.realizedObject as Player, opo.apo.realizedObject as Creature, 1);
    }
}
```
> [!CAUTION]
> Setup your RPC functions defensively and have checks for malformed data. Basically anything could be send there, and transfer errors are always possible.
## RPC Security:
The RPC system also provides security levels you can use. The security levels prevent the client from processing RPCs coming from users who either aren't in the lobby, aren't in the same resource as the object or don't own the object depending on which security level you choose. The security levels to pick from are as follows.

### NoSecurity
No security checks on RPCs, this level is only used for requesting the lobby and shouldn't be used anywhere else.
### InLobby
The RPC can be sent by anyone in the lobby. This is the default security level for all RPCs.
### InResource
The RPC can only be sent by users in the same resource as the object.
### Owner
The RPC can only be sent by the owner of the object.


### Adding Data to the Resource 
In this example, we're adding data to the Lobby resource
```csharp
new Hook(typeof(Lobby).GetMethod("ActivateImpl", BindingFlags.NonPublic | BindingFlags.Instance), (Action<Lobby> orig, Lobby self) =>
  {
   orig(self);
   OnlineManager.lobby.AddData(new MyCoolLobbyData());
  });
```
## Custom Packets

Custom Packets are a third networking structure provided if you need low level access to networking. They're most often used for sending streams of unreliable data (ie VOIP) or having fine control over how data is sent and processed. Mods that use Custom Packets must check the key of any packet coming in and read/process the packets themselves.

To use Custom Packets implement `IUseCustomPackets` and run `CustomManager.Subscribe("yourkey", this)` in the same class to use Custom Packets.
> [!CAUTION]
> We generally discourage the use of Custom Packets unless RPCs and States don't work for your specific use case.