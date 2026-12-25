---
title: Networking API
description: >-
  Geyser extensions can exchange plugin messages with the Java server, and
  listen for, change, cancel and send Bedrock and Java packets.
---

:::warning Experimental API
The Networking API was introduced with Geyser API **2.13.0** and is currently marked `@ApiStatus.Experimental`. This means that the API may change or be rewritten in parts in a future version without prior deprecation.
:::

With the Networking API, [extensions](/wiki/geyser/extensions) can exchange plugin messages with the Java server, and listen for, change, cancel and send packets. All of this happens over channels:

| Channel | Use it for |
|---|---|
| `NetworkChannel` | [Plugin messages](#plugin-messages), to talk to a plugin or mod on the Java server |
| `PacketChannel` | [Bedrock or Java packets](#packets), using the packet classes of the libraries that Geyser uses |
| `RawPacketChannel` | [Bedrock or Java packets by their ID](#raw-packets), which you read and write yourself |

## Registering handlers {/* #registering-handlers */}

Create your channels once, and register handlers for them in the `SessionDefineNetworkChannelsEvent`. This example logs when another player swings their arm:

```java title="ExampleExtension.java"
public class ExampleExtension implements Extension {
    private final PacketChannel<AnimatePacket> animateChannel = PacketChannel.bedrock(this, AnimatePacket.class);

    @Subscribe
    public void onDefineChannels(SessionDefineNetworkChannelsEvent event) {
        if (event.state() != SessionDefineNetworkChannelsEvent.State.LOGGED_IN) {
            return;
        }

        event.define(this.animateChannel)
                .clientbound(message -> {
                    AnimatePacket packet = message.packet();
                    if (packet.getAction() == AnimatePacket.Action.SWING_ARM) {
                        logger().info("Entity " + packet.getRuntimeEntityId() + " swung their arm");
                    }
                    return MessageHandler.State.UNHANDLED;
                })
                .register();
    }
}
```

The event is called several times for each player that connects. Always check its `state()`, or your handlers are registered more than once. Use `LOGGED_IN` unless you need to see packets from before that.

`clientbound` handlers get what is sent towards the Bedrock player, `serverbound` handlers what is sent towards the Java server. To handle both in one place, use `bidirectional((message, direction) -> ...)`.

What a handler returns decides how it goes on:

| Return value | Effect |
|---|---|
| `State.UNHANDLED` | The message continues as it is |
| `State.MODIFIED` | The message continues with the changes that you made to it |
| `message.replace(packet)` | Another packet continues instead. Only for a `PacketChannel` |
| `State.HANDLED` | The message stops here: neither later handlers nor the receiver get it |

:::caution
Handlers run on the thread that the packet passes through, so they must not block. If a handler for packets from the Bedrock client throws an exception, that player is disconnected.
:::

## Plugin messages {/* #plugin-messages */}

A message is a class that can read and write itself. The order and types have to match those on the other side.

### Receiving messages from the server {/* #receiving-messages */}

In this example, a Paper plugin shakes the camera of Bedrock players. The extension reads the message and handles it:

```java title="ShakeMessage.java"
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

```java title="ExampleExtension.java"
private final NetworkChannel shakeChannel = NetworkChannel.of(this, "shake", ShakeMessage.class);

@Subscribe
public void onDefineChannels(SessionDefineNetworkChannelsEvent event) {
    if (event.state() != SessionDefineNetworkChannelsEvent.State.LOGGED_IN) {
        return;
    }

    event.define(this.shakeChannel, ShakeMessage::new)
            .clientbound(message -> {
                event.connection().camera().shakeCamera(message.intensity(), message.duration(), CameraShake.POSITIONAL);
                return MessageHandler.State.HANDLED;
            })
            .register();
}
```

The name of the channel starts with the ID of your extension, here `exampleid`:

```java title="ExamplePlugin.java"
@Override
public void onEnable() {
    getServer().getMessenger().registerOutgoingPluginChannel(this, "exampleid:shake");
}

public void shake(Player player, float intensity, float duration) {
    ByteArrayDataOutput out = ByteStreams.newDataOutput();
    out.writeFloat(intensity);
    out.writeFloat(duration);
    player.sendPluginMessage(this, "exampleid:shake", out.toByteArray());
}
```

:::info
Geyser tells the server about your channels when the player enters the world. Paper drops messages that are sent before that, so in a join listener, wait for the `PlayerRegisterChannelEvent` instead.
:::

To use a channel that doesn't belong to your extension, use `NetworkChannel.of("namespace", "channel", ShakeMessage.class)`.

### Sending messages to the server {/* #sending-messages */}

Here, the extension tells a Paper plugin whether the player uses a touchscreen. A channel needs a handler before you can send over it, even if you don't expect any messages:

```java title="TouchMessage.java"
public record TouchMessage(boolean touch) implements Message.Simple {

    public TouchMessage(MessageBuffer buffer) {
        this(buffer.read(DataType.BOOLEAN));
    }

    @Override
    public void encode(MessageBuffer buffer) {
        buffer.write(DataType.BOOLEAN, this.touch);
    }
}
```

```java title="ExampleExtension.java"
private final NetworkChannel touchChannel = NetworkChannel.of(this, "touch", TouchMessage.class);

@Subscribe
public void onDefineChannels(SessionDefineNetworkChannelsEvent event) {
    if (event.state() != SessionDefineNetworkChannelsEvent.State.LOGGED_IN) {
        return;
    }

    event.define(this.touchChannel, TouchMessage::new)
            .clientbound(message -> MessageHandler.State.HANDLED)
            .register();
}

@Subscribe
public void onSessionJoin(SessionJoinEvent event) {
    boolean touch = event.connection().inputMode() == InputMode.TOUCH;
    event.connection().network().send(this.touchChannel, new TouchMessage(touch), MessageDirection.SERVERBOUND);
}
```

```java title="ExamplePlugin.java"
@Override
public void onEnable() {
    getServer().getMessenger().registerIncomingPluginChannel(this, "exampleid:touch", (channel, player, bytes) -> {
        boolean touch = ByteStreams.newDataInput(bytes).readBoolean();
        getLogger().info(player.getName() + " uses a touchscreen: " + touch);
    });
}
```

### Data types {/* #data-types */}

`DataType` has numbers, booleans, strings and UUIDs, `DataType.optional` and `DataType.list` to wrap another type, and `DataType.of` for your own types.

Numbers and booleans are written like Java's `DataOutputStream` does. A `STRING` isn't: its length is written as a VarInt, like in Minecraft's own packets. Mods can read it with `FriendlyByteBuf#readUtf`.

## Packets {/* #packets */}

A `PacketChannel` uses the packet classes of [Cloudburst Protocol](https://github.com/CloudburstMC/Protocol) for Bedrock, and [MCProtocolLib](https://github.com/GeyserMC/MCProtocolLib) for Java. Add the one you need as a `compileOnly` dependency, in the version that [Geyser uses](https://github.com/GeyserMC/Geyser/blob/master/gradle/libs.versions.toml).

:::caution
These libraries are not a part of Geyser's API: packets can change with any Minecraft or Geyser update. Some platforms also ship them differently:
- On Fabric, Cloudburst Protocol is relocated. Use a [`RawPacketChannel`](#raw-packets) for Bedrock packets there.
- Adventure is relocated on Spigot/Paper, BungeeCord and ViaProxy, and Fastutil on Spigot/Paper, Velocity and ViaProxy. Methods of packets that use them, such as those with a `Component`, fail there.
:::

### Changing packets {/* #changing-packets */}

Bedrock packets can be changed directly:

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

Java packets are immutable, so they are replaced. This runs `/lobby` when the player uses `/hub`:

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

Unlike for plugin messages, no handler is needed to send a packet:

```java
ToastRequestPacket packet = new ToastRequestPacket();
packet.setTitle("Welcome");
packet.setContent("Have fun!");

connection.network().send(this.toastChannel, Message.Packet.of(packet), MessageDirection.CLIENTBOUND);
```

| | `CLIENTBOUND` | `SERVERBOUND` |
|---|---|---|
| Bedrock packet | Sent to the Bedrock client | Handled by Geyser as if the client had sent it |
| Java packet | Handled by Geyser as if the server had sent it | Sent to the Java server |

:::info
Packets that you send go through the handlers as well, including your own. The only exceptions are Java packets that are sent `CLIENTBOUND`. If you send a packet from a handler for the same packet, make sure that it doesn't trigger itself over and over again.
:::

### Raw packets {/* #raw-packets */}

A `RawPacketChannel` gets a packet by its ID, and you read and write its content like that of a plugin message. This works on all platforms without another dependency, but the ID and structure have to match every Bedrock version that Geyser supports.

This example keeps the time at noon, by changing the time packet with the ID 10:

```java title="TimeMessage.java"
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

Sending works with `connection.network().send(this.timeChannel, message, MessageDirection.CLIENTBOUND)`.

The IDs of Java packets depend on the state of the connection, so Java channels need it too: `RawPacketChannel.java(this, ProtocolState.GAME, id, MyMessage.class)`.

## Handler order {/* #handler-order */}

If there are several handlers for the same channel, also from different extensions, they run by priority. You can also place yours before or after others:

```java
event.define(this.commandChannel)
        .pipeline(pipeline -> pipeline
                .tag("aliases")
                .before("otherextension:*"))
        .serverbound(MessagePriority.EARLY, message -> MessageHandler.State.UNHANDLED)
        .register();
```

- `tag` names your handler, so that others can refer to it, here as `exampleid:aliases`.
- `before` and `after` take the name of a handler, or `extensionid:*` for all handlers of an extension. If there is no such handler, the priority is used.

This only works between handlers for the same packet class or ID. A handler for `BedrockPacket`, which gets all Bedrock packets, can't be ordered against one for `AnimatePacket`.
