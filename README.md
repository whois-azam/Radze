# Radze Project

An early-stage project exploring network traffic privacy using controlled cover traffic, with the idea of being able to see and have more control over what's going out through your network
The idea is to build a local tool that works alongside regular network activity on a user-selected interface and adds configurable synthetic traffic. Packet sizes, timing and overall traffic volume will be adjustable within random limits. Mainly want to explore whether adding this kind of traffic can make traffic analysis and correlation attacks harder and where its actual limits are

(Any experiments will be user-controlled and limited to networks and machines I own or have permission to test on)*

## Planned direction

Planning to build the core engine, timing and traffic logic mainly in Rust, with C++ for low-level networking parts wherever it makes sense. These are the planned languages for now, might explore other options along the way as development moves forward

## Status

Initial setup, implementation has not started yet. Nothing here handles packet generation, network interface integration or traffic obfuscation at the moment

Will be trying to get things moving as soon as possible, stay tuned
