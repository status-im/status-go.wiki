# Overview

It is crucial to understand what is **Whisper Notification Service** is designed for:
- to augment Whisper/5 functionality, by allowing clients to subscribe to arbitrary node that has service enabled
- once subscribed, client receives randomly generated symmetric key, which is used to control subscription (say, manage blacklists). Among other things, the key can be used to trigger notification, by-passing any black/white lists
- everywhere possible, Whisper protocol itself was used. For example, discovery mechanism is nothing more but Whisper message exchanges between parties. The same goes for notification sending. The aim was to keep the Service as slim as possible

## High-Level Overview of the process


[![image](https://cloud.githubusercontent.com/assets/188194/24887158/7abde7ee-1e62-11e7-946b-4b9cc8fdb390.png)](https://cloud.githubusercontent.com/assets/188194/24887158/7abde7ee-1e62-11e7-946b-4b9cc8fdb390.png)

The crux here is not discovery, but once discovery of capable wnode happens, and `DeviceA` has a subscription, how to allow `DeviceB` to trigger notifications, all this w/o knowing much of which wnode is used, or details of `DeviceA`. And `ChatID` solves this issue elegantly (the beauty is that it works for both one-on-one and group chats).

**Important Notes:**
- It is important to understand that notification request messages go *along* the normal communication i.e. on `DeviceA` you send, say, encrypted message to `DeviceB` (so, only `DeviceB` can open envelope), at the same time you need to send a broadcast message encrypting it with **publicly known** notification protocol key (the same key used in discovery, see below).
- So, messages are never exposed, but certain information does get exposed


# Discovery

Original workflow for discovery mechanism was introduced in:

[![image](https://cloud.githubusercontent.com/assets/188194/24608168/19317cdc-187e-11e7-995e-2adadc17a91c.png)](https://cloud.githubusercontent.com/assets/188194/24608168/19317cdc-187e-11e7-995e-2adadc17a91c.png)

# Sharing the key

# One-to-One Chats

# Grop Chats