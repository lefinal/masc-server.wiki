# Device Manager

The device manager sets up and manages devices. This also includes accepting new ones.

## Retrieving devices

Devices can be retrieved by sending a message with type `get-devices`. You will then receive a `device-list` message
with the following content:

```json
{
  "devices": [
    {
      "id": "the-device-id",
      "name": "My device name.",
      "is_connected": true,
      "roles": [
        "roles"
      ]
    }
  ]
}
```

## Accepting new devices

New devices can be accepted by sending a `welcome-device` message with the content:

```json
{
  "name": "The assigned device name."
}
```