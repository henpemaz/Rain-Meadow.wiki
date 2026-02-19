Most of the time, you will want to attach a State to your entity. But what if you have a State that extends Meadow's functionality of the State?

Let's used the RealizedOverseerState as an example:

```csharp
public delegate RealizedCreatureState orig_GetRealizedState(
        AbstractCreatureState self,
        OnlineCreature onlineEntity
    );

new Hook(
  typeof(AbstractCreatureState).GetMethod(
  "GetRealizedState",
  BindingFlags.Instance | BindingFlags.Public | BindingFlags.NonPublic
  ),
  new Func<
    orig_GetRealizedState,
    AbstractCreatureState,
    OnlineCreature,
    RealizedCreatureState
    >(GetRealizedState_Hook)
  );

public static RealizedCreatureState GetRealizedState_Hook(
    orig_GetRealizedState orig,
    AbstractCreatureState self,
    OnlineCreature onlineCreature
  )
    {
        if (
            onlineCreature is OnlineCreature oc 
            && oc.abstractCreature.creatureTemplate.type == CreatureTemplate.Type.Overseer
        )
        {
            return new OverrideOverseerData(oc);
        }

        return orig(self, onlineCreature);
    }

```

And here's a simple example for the OverrideOverseerData state:

```csharp
    public class OnlineOverseerData : RealizedOverseerState // inherit from base
    {
        [OnlineField]
        public int newIntegerToSync;

        public OnlineOverseerData() { }

        public OnlineOverseerData(OnlineCreature entity)
            : base(entity)
        {
            if (entity.realizedCreature is Overseer overseer)
            {
               this.newIntegerToSync = overseer.someIntegerToSyncFrom;
            }
        }

        public override void ReadTo(OnlineEntity onlineEntity)
        {
            base.ReadTo(onlineEntity);

            if ((onlineEntity as OnlineCreature)?.realizedCreature is Overseer overseer)
            {
                overseer.someIntegerToSyncFrom = this.newIntegerToSync
            }
        }
    }
```