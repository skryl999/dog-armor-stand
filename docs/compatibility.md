# Client and server compatibility

## Supported installations in 0.2.2

The server hosting the world owns each stand. It validates crafting and interactions, saves the armor and decides which items to return. In singleplayer this is the integrated server. On a remote connection the local client must never create a second stand, run a second transaction or grant an item.

| World | Player installation | Owner of stand data |
| --- | --- | --- |
| Fabric singleplayer | Full Fabric mod and Fabric API | Integrated server |
| Fabric multiplayer | Full Fabric mod and Fabric API on server and clients | Remote Fabric server |
| Paper with the plugin | Vanilla client with the server pack, or a compatible client with equivalent resources | Remote Paper server |
| Server without Dog Armor Stand | A local resource pack alone provides no server functionality | No Dog Armor Stand gameplay |

**Vanilla client → modded Fabric server is a future target.** The remote Fabric server must still own the stand. The current mod registers a custom block, item and block entity. A vanilla client cannot interpret those registry entries just by installing models. The server needs a compatible representation for unmodified clients, covering the login and registry phase as well as the recipe result, inventories, placed stands and interactions. Until that exists, install the full mod on both ends or use Paper for vanilla players.

## Connection requirements for a future version

These are design and test requirements. Version 0.2.2 does not add a custom handshake, automatic mode switching or a universal JAR.

1. **Start fresh on every connection.** Invalidate the previous session before login, including local displays, channel state, pack decisions and pending messages. A server address, brand string, loader name or a successful previous visit cannot establish compatibility.
2. **Separate registry compatibility from gameplay.** Handle registry synchronization before relying on play-stage messages. Decide whether the client can join at all. When it cannot, explain the required installation. Do not attempt to remove registered blocks from a running client.
3. **Use explicit capabilities.** On a remote connection, remain passive until a compatible server advertises the channel and confirms the protocol, supported stand representation and resource version. Exchange messages only on supported channels. Support for local rendering and availability of matching assets are separate decisions.
4. **Choose one representation per player.** On Paper, default to server entities and normal resource pack handling. On Fabric, use the native block for compatible players. A future vanilla-compatible view should refer to that same server-side stand. Never render both views or process a click twice. Respect the server's pack policy even if the player already has local resources.
5. **Handle missing or incompatible responses.** A timeout, unsupported protocol or absent channel must not enable local gameplay. Retain ordinary server behavior when the connection is compatible, otherwise fail clearly. A declined or failed pack does not change item ownership. Never accept a client claim as permission to grant an item.
6. **Invalidate stale state.** On disconnect, failed login, kick, server transfer, proxy backend change or return to the title screen, discard session-specific state and ignore late callbacks. Re-evaluate capabilities when the backend changes. On respawn, dimension change, chunk re-entry and resource reload, refresh affected views without duplicating inventory or stand state.

## Acceptance tests before claiming compatibility

- Without restarting the client, travel from singleplayer to Paper with the plugin, a server without it, modded Fabric and back to singleplayer. Repeat on reconnect and after a failed login. Verify the recipe book, creative inventory, display count and item counts each time.
- Join an eligible Fabric server with a vanilla client and a modded client simultaneously. Both must see and interact with the same stored item. Check crafting, dyed and damaged armor, simultaneous clicks, save/reload and support removal. This is a release gate for vanilla-on-Fabric support.
- Exercise missing, delayed and incompatible capability messages, stale replies after reconnect, pack acceptance, refusal, failed downloads, a server requiring its own pack, and an unchanged address pointing to a different backend.
- Test a dedicated server without client rendering classes active. Check singleplayer opened to LAN separately from a remote LAN guest. Test Forge and NeoForge independently if those builds are introduced.
