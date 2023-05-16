# Full Permissions List

<br>

| Permission                           | Description                                          | Default |
|--------------------------------------|------------------------------------------------------|---------|
| pearlclaim.create                    | Create claims                                        | op      |
| pearlclaim.use                       | Use /claim command                                   | op      |
| pearlclaim.linkstorage               | Link a claim's storage with /claim linkstorage       | op      |
| pearlclaim.modify.members            | Modify members of your claim                         | op      |
| pearlclaim.modify.roles              | Modify roles of your claim                           | op      |
| pearlclaim.flags                     | Use the flags feature                                | op      |
| pearlcalim.flag.*                    | Use all the flags                                    | op      |
| pearlclaim.storage                   | Access your claim's storages                         | op      |
| pearlclaim.flag.pvp                  | Permission to manipulate the flag PVP                | op      |
| pearlclaim.flag.hostile_spawning     | Permission to manipulate the flag HOSTILE_SPAWNING   | op      |
| pearlclaim.flag.peaceful_spawning    | Permission to manipulate the flag PEACEFUL_SPAWNING  | op      |
| pearlclaim.flag.crop_growth          | Permission to manipulate the flag CROP_GROWTH        | op      |
| pearlclaim.flag.interact             | Permission to manipulate the flag INTERACT           | op      |
| pearlclaim.flag.containers           | Permission to manipulate the flag CONTAINERS         | op      |
| pearlclaim.flag.explosions           | Permission to manipulate the flag EXPLOSIONS         | op      |
| pearlclaim.flag.entity_interact      | Permission to manipulate the flag ENTITY_INTERACT    | op      |
| pearlclaim.flag.water_flow           | Permission to manipulate the flag WATER_FLOW         | op      |
| pearlclaim.flag.lava_flow            | Permission to manipulate the flag LAVA_FLOW          | op      |
| pearlclaim.flag.player_fly           | Permission to manipulate the flag PLAYER_FLY         | op      |
| pearlclaim.flag.set_home             | Permission to manipulate the flag SET_HOME           | op      |
| pearlclaim.flag.fire_spread          | Permission to manipulate the flag FIRE_SPREAD        | op      |
| pearlclaim.flag.pve                  | Permission to manipulate the flag PVE                | op      |
| pearlclaim.flag.*                    | Permission to manipulate every flag                  | op      |
| pearlclaim.admin                     | Permission to override and manipulate every claim    | op      |
| pearlclaim.role.edit                 | Permission to modify a role's permissions in a claim | op      |
| pearlclaim.claims.list               | Permission to see your claims                        | op      |
| pearlclaim.claims.teleport           | Permission to teleport to your claims                | op      |
| pearlclaim.claims.changename         | Permission to change your claim's display name       | op      |
| pearlclaim.alert.expired             | Get notified when a claim expired                    | op      |
| pearlclaim.limit.<integer>           | Set a limit of claims to create for a certain player | op      |
| pearlclaim.cooldown.create.<integer> | Set a cooldown for creating a claim                  | op      |
| pearlclaim.cooldown.create.*         | No limit on claim creation cooldown                  | op      |
| pearlclaim.cooldown.remove.<integer> | Set a cooldown for deleting/storing a claim          | op      |
| pearlclaim.cooldown.remove.*         | No limit on claim removal cooldown                   | op      |
| pearlclaim.show                      | Allow a player to see their claim's border                        | op      |
| pearlclaim.show.{integer}            | Time in seconds to see the claim's border for                  | op      |

# Commands

| Command                                       | Description                                                                                                                      | Permission                 |
|-----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|----------------------------|
| /claim                                        | Open the config menu of a claim if standing in one                                                                               | pearlclaim.use             |
| /claim sethome                                | Set the teleportation point of your claim                                                                                        | pearlclaim.sethome         |
| /claim create                                 | Create a claim from your stored claims (if any)                                                                                  | pearlclaim.create          |
| /claim config                                 | Open the config menu of a claim if standing in one                                                                               | pearlclaim.config          |
| /claim flags                                  | Open the flags GUI of the claim you're standing on                                                                               | pearlclaim.flags           |
| /claim storage                                | Open the storages that you have available in your claim                                                                          | pearlclaim.storage         |
| /claim delete                                 | Delete the claim you're standing on                                                                                              | pearlclaim.delete          |
| /claim store                                  | Pick up and store the claim you're standing on                                                                                   | pearlclaim.store           |
| /claim members < + / - > < player >           | Add or remove the given player into the claim you're standing on                                                                 | pearlclaim.modify.members  |
| /claim role < member/admin >                  | Modify the member or admin roles from the claim you're standing on                                                               | pearlclaim.modify.roles    |
| /claim linkstorage                            | Link your claim's storage to a block inside your claim                                                                           | pearlclaim.linkstorage     |
| /claim unlinstorage                           | Unlink your claim's storage if it is linked to a block                                                                           | pearlclaim.linkstorage     |
| /claim admin                                  | Open the Admin Configuration GUI                                                                                                 | pearlclaim.admin           |
| /claim admin giveclaim < player > < claimID > | Give the target player the claim with the provided ID                                                                            | pearlclaim.admin           |
| /claim admin import                           | Import the claims data from EpicProtections/Protection Stones (if you want us to add more plugins please let us know on discord) | pearlclaim.admin           |
| /claim admin reload                           | Reload every file and configuration and recreate files that are missing                                                          | pearlclaim.admin           |
| <br><br>                                      |                                                                                                                                  |                            |
| /claims list                                  | See a list of your created claims                                                                                                | pearclaim.claims.list      |
| /claims tp <claim name>                       | Teleport to your claim with that name                                                                                            | pearlclaim.claims.teleport |
| /claim show                         | Show the border of your claim                                                                                 | pearlclaim.show            |


<br><br>
### Pre-Made English help message:
```yaml
&e----------------------------------------
&6/claim &7- &eMain command for this plugin
&6/claim create &7- &eCreate a claim if you have any stored
&6/claim config &7- &eEdit the claim you're standing on.
&6/claim flags &7- &eEdit the claim's flags
&6/claim storage &7- &eOpen your claim's storage if any.
&6/claim delete &7- &eDelete the claim you're standing on
 &6/claim store &7- &ePick up and store the claim you're standing on.
&6/claim members &8< + / - > <player> &7- &eAdd/Remove a player from your claim
&6/claim role &8<member/admin> &7- &eModify the permissions of the role member/admin of your claim
&6/claim linkStorage/unlinkstorage &7- &eLink/Unlink your claim's storage to a block.
&6/claim admin cleanupQueue &7- &eSee a list of claims that are on the cleanup queue
&6/claim admin &7- &eOpen the configuration menu
&6/claim admin giveclaim &8<player> <claimID> &7- &eGive a player a certain claim.
&6/claim admin import &7- &eImport Claims from &bEpicProtections/ProtectionStones
&6/claim admin reload &7- &eReload this plugin
&e----------------------------------------
```
### Pre-Made Spanish help message:

```yaml
&e----------------------------------------
&6/claim &7- &eComando principal del Plugin
&6/claim create &7- &eReclama un Terreno si tienes alguno guardada
&6/claim config &7- &eEdita el Terreno en el que estás parado.
&6/claim flags &7- &eEdita las flags del Terreno
&6/claim storage &7- &eAbre el almacenamiento de tu Terreno, si tienes alguno.
&6/claim delete &7- &eElimina el Terreno en el que estás parado
&6/claim store &7- &eRecoge y Guarda, el Terreno en el cual estás parado
&6/claim members &8<+/-> <jugador> &7- &eAgrega/Elimina a usuarios de tu Terreno
&6/claim role &8<member/admin> &7- &eModifica los permisos del rol Miembro/Admin de tu Terreno
&6/claim linkStorage/unlinkstorage &7- &eConecta/Deconecta el almacenamiento de tu terreno a un bloque
&6/claim admin cleanupQueue &7- &eMira una lista de terrenos que estan en la lista para borrar
&6/claim admin &7- &eAbrir el Menú de Configuración
&6/claim admin giveClaim &8<jugador> <claimID> &7- &eDa a un jugador cierto Terreno.
&6/claim admin import &7- &eImporta Terrenos(Protecciones) de &bEpicProtections/ProtectionStones
&6/claim admin reload &7- &eRe-Carga el plugin
&e----------------------------------------
```
