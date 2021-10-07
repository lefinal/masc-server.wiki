# Connecting

How to connect to MASC.

## Brand-new client

So you are a new client who has never made any contact with the server? Well, simply say "Hello!":

```json
{
  "message_type": "hello",
  "roles": [
    "your",
    "roles",
    "here"
  ]
}
```

This is the only message which does not need to include the `device_id` field. But you already need to provide roles
that you are able to satisfy (or think that you are). Currently, the following roles are supported:

- `device-manager`: Sets up and manages devices.
- `game-master`: Sets up and controls matches.
- `team-base`: Allows managing a team. Mostly used for devices that are located in team bases. Also used in-game.
- `team-base-spectator`: Receives status information for team bases. Allows no interaction.
- `global-spectator`: Receives global status information. Allows no interaction.

After you have said hello, someone with the `device-manager` role will get asked for assigning a name to you. Then you
will receive your brand-new identity, namely the device id. You need to remember it as this is your new passport. The
received message will look like the following and will have the following structure from now on:

```json
{
  "message_type": "welcome",
  "device_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "content": {
    "name": "Your assigned name."
  }
}
```

The `device_id` contains the ID as UUID.

## Already known client

Greet the server as mentioned in the previous message but set the `device_id` field:

```json
{
  "message_type": "hello",
  "device_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "roles": [
    "your",
    "roles",
    "here"
  ]
}
```

This is it. Welcome home!

But beware of saying hello with an unknown device id. This will make you receive:

```json
{
  "message_type": "go-away"
}
```

## Role assignment

When the server decides to use you for a role, it will send you the following message:

```json
{
  "message_type": "you-are-in",
  "device_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "actor_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "content": {
    "actor_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "role": "the-role"
  }
}
```

The already included `actor_id` now must be set with every request being made regarding this role you were chosen for.

## Losing your job

Yeah, sad life, you got fired. Indicated by the following message:

```json
{
  "message_type": "fired",
  "device_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "actor_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```