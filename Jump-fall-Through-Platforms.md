Jump/fall through platforms are Rapier colliders that:

1. Have their solver groups (**not** collision groups) set to not resolve the contact with the character entity.
2. Have the `TnuaGhostPlatform` component.

By default, the player character will treat these platforms as thin air. To be able to stand on them, special intervention is required.

# Preparation

The jump/fall through platforms will need to have `TnuaGhostPlatform` and `SolverGroups` configured as mentioned above:

```rust
cmd.insert(SolverGroups {
    // Or pick some other configuration - as long as it excludes the character
    // that needs to jump or fall through this platform.
    memberships: Group::empty(),
    filters: Group::empty(),
});
cmd.insert(TnuaGhostPlatform);
```

The character entity needs, in addition to its `TnuaProximitySensor`, to also have `TnuaGhostSensor`. This sensor will contain a list of all the ghost sensor 

# Just jump-through