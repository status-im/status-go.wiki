# Overview

It is crucial to understand what is **Whisper Notification Service** is designed for:
- to augment Whisper/5 functionality, by allowing clients to subscribe to arbitrary node that has service enabled
- once subscribed, client receives randomly generated symmetric key, which is used to control subscription (say, manage blacklists). Among other things, the key can be used to trigger notification, by-passing any black/white lists
- everywhere possible, Whisper protocol itself was used. For example, discovery mechanism is nothing more but Whisper message exchanges between parties. The same goes for notification sending. The aim was to keep the Service as slim as possible

## High-Level Overview of the process

[![image](https://cloud.githubusercontent.com/assets/188194/24886889/a0dabaf8-1e60-11e7-8efe-6eb7dff363bd.png)](https://cloud.githubusercontent.com/assets/188194/24886889/a0dabaf8-1e60-11e7-8efe-6eb7dff363bd.png)





# Discovery

Original workflow for discovery mechanism was introduced in:

[![image](https://cloud.githubusercontent.com/assets/188194/24608168/19317cdc-187e-11e7-995e-2adadc17a91c.png)](https://cloud.githubusercontent.com/assets/188194/24608168/19317cdc-187e-11e7-995e-2adadc17a91c.png)

# Sharing the key

# One-to-One Chats

# Grop Chats