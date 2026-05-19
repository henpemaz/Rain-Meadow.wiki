```cs
OnlineEntity.Lock(key string, RPCEvent rpc)
```

Locks are used to ensure outdated state does not override current action, preventing race conditions. The Lock is released when the RPC completes.

## Example
```cs
  private bool Creature_Grab(On.Creature.orig_Grab orig, Creature self, PhysicalObject obj, int graspUsed, int chunkGrabbed, Creature.Grasp.Shareability shareability, float dominance, bool overrideEquallyDominant, bool pacifying)`
        {
                // ... bunch of code
                grabbingOnline.Lock("grasp", grabbingOnline.owner.InvokeRPC(CreatureGrabRPC, oc.id, grasp));
        } 
```

```cs
  public override void ReadTo(OnlineEntity onlineEntity)
    {
      if (grabbed.IsLocked("grasp")) continue;
    }

```