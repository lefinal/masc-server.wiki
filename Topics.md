# Topics

# Device management

## `lefinal/masc/devices/report`

- Every device is required to subscribe to this topic in order to report its presence. The server might request a
  report of each device over this topic for example after a restart.
  

Payload:

```json
{}
```

## `lefinal/masc/devices/online`

- When a device goes online, it should announce its presence over this topic.
- **Warning**: Make sure, that the fixed device id is randomly chosen as it is used in order to identify the device!

Payload:
```json
{
  "device_id": "<fixed-device-id>",
  "device_type": "<type>"  
} 
```

## `lefinal/masc/devices/offline`

- When a device goes offline, it should report that over this topic.
- Tip: Use a LWT for making sure, that a message is sent.

Payload:

```json
{
    "device_id": "<fixed-device-id>"
}
```

## `lefinal/masc/devices/online/detailed`

- When a device goes online, it announces its presence over the normal `online` topic. The server however has additional information available regarding the device based on its id like naming for example. This information is published to this topic.

Payload:

```json
{
    "device_id": "<fixed-device-id>",
    "device_type": "<type>",
    "name": "<human-readable-name>"
}
```



# Logs

