# Mesh Wiki

### About Mesh
Mesh is a library that allows you to 'mesh' together a series of tasks, whilst switching thread contexts. It closely resembles the CompletableFuture class, except with the ability to switch between sync (main server thread) and async thread contexts, add delays between tasks, and it's bound to the BukkitScheduler.

This library was partly inspired by the 'Promise' API in [Lucko's Helper](https://github.com/lucko/helper) and [Aikar's TaskChain library](https://github.com/aikar/TaskChain). 