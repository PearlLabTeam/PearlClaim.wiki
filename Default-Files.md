## Colors Guide

If you want to use gradients or hex colors in any of your messages, below you will see a quick guide on how to do this.

_**Hex Color**_

**Format:** <#hexColor>Message 

**Example:** <#f067cb>This is a message.

**Result:** 

![image](https://user-images.githubusercontent.com/125222015/236366292-c2e98bf3-348e-4142-b6e3-dcc6a6f4b1b9.png)


**_Gradient Format_**

**Format:** {#startColor>}Message{#endColor<}

_There is also other tags that you can include at the **BEGINNING**_
 of the message to format it. You can use 

- ```<bold>``` for a bold message
- ```<italic>``` for an italic message
- ```<underline>``` for an underline message
- ```strikethrough``` for a strikethrough message
- ```<obfuscated>``` for an obfuscated message

**Example:** ``` {#f067cb>}<bold><underline>This is another example message!{#21cbff<}```

**Result:** 

![image](https://user-images.githubusercontent.com/125222015/236367935-b6eaad38-a385-40f5-a4bc-23fe71e8a403.png)


<br><br><br>



# Language Files

These files are located in the `plugins/PearlClaim/language` folder. At the moment, only English and spanish are
supported.
If you want to translate PearlClaim into your language, please contact us on [Discord](http://discord.pearllab.team).

## English (english.yml)

```yaml
#---------------------------------------------------------------------------------------------------------------#
# Local Placeholders - Any placeholder in here can work with or without PlaceholderAPI. If you see
# another placeholder in a message that is not in the list below, it means that placeholder will only
# work with the given message... If you have any other placeholder from PAPI, you can also use it in
# any message.
#
# THESE PLACEHOLDERS CAN ALSO BE USED WITH OTHER PLUGINS.
#
# - %pearlclaim_claim_id% - The id of the claim the player is working with.
# - %pearlclaim_claim_parent% - The id of the parent claim (claim configuration this was created with)
# - %pearlclaim_claim_displayName% - The display name of the claim the player is working with
# - %pearlclaim_x_radius% - The claim's x radius
# - %pearlclaim_y_radius% - The claim's y radius
# - %pearlclaim_z_radius% - The claim's z radius
# - %pearlclaim_claim_world% - The claim location's world
# - %pearlclaim_claim_x% - The claim location's x
# - %pearlclaim_claim_y% - The claim location's y
# - %pearlclaim_claim_z% - The claim location's z
# - %pearlclaim_claim_owner% - The name of the claim's owner.
# - %pearlclaim_claim_storage_count% - The amount of storages the claim has
# - %pearlclaim_claim_creation% - The formatted date in which the claim was created
# - %pearlclaim_claim_expiration% - The time left until the claim expires
# - %pearlclaim_claim_members% - Get a count of your claim's members
# - %pearlclaim_claim_admins% - Get a count of your claim's admins
# - %pearlclaim_claims_used% - Get the amount of claims you have used
# - %pearlclaim_claims_owned% - Get the maximum amount of claims you own
# - %pearlclaim_claims_limit% - Get your role in the claim
#---------------------------------------------------------------------------------------------------------------#
cannot-use-command: "&cYou can't use commands at the moment. Please finish the process you're doing first."
no-claim-with-id: "&cNo claim with the id %id% exists"
no-perm: "&cYou don't have permission to do this! (&7%permission%&c)"
owner-has-no-perm: "&e%pearlclaim_claim_owner% &chas no permission to do this."
player-offline: "&cThis player is offline!"
claim-creation-title: "&e&lClaim Creation"
claim-creation-subtitle: "&bLeft-Click &7to &ccancel &f| &bSneak &7to &aclaim"
claim-creation-message: "&bYou are being prompt to create a claim."
claim-created: "&aYou successfully created a claim!"
claim-cancelled: "&cSuccessfully cancelled the creation of this claim."
no-saved-claims: "&cYou have no stored claims to use."
not-in-claim: "&cIt seems like you're not standing inside a claim."
claim-deleted: "&eSuccessfully deleted this claim. This claim wasn't stored so you won't be able to use it again"
claim-stored: "&eSuccessfully removed and stored this claim for future use."
member-added: "&eSuccessfully added &c%target% &eas member for this claim."
member-removed: "&eSuccessfully removed &c%target% &efrom this claim's members"
no-members: "&cIt looks like there are no members to edit."
added-as-member: "&eYou have been added to &c%pearlclaim_claim_owner%'s &eclaim with the id %pearlclaim_claim_id%"
removed-as-member: "&cYou have been removed to &e%pearlclaim_claim_owner%'s &eclaim &cwith the id &e%pearlclaim_claim_id%"
members-cleared: "&6All the members of this claim were successfully removed!"
already-member: "&e%target% &cis already a member of this claim."
not-a-member: "&e%target% &cis not a member of this claim."
cannot-add-member-self: "&cCannot add yourself to this claim"
cannot-remove-member-self: "&cCannot remove yourself from this claim"
not-your-claim: "&cYou don't have access to modify this claim as it is not yours."
already-creating-a-claim: "&cYou're already creating a claim. Please finish the process before trying this again."
claim-storage-disabled: "&cClaim storage has been disabled by a server admin."
claim-will-overlap: "&cYou cannot set a claim here as it will overlap with an existing one."
cannot-do-this-in-claim: "&cYou can't do this here as it is claimed by %pearlclaim_claim_owner%"
cannot-do-this-in-structure: "&cYou can't do this here as it is inside a structure that has been claimed by the server."
not-a-block: "&cThe item type must be a block."
max-claims-reached: "&cYou have reached the maximum amount of claims you can have. (&7%max%&c)"
# IF YOU DON"T WANT TO SEND ANY OF THE ENTRANCE/EXIT MESSAGES, JUST LEAVE THEM EMPTY
enter-claim: "&6Entering &f%pearlclaim_claim_owner%'s &6claim with ID &f%pearlclaim_claim_id%"
enter-claim-title: "&e&lEntering Claim"
enter-claim-subtitle: ""
enter-claim-actionbar: "&bClaim &e%pearlclaim_claim_id%"
exit-claim: "&cExiting &7%pearlclaim_claim_owner%'s &cclaim with ID &7%pearlclaim_claim_id%"
exit-claim-title: "&e&lExiting Claim"
exit-claim-subtitle: ""
exit-claim-actionbar: "&bClaim &e%pearlclaim_claim_id%"
showing-claim-borders: "&eShowing claim borders for claim with ID &c%pearlclaim_claim_id%"
low-role: "&cYour role in this claim is not enough to do this."
added-claim-to-player: "&aSuccessfully added claim &e%id% &ato player &e%target%. &aHe will see this claim with the id &e%newid%"
savedclaim-not-found: "&cThe saved claim with the ID &b%id% &ccouldn't be found."
physical-claim-not-found: "&cThe physical claim block with the ID &b%id% &ccouldn't be found. You will be given the 
virtual claim instead."
on-cooldown: "&cYou must wait &e%time% &cseconds before trying this again."
upgrade-disabled: "&cThe upgrade feature is disabled for this claim."
upgrade-x-title: "&b&lUPGRADE X"
upgrade-y-title: "&b&lUPGRADE Y"
upgrade-z-title: "&b&lUPGRADE Z"
upgrade-x-subtitle: "&7Current&c: &e%x_radius_old% &f| &7New&c: &e%x_radius% &f| &aTotal&c: &7$%total%"
upgrade-y-subtitle: "&7Current&c: &e%y_radius_old% &f| &7New&c: &e%y_radius% &f| &aTotal&c: &7%total%"
upgrade-z-subtitle: "&7Current&c: &e%z_radius_old% &f| &7New&c: &e%z_radius% &f| &aTotal&c: &7%total%"
upgrade-x-message: "&bLeft-Click&8: &7Increase X &d| &bRight-Click&8: &7Decrease X &d| &bDrop-Item&8: &dCancel &8(&oYou must have a
wooden sword in your hand to perform these actions&8)"
upgrade-y-message: "&bLeft-Click&8: &7Increase Y &d| &bRight-Click&8: &7Decrease Y &d| &bDrop-Item&8: &dCancel &8(&oYou must have a
wooden sword in your hand to perform these actions&8)"
upgrade-z-message: "&bLeft-Click&8: &7Increase Z &d| &bRight-Click&8: &7Decrease Z &d| &bDrop-Item&8: &dCancel &8(&oYou must have a
wooden sword in your hand to perform these actions&8)"
not-enough-balance: "&cYou need &a$%total% &cto make this upgrade but you only have &7%balance%"
blacklisted-world: "&cClaims are disabled in this world"
confirm-delete: "&eAre you sure you want to &c&lDELETE &ethis claim? If so, type in the command again..."
prompt-to-change-name: "&eType in the new display name of this claim. Type &ccancel &eto cancel."
claim-with-name-exists: "&cYou already have a claim with that name..."
no-claim-with-name-exists: "&cNo claim with the %display_name% name was found..."
claim-name-updated: "&eYou have updated your claim's name to &b%claim_displayName%"
claim-home-set: "&eClaim's home point changed to &b%home_world% &7%home_x% %home_y% %home_z%"
upgrade-will-overlap: "&cUnable to complete this upgrade because it will overlap with another claim."
unsafe-tp: "&cIt is not safe to teleport you home."
unsafe-sethome: "&cThis is an unsafe block to set your home."
storage-data-not-found: "&cThe storage data wasn't found."
linked-storage: "&aYou have successfully linked this block to your storages."
not-block: "&cIt seems like you're not looking at any block."
not-linked-block: "&cIt seems like that block is not linked to your claim's storage"
unlinked-block: "&aYou have successfully unlinked that block from your storages."
block-not-in-claim: "&cIt seems like that block is not inside a claim."
time-format: "&7%months% &bmonths &7%days% &bdays &7%hours% &bhours &7%minutes% &bminutes"
# for a guide on how to format this, visit https://github.com/PearlLabTeam/PearlClaim/blob/main/DateTimeFormatter.txt
date-time-format: "MM-dd-yyyy HH:mm:ss"
claim-expired: "&7%pearlclaim_claim_owner% &ehas been offline for &7%time_format%&e, so their claimed land &7(%pearlclaim_claim_id% | %claim_displayName%) &ewas removed."
# Messages that will be used for when a player types in an invalid command
command-help: "&cPlease try &7/pearlclaim help &cto see a commands guide..."
claim-members-cmd-invalid-usage: "&cInvalid usage of the subcommand members. The right way to use it should be &e
/claim members &7< + / -> &e<player name>"
claim-role-cmd-invalid-usage: "&cInvalid usage of the subCommand &7role &6(&8/claim role member/admin&6)"
claim-giveclaim-cmd-invalid-usage: "&cInvalid usage of the subCommand &7giveClaim &6(&8/claim giveClaim <player> <claimID>&6 <virtual/physical>"
plugin-reloaded: "&bPearl&eClaim &awas successfully reloaded."
help-message:
  - "&e----------------------------------------"
  - "&7Please refer to the &bPearl&eClaim &7wiki for more information at 
  &8https://github.com/PearlLabTeam/PearlClaim/wiki/Commands-and-Permissions"
  - "&e----------------------------------------"
```

<br><br>
___

## Spanish (spanish.yml)

```yaml
#---------------------------------------------------------------------------------------------------------------#
#  Local Placeholders - Cualquier marcador de posición aquí puede funcionar con o sin PlaceholderAPI. Si ve
#  otro marcador de posición en un mensaje que no está en la lista a continuación, significa que ese marcador de posición solo
#  funciona con el mensaje dado ... Si tiene algún otro marcador de posición de PAPI, también puede usarlo en
#  cualquier mensaje.
#
#  ESTOS MARCADORES DE POSICIÓN TAMBIÉN PUEDEN USARSE CON OTROS PLUGINS.
#
# - %pearlclaim_claim_id% - El ID de la reclamación con la que está trabajando el jugador.
# - %pearlclaim_claim_parent% - El ID de la reclamación principal (configuración de reclamación con la que se creó esto)
# - %pearlclaim_claim_displayName% - El nombre de visualización de la reclamación con la que está trabajando el jugador
# - %pearlclaim_x_radius% - El radio x de la reclamación
# - %pearlclaim_y_radius% - El radio y de la reclamación
# - %pearlclaim_z_radius% - El radio z de la reclamación
# - %pearlclaim_claim_world% - El mundo de la ubicación de la reclamación
# - %pearlclaim_claim_x% - La coordenada x de la ubicación de la reclamación
# - %pearlclaim_claim_y% - La coordenada y de la ubicación de la reclamación
# - %pearlclaim_claim_z% - La coordenada z de la ubicación de la reclamación
# - %pearlclaim_claim_owner% - El nombre del propietario de la reclamación.
# - %pearlclaim_claim_storage_count% - La cantidad de almacenamientos que tiene la reclamación
# - %pearlclaim_claim_creation% - La fecha formateada en que se creó la reclamación
# - %pearlclaim_claim_expiration% - El tiempo restante hasta que expire la reclamación
# - %pearlclaim_claim_members% - Obtener una cuenta de los miembros de su reclamación
# - %pearlclaim_claim_admins% - Obtener una cuenta de los administradores de su terreno
# - %pearlclaim_claims_used% - Obtener la cantidad de terrenos que ha utilizado
# - %pearlclaim_claims_owned% - Obtener la cantidad máxima de terrenos que posee
# - %pearlclaim_claims_limit% - Obtener el limite de terrenos que puede tener
#---------------------------------------------------------------------------------------------------------------#
cannot-use-command: "&cNo puedes usar comandos en este momento. Por favor, termina el proceso que estás haciendo primero."
no-claim-with-id: "&cNo claim with the id %id% exists"
no-perm: "&c¡No tienes permisos para hacer esto! (&7%permission%&c)"
owner-has-no-perm: "&b%owner% &cno tiene permisos para hacer esto."
player-offline: "&c¡El jugador está desconectado!"
claim-creation-title: "&b&lEstablecer Terreno"
claim-creation-subtitle: "&bClick-Izquierdo &7para &ccancelar &f| &bShift &7para &aestablecer"
claim-creation-message: "&bSe le solicita establecer un terreno."
claim-created: "&a¡Has establecido correctamente el terreno!"
claim-cancelled: "&cSe ha cancelado correctamente la creación del terreno."
no-saved-claims: "&cNo tienes terrenos para utilizar."
not-in-claim: "&cAl parecer no estás dentro de un terreno."
claim-deleted: "&bTerreno correctamente eliminado. Este terreno no se ha guardado, por ende, no podrás utilizarla otra vez."
claim-stored: "&bTerreno correctamente eliminado y almacenado para su uso en un futuro."
member-added: "&bHas añadido correctamente a &c%target% &bcomo miembro del terreno."
member-removed: "&bHas eliminado correctamente a &c%target% &bcomo miembro del terreno."
no-members: "&cAl parecer no hay miembros para administrar."
added-as-member: "&bHas sido añadido al terreno de &c%owner% &bcon la ID: %id%"
removed-as-member: "&cHas sido removido del terreno de &b%owner% &ccon la ID: &b%id%"
members-cleared: "&6¡Todos los miembros del terreno fueron eliminados correctamente!"
already-member: "&b%target% &cya es miembro del terreno."
not-a-member: "&b%target% &cno es un miembro del terreno."
cannot-add-member-self: "&cNo puedes añadirte a ti mismo a este terreno."
cannot-remove-member-self: "&cNo puedes eliminarte a ti mismo de este terreno."
not-your-claim: "&cNo puedes editar terrenos ajenos."
already-creating-a-claim: "&cYa estás creando un terreno, debes esperar a que se termine el proceso para intentarlo otra vez."
claim-storage-disabled: "&cUn superior a desactivado el almacenamiento de terrenos."
claim-will-overlap: "&cNo puedes crear un terreno aquí dado que se sobrepone a otra ya existente."
cannot-do-this-in-claim: "&cNo puedes hacer esto aquí, ya pertenece a %owner%"
cannot-do-this-in-structure: "&cNo puedes hacer esto aquí, ya que está dentro de una estructura que ha sido reclamada por el servidor."
not-a-block: "&cEl tipo de objeto debe ser un bloque."
max-claims-reached: "&cHas alcanzado el máximo de terrenos que puedes tener. (&7%max%&c)"
# SI NO QUIERES QUE SE MUESTRE LOS MENSAJES DE ENTRADA/SALIDA DEJA LOS SIGUIENTES MENSAJES VACIOS
enter-claim: "&6Entrando al terreno de &f%owner%'s &6de ID: &f%id%"
enter-claim-title: "&b&lENTRANDO"
enter-claim-subtitle: "&b&l%owner%'s &6de ID: &f%id%"
enter-claim-bossbar: "&b&l%owner%'s &6de ID: &f%id%"
enter-claim-actionbar: "&b&l%owner%'s &6de ID: &f%id%"
exit-claim: "&cSaliendo del terreno de &7%owner%'s &cde ID: &7%id%"
exit-claim-title: "&b&lSALIENDO"
exit-claim-subtitle: "&b&l%owner%'s &6de ID: &f%id%"
exit-claim-bossbar: "&b&l%owner%'s &6de ID: &f%id%"
exit-claim-actionbar: "&b&l%owner%'s &6de ID: &f%id%"
showing-claim-borders: "&eMostrando los bordes del terreno con ID &c%pearlclaim_claim_id%"
low-role: "&cTu posición de jerarquía en este terreno no es suficiente para esta acción."
added-claim-to-player: "&aSe ha añadido correctamente el terreno de ID &b%id% &aal jugador &b%target%. &aEl jugador verá el terreno con la ID: &b%newid%"
savedclaim-not-found: "&cNo se ha encontrado el terreno almacenado con la ID: &b%id%&c."
physical-claim-not-found: "&cEl bloque físico de proteccion con la ID &b%id% &cno se ha encontrado. Se te dará el terreno virtual en su lugar."
on-cooldown: "&cDebes esperar &e%time% &csegundos antes de intentar esto otra vez."
upgrade-disabled: "&cLa función de mejora está deshabilitada para este terreno."
upgrade-x-title: "&b&lMEJORA X"
upgrade-y-title: "&b&lMEJORA Y"
upgrade-z-title: "&b&lMEJORA Z"
upgrade-x-subtitle: "&7Actual&c: &b%x_radius_old% &f| &7Nuevo&c: &b%x_radius% &f| &aTotal&c: &7$%total%"
upgrade-y-subtitle: "&7Actual&c: &b%y_radius_old% &f| &7Nuevo&c: &b%y_radius% &f| &aTotal&c: &7%total%"
upgrade-z-subtitle: "&7Actual&c: &b%z_radius_old% &f| &7Nuevo&c: &b%z_radius% &f| &aTotal&c: &7%total%"
upgrade-x-message: "&bClick-Izquierdo&8: &7Aumenta X &d| &bClick-Derecho&8: &7Disminuye X &d| &bTirar-Item&8: &dCancelar &8(&oDebes tener una espada de madera en la mano para estas opciones&8)"
upgrade-y-message: "&bClick-Izquierdo&8: &7Aumenta Y &d| &bClick-Derecho&8: &7Disminuye Y &d| &bTirar-Item&8: &dCancelar &8(&oDebes tener una espada de madera en la mano para estas opciones&8)"
upgrade-z-message: "&bClick-Izquierdo&8: &7Aumenta Z &d| &bClick-Derecho&8: &7Disminuye Z &d| &bTirar-Item&8: &dCancelar &8(&oDebes tener una espada de madera en la mano para estas opciones&8)"
not-enough-balance: "&cNecesitas &a$%total% &cpara hacer esta mejora, pero, tienes únicamente &7%balance%"
blacklisted-world: "&cLos terrenos están desactivados en este mundo"
confirm-delete: "&b¿Estás seguro de &c&lELIMINAR &beste Terreno? Si es así, escribe nuevamente el comando para confirmar."
prompt-to-change-name: "&bType in the new display name of this claim. Type &ccancel &bto cancel."
claim-with-name-exists: "&cYou already have a claim with that name..."
no-claim-with-name-exists: "&cNo se encontró ningún terreno con el nombre %display_name%."
claim-name-updated: "&bYou have updated your claim's name to &b%claim_displayName%"
claim-home-set: "&bEl punto de inicio del Terreno ha cambiado a &b%home_world% &7%home_x% %home_y% %home_z%"
upgrade-will-overlap: "&c&cNo se puede completar esta mejora porque se superpondrá con otro terreno."
unsafe-tp: "&cNo es seguro teletransportarte a tu terreno porque caerás al vacío."
unsafe-sethome: "&cEste bloque no es seguro para establecer tu hogar."
storage-data-not-found: "&cLos datos de almacenamiento no existen."
not-linked-block: "&cParece que ese bloque no está vinculado al almacenamiento del terreno."
unlinked-block: "&aHas desvinculado con éxito ese bloque de tus almacenamientos."
block-not-in-claim: "&cParece que ese bloque no está dentro de un terreno."
time-format: "&7%months% &bmeses &7%days% &bdias &7%hours% &bhoras &7%minutes% &bminutos"
# Para obtener una guía sobre cómo dar formato a esto, visite https://github.com/PearlLabTeam/PearlClaim/blob/main/DateTimeFormatter.txt
date-time-format: "MM-dd-yyyy HH:mm:ss"
claim-expired: "&7%owner% &bno ha estado en línea durante &7%time_format% &by su terreno &7(%id% | %claim_displayName%) &bha sido eliminado."
# Messages that will be used for when a player types in an invalid command
command-help: "&cPor favor, utiliza &7/pearlclaim help &cpara ver la guía de comandos..."
claim-members-cmd-invalid-usage: "&cUso inválido de los subcomandos de miembros. La forma correcta de utilizarlos es &b
/claim members &7<add/remove/reset> &b<jugador>"
linked-storage: "&aHas vinculado con éxito este bloque a tus contenedores."
not-block: "&cParece que no estás mirando ningún bloque."
claim-role-cmd-invalid-usage: "&cUso inválido del subcomando &7role &6(&8/claim role member/admin&6)"
claim-giveclaim-cmd-invalid-usage: "&cUso inválido del subcomando &7giveClaim &6(&8/claim giveClaim <jugador> <terrenoID>&6 <virtual/physical>"
plugin-reloaded: "&bPearl&bClaim &ase ha re-establecido correctamente."
help-message:
  - "&e----------------------------------------"
  - "&7Por favor, visita el &bPearl&eClaim &7wiki para obtener más información en 
  &8https://github.com/PearlLabTeam/PearlClaim/wiki/Commands-and-Permissions"
  - "&e----------------------------------------"
```

<br><br>
___

# Claim GUI (claimGUI.yml)
```yaml
#| In this file you will be able to create the appearance of the gui that is opened to a player when  |#
#|                                    they open the claim's menu                                      |#
#|                                                                                                    |#
#|____________________________________________________________________________________________________|#
gui-title: "&8Claim &7%id%"
#Local placeholders
# %id% - The claims ID
# %parent_id% - The claim's parent ID (parent claim it was created with)
# %claim_name% - The claim's display name
# %claim_x% - The claim's center X
# %claim_y% - The claim's center Y
# %claim_z% - The claim's center Z
# %x_radius% = The claim's x radius
# %y_radius% = The claim's y radius
# %z_radius% = The claim's z radius
#
# The size of the gui. (in digits of 9 [9,18,27,36,45,54])
gui-size: 45
# Create your items here. You can create as many as you want with
# different names, but be sure to keep the default ones for full
# functionality.
content:
  flags:
    type: flags
    # The material the item will be made of. You can find this by
    # pressing down 'F3' and 'H' at the same time in the game
    # under all the items name and data without the 'minecraft:'
    # example (material: DIAMOND_BLOCK)
    material: END_CRYSTAL
    name: "&eFlags"
    # The lines under the item's name
    lore:
      - "&7Modify this claim's flags"
      - " "
    # Can be in more than one slot but separate with a - (ex: 1-2-3-4-5)
    # TIP: The first slot starts at 0 and not 1.
    # set to 888 to not include it
    slot: 4
  members:
    type: members
    material: PLAYER_HEAD
    name: "&eMembers"
    lore:
      - "&7Modify this claim's members"
      - " "
    slot: 10
  copy-data:
    type: copy-data
    material: SHEARS
    name: "&eCopy Data"
    lore:
      - "&7Choose which claim you want to"
      - "&7copy the data from. You can copy"
      - "&7things like flags, members, and"
      - "&7other settings"
    slot: 16
  storage:
    type: storage
    material: CHEST
    name: "&eClaim Storage"
    lore:
      - "&7Store items inside your claim's virtual storage."
    slot: 22
  upgrade-size:
    type: upgrade-size
    material: LEVER
    name: "&eUpgrade Size"
    lore:
      - "&7Allows you to upgrade the X, Y or Z radius"
      - "&7for this claim"
    slot: 29
  delete:
    type: delete
    material: BARRIER
    name: "&eDelete"
    lore:
      - "&7Deletes the current claim from the server"
      - "&4(warning| &cby choosing this options you are"
      - "&cnot storing it to use it somewhere else but"
      - "&ccompletely wiping it from the server&4)"
    slot: 33
  store:
    type: store
    material: HOPPER
    name: "&eStore"
    lore:
      - "&7Click to remove &aand &7store this claim"
      - "&7for future use"
    slot: 40
  expiration:
    type: display
    material: CLOCK
    name: "&eClaim Status"
    lore:
      - "&6Creation Date&8: &7%creation_date%"
      - "&6Expiration Time&8: &7%expiration_time%"
      - "&6Nickname&8: &7%claim_displayName%"
      - " "
      - "&7Note that this timer will not start running until you"
      - "&7leave the server, and will be reset every time you join."
    slot: 0
```

<br><br>
___

# Claim List GUI (claimListGUI.yml)
```yaml
#| In this file you will be able to create the appearance of the gui that is opened to a player when  |#
#|                                they open the claim's list menu                                     |#
#|                                                                                                    |#
#|____________________________________________________________________________________________________|#
gui-title: "&8Claims List"
# The size of the gui. (in digits of 9 [9,18,27,36,45,54])
gui-size: 54
# Create your items here. You can create as many as you want with
# different names, but be sure to keep the default ones for full
# functionality.
content:
  claims:
    type: claims
    # The material the item will be made of. You can find this by
    # pressing down 'F3' and 'H' at the same time in the game
    # under all the items name and data without the 'minecraft:'
    # example (material: DIAMOND_BLOCK)
    material: PAPER
    #local placeholders:
    # %claim_x% %claim_y% %claim_z% %claim_world%
    name: "&b%claim_displayName% &7| &6%parent_id%"
    # The lines under the item's name
    lore:
      - "&eLeft Click &8- &7Teleport"
      - "&eRight Click &8- &7Change DisplayName"
      - " "
      - "&eID &8- &7%id%"
      - "&bWorld&c: &7%claim_world% &bx&c: &7%claim_x% &by&c: &7%claim_y% &bz&c: &7%claim_z%"
    # Can be in more than one slot but separate with a - (ex: 1-2-3-4-5)
    # TIP: The first slot starts at 0 and not 1.
    # set to 888 to not include it
    slot: 0-1-2-3-4-5-6-7-8-9-10-11-12-13-14-15-16-17-18-19-20-21-22-23-24-25-26-27-28-29-30-31-32-33-34-35-36-37-38-39-40-41-42-43-44-45-46-47-48-49-50-51-52-53-54
```

<br><br>
___

# Claim Flags GUI (flagsGUI.yml)
```yaml
#| In this file you will be able to create the appearance of the gui that is opened to a player when  |#
#|                               they want to see a claim's flags                                     |#
#|                                                                                                    |#
#|____________________________________________________________________________________________________|#
gui-title: "&5Claim Flags"
# The size of the gui. (in digits of 9 [9,18,27,36,45,54])
gui-size: 54
# Create your items here. You can create as many as you want with
# different names, but be sure to keep the default ones for full
# functionality.
content:
  display1:
    type: display
    # The material the item will be made of. You can find this by
    # pressing down 'F3' and 'H' at the same time in the game
    # under all the items name and data without the 'minecraft:'
    # example (material: DIAMOND_BLOCK)
    material: MAGENTA_STAINED_GLASS_PANE
    name: " "
    # The lines under the item's name
    lore: []
    # Can be in more than one slot but separate with a - (ex: 1-2-3-4-5)
    # TIP: The first slot starts at 0 and not 1.
    slot: 0-1-7-8-9-17-36-44-45-46-52-53
  display2:
    type: display
    material: BLACK_STAINED_GLASS_PANE
    name: " "
    lore: []
    slot: 2-3-4-5-6-10-16-18-26-27-35-37-43-47-48-49-50-51
    #This name below can be anything you want, but keep type to the type of flag you want this to be attached to
  PVP:
    type: PVP
    material: GOLDEN_SWORD
    name: "&2PVP"
    # Placeholders %status% to show the status
    lore:
      - "&7Should players be allowed to fight each"
      - "&7other in this claim?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 11
  PEACEFUL_SPAWNING:
    type: PEACEFUL_SPAWNING
    material: SHEEP_SPAWN_EGG
    name: "&2Peaceful Mobs"
    # Placeholders %status% to show the status
    lore:
      - "&7Should peaceful mobs like &bsheep&7, &bcows&7, or"
      - "&bpigs &7spawn in this claim?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 12
  HOSTILE_SPAWNING:
    type: HOSTILE_SPAWNING
    material: ZOMBIE_SPAWN_EGG
    name: "&2Hostile Mobs"
    # Placeholders %status% to show the status
    lore:
      - "&7Should hostile mobs like &ccreepers&7, &czombies&7, or"
      - "&cskeletons &7spawn in this claim?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 13
  CROP_GROWTH:
    type: CROP_GROWTH
    material: WHEAT
    name: "&2Crop Growth"
    # Placeholders %status% to show the status
    lore:
      - "&7Should crops like &bwheat&7, &bpotatoes&7, or"
      - "&bwatermelon &7grow in this claim?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 14
  INTERACT:
    type: INTERACT
    material: BEETROOT
    name: "&2Block Interaction"
    # Placeholders %status% to show the status
    lore:
      - "&7Should outside players be able to &binteract"
      - "&7with blocks such as &cdoors&7, or &bredstone items&7"
      - "&7in this claim?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 15
  CONTAINERS:
    type: CONTAINERS
    material: CHEST
    name: "&2Use of Containers"
    # Placeholders %status% to show the status
    lore:
      - "&7Should outside players be allowed to &bopen"
      - "&7containers such as &dchest&7, &dshulkers&7, "
      - "&7or &dbarrels &7in this claim?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 19
  EXPLOSIONS:
    type: EXPLOSIONS
    material: TNT
    name: "&2Explosions"
    # Placeholders %status% to show the status
    lore:
      - "&7Should &4&lEXPLOSIONS &7occur inside this claim?"
      - "&4WARNING&7: &cEnabling this makes your claim vulnerable"
      - "&cagainst griefing."
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 20
  ENTITY_INTERACT:
    type: ENTITY_INTERACT
    material: CARROT_ON_A_STICK
    name: "&2Entity Interaction"
    # Placeholders %status% to show the status
    lore:
      - "&7Should outside players be allowed to &binteract"
      - "&7with entities like a &bvillager&7?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 21
  WATER_FLOW:
    type: WATER_FLOW
    material: WATER_BUCKET
    name: "&2Water Flow"
    # Placeholders %status% to show the status
    lore:
      - "&7Should &bwater &7flow in this claim?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 22
  LAVA_FLOW:
    type: LAVA_FLOW
    material: LAVA_BUCKET
    name: "&2Lava Flow"
    # Placeholders %status% to show the status
    lore:
      - "&7Should &4lava &7flow in this claim?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 23
  SET_HOME:
    type: SET_HOME
    material: TORCH
    name: "&2Set Home"
    # Placeholders %status% to show the status
    lore:
      - "&7Should players be allowed to &6sethome &7in"
      - "&7this claim?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 24
  PVE:
    type: PVE
    material: WOODEN_SWORD
    name: "&2PVE"
    # Placeholders %status% to show the status
    lore:
      - "&7Should &bplayers &7be allowed to"
      - "&cattack entities &7in this claim?"
      - " "
      - "&eStatus &8- %status%"
    # What should the status say when this is allowed?
    true: "&aenabled"
    # What should the status say when this is NOT allowed?
    false: "&cdisabled"
    slot: 25
  COMING_SOON:
    type: display
    material: BONE_MEAL
    name: "&7&oMore to come"
    lore: []
    slot: 28-29-30-31-32-33-34-38-39-40-41-42
```

<br><br>
___

# Claim Members GUI (membersGUI.yml)
```yaml
#| In this file you will be able to create the appearance of the gui that is opened to a player when  |#
#|                            they open the claim's members menu                                      |#
#|                                                                                                    |#
#|____________________________________________________________________________________________________|#
gui-title: "&8Claim Members"
# The size of the gui. (in digits of 9 [9,18,27,36,45,54])
gui-size: 27
# Create your items here. You can create as many as you want with
# different names, but be sure to keep the default ones for full
# functionality.
content:
  members:
    type: members
    # The material the item will be made of. You can find this by
    # pressing down 'F3' and 'H' at the same time in the game
    # under all the items name and data without the 'minecraft:'
    # example (material: DIAMOND_BLOCK)
    #
    # !!!IMPORTANT!!!
    # If material is set to "PLAYER_HEAD" it will be replaced
    # with the player's skinhead.
    material: PLAYER_HEAD
    # Use %member_name% for the member's username
    name: "&2%member_name%"
    # The lines under the item's name
    lore:
      - "&eCurrent &7- %status%"
      - " "
      - "&eClick &7to change the user's role."
    # What will %status% say when it is on MEMBER role
    status-member: "&bMember"
    # What will %status% say when it is on ADMIN role
    status-admin: "&cAdmin"
    # Can be in more than one slot but separate with a - (ex: 1-2-3-4-5)
    # TIP: The first slot starts at 0 and not 1.
    # set to 888 to not include it
    slot: 11-12-13-14-15
  display:
    type: display
    material: BLACK_STAINED_GLASS_PANE
    name: " "
    slot: 0-1-2-3-4-5-6-7-8-10-16-18-19-20-21-22-23-24-25-26
  previous-page:
    type: previous-page
    material: RED_STAINED_GLASS_PANE
    name: "&cPrevious Page"
    slot: 9
  next-page:
    type: next-page
    material: LIME_STAINED_GLASS_PANE
    name: "&2Next Page"
    slot: 17
```

<br><br>
___

# Role GUI (roleGUI.yml)
```yaml
#| In this file you will be able to create the appearance of the gui that is opened to a player when  |#
#|                            they open the claim's members menu                                      |#
#|                                                                                                    |#
#|____________________________________________________________________________________________________|#
gui-title: "&8Claim Members"
# The size of the gui. (in digits of 9 [9,18,27,36,45,54])
gui-size: 27
# Create your items here. You can create as many as you want with
# different names, but be sure to keep the default ones for full
# functionality.
content:
  members:
    type: members
    # The material the item will be made of. You can find this by
    # pressing down 'F3' and 'H' at the same time in the game
    # under all the items name and data without the 'minecraft:'
    # example (material: DIAMOND_BLOCK)
    #
    # !!!IMPORTANT!!!
    # If material is set to "PLAYER_HEAD" it will be replaced
    # with the player's skinhead.
    material: PLAYER_HEAD
    # Use %member_name% for the member's username
    name: "&2%member_name%"
    # The lines under the item's name
    lore:
      - "&eCurrent &7- %status%"
      - " "
      - "&eClick &7to change the user's role."
    # What will %status% say when it is on MEMBER role
    status-member: "&bMember"
    # What will %status% say when it is on ADMIN role
    status-admin: "&cAdmin"
    # Can be in more than one slot but separate with a - (ex: 1-2-3-4-5)
    # TIP: The first slot starts at 0 and not 1.
    # set to 888 to not include it
    slot: 11-12-13-14-15
  display:
    type: display
    material: BLACK_STAINED_GLASS_PANE
    name: " "
    slot: 0-1-2-3-4-5-6-7-8-10-16-18-19-20-21-22-23-24-25-26
  previous-page:
    type: previous-page
    material: RED_STAINED_GLASS_PANE
    name: "&cPrevious Page"
    slot: 9
  next-page:
    type: next-page
    material: LIME_STAINED_GLASS_PANE
    name: "&2Next Page"
    slot: 17
```

<br><br>
___

# Saved Claims GUI (savedClaimsGUI.yml)
```yaml
#| In this file you will be able to create the appearance of the gui that is opened to a player when  |#
#|                                   they use the /claim create.                                       #
#|                                                                                                    |#
#|____________________________________________________________________________________________________|#
# Use %page% if you want to replace a text with the page number.
gui-title: "&4&lSaved Protections &7%page%"
# The size of the gui. (in digits of 9 [9,18,27,36,45,54])
gui-size: 27
# Create your items here. You can create as many as you want with
# different names, but be sure to keep the default ones for full
# functionality.
content:
  previous-page:
    type: previous-page
    # The material the item will be made of. You can find this by
    # pressing down 'F3' and 'H' at the same time in the game
    # under all the items name and data without the 'minecraft:'
    # example (material: DIAMOND_BLOCK)
    material: ARROW
    name: "&6Previous Page"
    # The lines under the item's name
    lore:
      - "&7Click to go to the previous page"
      - " "
    # Can be in more than one slot but separate with a - (ex: 1-2-3-4-5)
    # TIP: The first slot starts at 0 and not 1.
    # set to 888 to not include it
    slot: 9
  next-page:
    type: next-page
    material: ARROW
    name: "&6Next Page"
    lore:
      - "&7Click to go to the next page"
      - " "
    slot: 17
  display:
    type: display
    material: BLACK_STAINED_GLASS_PANE
    name: " "
    slot: 0-1-2-3-4-5-6-7-8-18-19-20-21-22-23-24-25-26
  # Where will the content of a saved claims go in the GUI?
  savedClaims:
    type: savedClaims
    material: PAPER
    # use %id% for the ID of the saved claim
    name: "&6%id% &8| &e%parent_id%"
    lore:
      - "&bClaim Size"
      - "&eX-Radius: &7%claim_x_radius%"
      - "&eY-Radius: &7%claim_y_radius%"
      - "&eZ-Radius: &7%claim_z_radius%"
    slot: 10-11-12-13-14-15-16
```

<br><br>
___

# Upgrade GUI (upgradeGUI.yml)
```yaml
#| In this file you will be able to create the appearance of the gui that is opened to a player when  |#
#|                               they want to see a claim's flags                                     |#
#|                                                                                                    |#
#|____________________________________________________________________________________________________|#
# %x_radius% = The new x radius
# %y_radius% = The new y radius
# %z_radius% = The new z radius
# %x_radius_old% = The new x radius
# %y_radius_old% = The old y radius
# %z_radius_old% = The old z radius
# %x_radius_price% = The price per x upgrade
# %y_radius_price% = The price per y upgrade
# %z_radius_price% = The price per z upgrade
# %total% = the price for the new values
# ALSO WORKS IN LORE AND ITEM'S NAME
gui-title: "&8X: &7%x_radius_old% &3| &8Y: &7%y_radius_old% &3| &8Z: &7%z_radius_old%"
# The size of the gui. (in digits of 9 [9,18,27,36,45,54])
gui-size: 54
# Create your items here. You can create as many as you want with
# different names, but be sure that 'type' has the right type
# of function needed to run
content:
  display1:
    type: display
    # The material the item will be made of. You can find this by
    # pressing down 'F3' and 'H' at the same time in the game
    # under all the items name and data without the 'minecraft:'
    # example (material: DIAMOND_BLOCK)
    material: BLACK_STAINED_GLASS_PANE
    name: " "
    # The lines under the item's name
    lore: []
    # Can be in more than one slot but separate with a - (ex: 1-2-3-4-5)
    # TIP: The first slot starts at 0 and not 1.
    slot: 0-1-2-6-7-8-9-10-11-15-16-17-18-19-20-24-25-26-27-28-29-30-32-33-34-35-39-40-41
  display2:
    type: display
    material: WHITE_STAINED_GLASS_PANE
    name: " "
    lore: []
    slot: 36-37-38-42-43-44-47-48-49-50-51
  display3:
    type: display
    material: WHITE_STAINED_GLASS_PANE
    name: " "
    lore: []
    slot: 45-46-52-53
  x-update:
    type: x-update
    material: ORANGE_STAINED_GLASS_PANE
    name: "&e&lUpgrade X"
    lore:
      - "&bCurrent &8- &7%x_radius%"
      - "&bper x upgrade price&8 - &7%x_radius_price%"
    slot: 4
  y-update:
    type: y-update
    material: PURPLE_STAINED_GLASS_PANE
    name: "&e&lUpgrade Y"
    lore:
      - "&bCurrent &8- &7%y_radius%"
      - "&bper y upgrade price&8 - &7%y_radius_price%"
    slot: 13
  z-update:
    type: z-update
    material: LIGHT_BLUE_STAINED_GLASS_PANE
    name: "&e&lUpgrade Z"
    lore:
      - "&bCurrent &8- &7%z_radius%"
      - "&bper z upgrade price&8 - &7%z_radius_price%"
    slot: 22
  back:
    type: back
    material: ARROW
    name: "&7Back"
    lore: []
    slot: 31
```