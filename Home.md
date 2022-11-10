# Mesh Wiki

## About Mesh
Mesh is a library that allows you to 'mesh' together a series of tasks, whilst switching thread contexts. It closely resembles the CompletableFuture class, except with the ability to switch between sync (main server thread) and async thread contexts, add delays between tasks, and it's bound to the BukkitScheduler.

More plainly put, it's an abstraction of the CompletableFuture class/workflow for Spigot/Bukkit.

This library was partly inspired by the 'Promise' API in [Lucko's Helper](https://github.com/lucko/helper) and [Aikar's TaskChain library](https://github.com/aikar/TaskChain). 

***

## FAQ
* <details> <summary><b>Why not just use the CompletableFuture class?</b> </summary>The CompletableFuture class isn't bound to Bukkit or Minecraft's main thread, so it's rather weird when it comes to performing synchronous tasks, the sync versions of the methods are still done asynchronously (not on the main MC server thread).<br/><br/>Mesh fixes this issue as it's all bound to the BukkitScheduler under the hood, plus, I've tried to make it a (somewhat) seamless transition from using the CompletableFuture class.</details>
* <details> <summary><b>Why use this over TaskChain or the BukkitScheduler?</b></summary>The BukkitScheduler is quite messy and weird when switching thread contexts, and such.<br/><br/>TaskChain is a designed as a task management pipeline, whereas Mesh is really an abstraction of the CompletableFuture class/workflow for Spigot</details>
* <details> <summary><b>Why is it called Mesh?</b></summary>It sounds cool and represents what this library does.</details>
* <details> <summary><b>Where do I get support?</b></summary>You can create an issue on the GitHub page, and my Discord DMS are open (if you need to contact me quickly).</details>
* <details> <summary><b>Can I use Mesh in a commercial project</b></summary>TLDR; Yes, Mesh is licensed under the MIT license. I would recommend reading the full license for more information.</details>
<br/>

_Have other questions? Create an issue on GitHub or DM me on Discord._
