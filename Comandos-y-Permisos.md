# Lista Completa de Permisos

<br>

| Permisos                             | Descripción                                                              | Default |
|--------------------------------------|--------------------------------------------------------------------------|---------|
| pearlclaim.create                    | Crear Terrenos                                                           | op      |
| pearlclaim.use                       | Usar el comando /claim command                                           | op      |
| pearlclaim.linkstorage               | Vincular el almacenamiento de un terreno con /claim linkstorage          | op      |
| pearlclaim.modify.members            | Modificar miembros de un terreno                                         | op      |
| pearlclaim.modify.roles              | Modificar roles de un terreno                                            | op      |
| pearlclaim.flags                     | Usar las flags                                                           | op      |
| pearlcalim.flag.*                    | Usar todas las flags                                                     | op      |
| pearlclaim.storage                   | Access your claim's storages                                             | op      |
| pearlclaim.flag.pvp                  | Acceso a modificar la flag PVP                                           | op      |
| pearlclaim.flag.hostile_spawning     | Acceso a modificar la flag HOSTILE_SPAWNING                              | op      |
| pearlclaim.flag.peaceful_spawning    | Acceso a modificar la flag PEACEFUL_SPAWNING                             | op      |
| pearlclaim.flag.crop_growth          | Acceso a modificar la flag CROP_GROWTH                                   | op      |
| pearlclaim.flag.interact             | Acceso a modificar la flag INTERACT                                      | op      |
| pearlclaim.flag.containers           | Acceso a modificar la flag CONTAINERS                                    | op      |
| pearlclaim.flag.explosions           | Acceso a modificar la flag EXPLOSIONS                                    | op      |
| pearlclaim.flag.entity_interact      | Acceso a modificar la flag ENTITY_INTERACT                               | op      |
| pearlclaim.flag.water_flow           | Acceso a modificar la flag WATER_FLOW                                    | op      |
| pearlclaim.flag.lava_flow            | Acceso a modificar la flag LAVA_FLOW                                     | op      |
| pearlclaim.flag.player_fly           | Acceso a modificar la flag PLAYER_FLY                                    | op      |
| pearlclaim.flag.set_home             | Acceso a modificar la flag SET_HOME                                      | op      |
| pearlclaim.flag.fire_spread          | Acceso a modificar la flag FIRE_SPREAD                                   | op      |
| pearlclaim.flag.pve                  | Acceso a modificar la flag PVE                                           | op      |
| pearlclaim.flag.*                    | Permiso para manipular cualquier flag                                    | op      |
| pearlclaim.admin                     | Permiso para manipular y anular cualquier terreno                        | op      |
| pearlclaim.role.edit                 | Permiso para modificar los permisos de los roles de un terreno           | op      |
| pearlclaim.claims.list               | Permiso para ver sus terrenos                                            | op      |
| pearlclaim.claims.teleport           | Permiso para teletransportarse a sus terrenos                            | op      |
| pearlclaim.claims.changename         | Permiso para modificar su nombre de terreno                              | op      |
| pearlclaim.alert.expired             | Recibir notificación cuando el terreno expire                            | op      |
| pearlclaim.limit.<integer>           | Establece un límite de reclamos para crear para un jugador en particular | op      |
| pearlclaim.cooldown.create.<integer> | Establece un tiempo de espera para crear un reclamo                      | op      |
| pearlclaim.cooldown.create.*         | Sin límite en el tiempo de espera para la creación de reclamos           | op      |
| pearlclaim.cooldown.remove.<integer> | Establece un tiempo de espera para eliminar/guardar un reclamo           | op      |
| pearlclaim.cooldown.remove.*         | Sin límite en el tiempo de espera para eliminar reclamos                 | op      |
| pearlclaim.show                      | Permite a un jugador ver el border de su terreno.                        | op      |
| pearlclaim.show.{numero}             | El tiempo en segundos para mostrar el borde del terreno                  | op      |

# Commandos

| Comando                                      | Descripción                                                                                                                    | Permiso                    |
|----------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|----------------------------|
| /claim                                       | Abrir el menú de configuración de un terreno si se está situado en él                                                          | pearlclaim.use             |
| /claim sethome                               | Establecer el punto de aparición de un terreno                                                                                 | pearlclaim.sethome         |
| /claim create                                | Crear terreno de su almacenamiento de terrenos (Si tienes)                                                                     | pearlclaim.create          |
| /claim config                                | Abrir el menú de configuración de un terreno si se está situado en él                                                          | pearlclaim.config          |
| /claim flags                                 | Abrir el menú de flags de un terreno si se está situado en él                                                                  | pearlclaim.flags           |
| /claim storage                               | Abrir los almacenamientos disponibles de tu terreno                                                                            | pearlclaim.storage         |
| /claim delete                                | Eliminar terreno en el cual se está situado                                                                                    | pearlclaim.delete          |
| /claim store                                 | Recoger y almacenar el terreno en el cual estás situado                                                                        | pearlclaim.store           |
| /claim members < + / - > < jugador >         | Agregar o eliminar al jugador especificado del terreno en la que estás situado                                                 | pearlclaim.modify.members  |
| /claim role < member/admin >                 | Modificar el rol de los miembros o admin de del terreno en el cual estás situado                                               | pearlclaim.modify.roles    |
| /claim linkstorage                           | Vincula el almacenamiento de tu terreno a un bloque dentro de tu terreno                                                       | pearlclaim.linkstorage     |
| /claim unlinstorage                          | Desvincula el almacenamiento de tu terreno si está vinculado a un bloque                                                       | pearlclaim.linkstorage     |
| /claim admin                                 | Abrir el menú de configuración de administrador                                                                                | pearlclaim.admin           |
| /claim admin giveclaim <jugador> <terrenoID> | Dar al jugador indicado un terreno con el ID proporcionado                                                                     | pearlclaim.admin           |
| /claim admin import                          | Importar datos de plugins como EpicProtections/Protection Stones (Si deseas agregar más plugins, escríbenos a nuestro Discord) | pearlclaim.admin           |
| /claim admin reload                          | Re-cargar todos los archivos de configuración y crear nuevos, si estos faltan                                                  | pearlclaim.admin           |
| <br><br>                                     |                                                                                                                                |                            |
| /claims list                                 | Ve una lista de tus terrenos                                                                                                   | pearclaim.claims.list      |
| /claims tp <nombre de terreno>               | Teletransporte al terreno con tal nombre                                                                                       | pearlclaim.claims.teleport |
| /claim show                         | Ver los bordes de tu terreno.                                                                                    | pearlclaim.show            |