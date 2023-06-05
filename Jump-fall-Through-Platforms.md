Jump/fall through platforms are Rapier colliders that:

1. Have their solver groups (**not** collision groups) set to not resolve the contact with the player entity.
2. Have the `TnuaGhostPlatform` component.

By default, the player character will treat these platforms as thin air. To be able to stand on them, special intervention is required.