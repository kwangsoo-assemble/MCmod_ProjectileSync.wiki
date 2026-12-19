# How it works

## Why projectiles curve

A vanilla 1.21.8 server clamps projectile velocity to ±3.9 blocks/tick per axis.
So fast arrows look like they curve on the client.
They also jump whenever a server position arrives.

## What the mod does

The server plugin [MCplugin_ProjectileSync](https://github.com/kwangsoo-assemble/MCplugin_ProjectileSync) sends the true position and velocity of each projectile.
This mod overwrites the projectile with those values.
The channel is `projectile_sync:motion`.

- Position, velocity and heading are set at once.
- Velocity goes through the same path as the vanilla velocity packet (`lerpMotion`).
- It only receives.
  Server-side hits and trajectories do not change.
- On a server without the plugin it does nothing.
- A payload with another version is skipped whole, with one log line.
  The connection is not dropped.

The mod `0.1.0` pairs with the plugin `0.1.0` (payload version 1).
