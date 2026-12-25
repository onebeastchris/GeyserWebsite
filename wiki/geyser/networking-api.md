---
title: Geyser Networking API
description: >-
  Geyser extensions can exchange plugin messages with the Java server, and
  listen for, change, cancel and send Bedrock and Java packets.
---

:::warning Experimental API
The Networking API was introduced with Geyser API **2.13.0** and is currently marked `@ApiStatus.Experimental`. This means that the API may change or be rewritten in parts in a future version without prior deprecation.
If you have feedback on this API, encounter issues, or wish to request further features, please reach out to us!
:::

:::info
This API can only be used by [Geyser extensions](/wiki/geyser/extensions).
:::

Geyser translates packets between the Bedrock client and the Java server. With this API, Geyser extensions can take part in that: they can exchange plugin messages with a plugin or mod on the Java server, and listen for, change, cancel or send
packets on both sides of Geyser.

## Prerequisites: Vocabulary {/* #vocabulary */}

- **Channel**: Identifies what you want to send or receive. There are three types:
    - `NetworkChannel`: A [plugin message](#plugin-messages) channel, such as `myextension:shake`
    - `PacketChannel`: A Bedrock or Java [packet](#packets), identified by its class
    - `RawPacketChannel`: A Bedrock or Java packet, identified by its [ID](#raw-packets)
- **Message**: What is sent over a channel. For plugin messages and raw packets, you write a class that can read and write it.
- **Direction**: `CLIENTBOUND` is towards the Bedrock player, `SERVERBOUND` is towards the Java server.
- **Handler**: Your code that is called for each message on a channel.

## Registering handlers {/* #registering-handlers */}

Handlers are registered for each player, using the `SessionDefineNetworkChannelsEvent`:

```java
private final PacketChannel<AnimatePacket> animateChannel = PacketChannel.bedrock(this, AnimatePacket.class);

@Subscribe
public void onDefineChannels(SessionDefineNetworkChannelsEvent event) {
    if (event.state() != SessionDefineNetworkChannelsEvent.State.LOGGED_IN) {
        return;
    }

    event.define(this.animateChannel)
            .clientbound(message -> {
                AnimatePacket packet = message.packet();
                logger().info("Entity " + packet.getRuntimeEntityId() + " plays " + packet.getAction());
                return MessageHandler.State.UNHANDLED;
            })
            .register();
}
```

This example logs the animations of other players and entities, such as swinging an arm. Use `clientbound`, `serverbound`, or `bidirectional` to choose which direction to handle.

Do note:
- The event fires multiple times while a player connects. Check the `state()`, as your handlers would otherwise be registered more than once. `LOGGED_IN` is the right one unless you need packets from before that
- Handlers run on the thread that the packet passes through, so they must not block
- If a packet handler throws an exception, the player can be disconnected

The value that a handler returns decides what happens to the message:

| Return value              | Description                                                                 |
|---------------------------|-----------------------------------------------------------------------------|
| `State.UNHANDLED`         | The message continues unchanged                                             |
| `State.MODIFIED`          | The message continues with the changes you made to it                       |
| `message.replace(packet)` | A different packet continues instead. Only available for a `PacketChannel`  |
| `State.HANDLED`           | The message is cancelled. Later handlers and the receiver do not get it     |

## Plugin messages {/* #plugin-messages */}

Plugin messages allow extensions to talk to a plugin or mod on the Java server. First, create a class for your message. The order and types of the values must match on both sides:

```java
public record ShakeMessage(float intensity, float duration) implements Message.Simple {

    public ShakeMessage(MessageBuffer buffer) {
        this(buffer.read(DataType.FLOAT), buffer.read(DataType.FLOAT));
    }

    @Override
    public void encode(MessageBuffer buffer) {
        buffer.write(DataType.FLOAT, this.intensity);
        buffer.write(DataType.FLOAT, this.duration);
    }
}
```

### Receiving messages from the server {/* #receiving-messages */}

Next, create a channel, and register a handler for it in the `SessionDefineNetworkChannelsEvent`. This example shakes the player's camera when the server asks for it:

```java
private final NetworkChannel shakeChannel = NetworkChannel.of(this, "shake", ShakeMessage.class);

event.define(this.shakeChannel, ShakeMessage::new)
        .clientbound(message -> {
            event.connection().camera().shakeCamera(message.intensity(), message.duration(), CameraShake.POSITIONAL);
            return MessageHandler.State.HANDLED;
        })
        .register();
```

The channel is named after the ID of your extension, here `myextension:shake`. To use another namespace, use `NetworkChannel.of("namespace", "shake", ShakeMessage.class)`.

A Paper plugin can then send the message like this:

```java
@Override
public void onEnable() {
    getServer().getMessenger().registerOutgoingPluginChannel(this, "myextension:shake");
}

public void shake(Player player, float intensity, float duration) {
    ByteArrayDataOutput out = ByteStreams.newDataOutput();
    out.writeFloat(intensity);
    out.writeFloat(duration);
    player.sendPluginMessage(this, "myextension:shake", out.toByteArray());
}
```

:::info
Geyser tells the server about your channels when the player enters the world. Paper does not send messages to a player before that. To send one as soon as possible, listen to the `PlayerRegisterChannelEvent` instead of the `PlayerJoinEvent`.
:::

### Sending messages to the server {/* #sending-messages */}

Messages are sent with `GeyserConnection#network()`. This example tells the server whether a player uses a touchscreen, with a `TouchMessage` that contains one boolean:

```java
private final NetworkChannel touchChannel = NetworkChannel.of(this, "touch", TouchMessage.class);

@Subscribe
public void onSessionJoin(SessionJoinEvent event) {
    boolean touch = event.connection().inputMode() == InputMode.TOUCH;
    event.connection().network().send(this.touchChannel, new TouchMessage(touch), MessageDirection.SERVERBOUND);
}
```

:::caution
The channel must also be registered in the `SessionDefineNetworkChannelsEvent` with at least one handler, even if you only send messages. See the [full example](#full-example).
:::

A Paper plugin can receive the message like this:

```java
@Override
public void onEnable() {
    getServer().getMessenger().registerIncomingPluginChannel(this, "myextension:touch", (channel, player, bytes) -> {
        boolean touch = ByteStreams.newDataInput(bytes).readBoolean();
        getLogger().info(player.getName() + " uses a touchscreen: " + touch);
    });
}
```

### Data types {/* #data-types */}

All constants live in `DataType`. The right column shows how to read the value in a mod on the Java server, using Minecraft's `FriendlyByteBuf`.

| Constant            | Value Type | `FriendlyByteBuf` method                      |
|---------------------|------------|-----------------------------------------------|
| `BOOLEAN`           | `Boolean`  | `readBoolean`                                 |
| `BYTE`              | `Byte`     | `readByte`                                    |
| `SHORT`             | `Short`    | `readShort`                                   |
| `INT`               | `Integer`  | `readInt`                                     |
| `LONG`              | `Long`     | `readLong`                                    |
| `FLOAT`             | `Float`    | `readFloat`                                   |
| `DOUBLE`            | `Double`   | `readDouble`                                  |
| `UNSIGNED_VAR_INT`  | `Integer`  | `readVarInt`                                  |
| `UNSIGNED_VAR_LONG` | `Long`     | `readVarLong`                                 |
| `VAR_INT`           | `Integer`  | None, this is the signed format Bedrock uses  |
| `VAR_LONG`          | `Long`     | None, this is the signed format Bedrock uses  |
| `STRING`            | `String`   | `readUtf`                                     |
| `UUID`              | `UUID`     | `readUUID`                                    |

Further, `DataType.optional(type)` and `DataType.list(type)` wrap another type, and `DataType.of(reader, writer)` creates your own.

:::info
In a plugin, `ByteStreams` or a `DataInputStream` can read all of the fixed-size types. A `STRING` cannot be read with `readUTF`, as its length is written differently.
:::

## Packets {/* #packets */}

A `PacketChannel` uses the packet classes of the libraries that Geyser uses: [Cloudburst Protocol](https://github.com/CloudburstMC/Protocol) for Bedrock packets, and [MCProtocolLib](https://github.com/GeyserMC/MCProtocolLib) for Java packets. Add the one you need as a `compileOnly` dependency,
in the version listed in [Geyser's `libs.versions.toml`](https://github.com/GeyserMC/Geyser/blob/master/gradle/libs.versions.toml).

:::caution
These libraries are not part of the Geyser API. Packets can change with any Minecraft or Geyser update.

Further, some platforms relocate libraries, which means that extensions cannot use them there:
- Fabric: Cloudburst Protocol. Use a [`RawPacketChannel`](#raw-packets) for Bedrock packets instead
- Spigot/Paper, BungeeCord and ViaProxy: Adventure. This affects methods of packets that use a `Component`
- Spigot/Paper, Velocity and ViaProxy: Fastutil. This affects methods of packets that use its collections
:::

### Changing packets {/* #changing-packets */}

Bedrock packets can be modified directly. Return `State.MODIFIED` afterwards:

```java
private final PacketChannel<ToastRequestPacket> toastChannel = PacketChannel.bedrock(this, ToastRequestPacket.class);

event.define(this.toastChannel)
        .clientbound(message -> {
            ToastRequestPacket packet = message.packet();
            packet.setTitle("[Server] " + packet.getTitle());
            return MessageHandler.State.MODIFIED;
        })
        .register();
```

Java packets are immutable, and need to be replaced instead. This example runs `/lobby` when a player uses `/hub`:

```java
private final PacketChannel<ServerboundChatCommandSignedPacket> commandChannel = PacketChannel.java(this, ServerboundChatCommandSignedPacket.class);

event.define(this.commandChannel)
        .serverbound(message -> {
            ServerboundChatCommandSignedPacket packet = message.packet();
            if (!packet.getCommand().equals("hub")) {
                return MessageHandler.State.UNHANDLED;
            }
            return message.replace(packet.withCommand("lobby"));
        })
        .register();
```

### Sending packets {/* #sending-packets */}

Packets are sent the same way as plugin messages, but do not need a registered handler:

```java
ToastRequestPacket packet = new ToastRequestPacket();
packet.setTitle("Welcome");
packet.setContent("Have fun!");

connection.network().send(this.toastChannel, Message.Packet.of(packet), MessageDirection.CLIENTBOUND);
```

Bedrock packets are usually sent `CLIENTBOUND`, and Java packets `SERVERBOUND`. In the other direction, Geyser handles the packet as if it had received it from the client or the server.

:::info
Packets that you send also go through the handlers for them, including your own. The exceptions are Java packets and raw Bedrock packets that are sent `CLIENTBOUND`. If you send a packet from a handler for the same packet, ensure that this does not repeat endlessly.
:::

### Raw packets {/* #raw-packets */}

A `RawPacketChannel` identifies a packet by its ID, and uses your own message class to read and write it. This does not need another dependency, and works on all platforms. However, the ID and format must be correct for every Bedrock version that Geyser supports.

This example modifies the time packet, which has the ID 10, to always show noon:

```java
public class TimeMessage implements Message.Packet {
    public int time;

    public TimeMessage(MessageBuffer buffer) {
        this.time = buffer.read(DataType.VAR_INT);
    }

    @Override
    public void encode(MessageBuffer buffer) {
        buffer.write(DataType.VAR_INT, this.time);
    }
}
```

```java
private final RawPacketChannel timeChannel = RawPacketChannel.bedrock(this, 10, TimeMessage.class);

event.define(this.timeChannel, TimeMessage::new)
        .clientbound(message -> {
            message.time = 6000;
            return MessageHandler.State.MODIFIED;
        })
        .register();
```

For Java packets, the ID also depends on the state of the connection: `RawPacketChannel.java(this, ProtocolState.GAME, id, MyMessage.class)`.

## Handler order {/* #handler-order */}

Multiple handlers for the same channel, including those of other extensions, are called by their priority. A handler can also be placed before or after others:

```java
event.define(this.commandChannel)
        .pipeline(pipeline -> pipeline
                .tag("aliases")
                .before("otherextension:*"))
        .serverbound(MessagePriority.EARLY, message -> MessageHandler.State.UNHANDLED)
        .register();
```

- `tag`: Names your handler, so that others can refer to it. Here, that is `myextension:aliases`
- `before` / `after`: The name of another handler, or `extensionid:*` for all handlers of an extension. The priority is used if there is no such handler

:::info
This only applies to handlers for the same packet class or ID. For example, a handler for `BedrockPacket`, which receives all Bedrock packets, cannot be ordered relative to one for `AnimatePacket`.
:::

## Full Example {/* #full-example */}

<details>
<summary>Expand for a full extension example</summary>

```java
public class MyExtension implements Extension {
    // Create the channels
    private final NetworkChannel shakeChannel = NetworkChannel.of(this, "shake", ShakeMessage.class);
    private final NetworkChannel touchChannel = NetworkChannel.of(this, "touch", TouchMessage.class);
    private final PacketChannel<ServerboundChatCommandSignedPacket> commandChannel = PacketChannel.java(this, ServerboundChatCommandSignedPacket.class);

    // Register the handlers
    @Subscribe
    public void onDefineChannels(SessionDefineNetworkChannelsEvent event) {
        if (event.state() != SessionDefineNetworkChannelsEvent.State.LOGGED_IN) {
            return;
        }

        // Shake the camera when the server asks for it
        event.define(this.shakeChannel, ShakeMessage::new)
                .clientbound(message -> {
                    event.connection().camera().shakeCamera(message.intensity(), message.duration(), CameraShake.POSITIONAL);
                    return MessageHandler.State.HANDLED;
                })
                .register();

        // We only send messages on this channel, but it still needs a handler
        event.define(this.touchChannel, TouchMessage::new)
                .clientbound(message -> MessageHandler.State.HANDLED)
                .register();

        // Run /lobby when the player uses /hub
        event.define(this.commandChannel)
                .serverbound(message -> {
                    ServerboundChatCommandSignedPacket packet = message.packet();
                    if (!packet.getCommand().equals("hub")) {
                        return MessageHandler.State.UNHANDLED;
                    }
                    return message.replace(packet.withCommand("lobby"));
                })
                .register();
    }

    // Tell the server whether the player uses a touchscreen
    @Subscribe
    public void onSessionJoin(SessionJoinEvent event) {
        boolean touch = event.connection().inputMode() == InputMode.TOUCH;
        event.connection().network().send(this.touchChannel, new TouchMessage(touch), MessageDirection.SERVERBOUND);
    }

    public record ShakeMessage(float intensity, float duration) implements Message.Simple {

        public ShakeMessage(MessageBuffer buffer) {
            this(buffer.read(DataType.FLOAT), buffer.read(DataType.FLOAT));
        }

        @Override
        public void encode(MessageBuffer buffer) {
            buffer.write(DataType.FLOAT, this.intensity);
            buffer.write(DataType.FLOAT, this.duration);
        }
    }

    public record TouchMessage(boolean touch) implements Message.Simple {

        public TouchMessage(MessageBuffer buffer) {
            this(buffer.read(DataType.BOOLEAN));
        }

        @Override
        public void encode(MessageBuffer buffer) {
            buffer.write(DataType.BOOLEAN, this.touch);
        }
    }
}
```
</details>
