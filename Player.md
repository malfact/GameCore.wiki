# Events
Use the link the the the javadocs for information on what methods each event has.

Each will include the methods of itself and its parents <br>
(excluding: `getHandlers`, `callEvent`, `toString`, `hashCode`, `equals`, `clone`, `notify`, `notifyAll`, `wait` and `finalize`)
### bukkit.event.player
| Lua Event | Bukkit Event | Notes|
| --------------------- | ---- | --- |
| onBedEnter            | [PlayerBedEnterEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerBedEnterEvent.html)                   ||
| onBedLeave            | [PlayerBedLeaveEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerBedLeaveEvent.html)                   ||
| onBucketEmpty         | [PlayerBucketEmptyEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerBucketEmptyEvent.html)             ||
| onBucketEntity        | [PlayerBucketEntityEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerBucketEntityEvent.html)           ||
| onBucketFill          | [PlayerBucketFillEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerBucketFillEvent.html)               ||
| onChangedWorld        | [PlayerChangedWorldEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerChangedWorldEvent.html)           ||
| onDropItem            | [PlayerDropItemEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerDropItemEvent.html)                   ||
| onEditBook            | [PlayerEditBookEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerEditBookEvent.html)                   ||
| onEggThrow            | [PlayerEggThrowEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerEggThrowEvent.html)                   ||
| onExpChange           | [PlayerExpChangeEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerExpChangeEvent.html)                 ||
| onExpCooldownChange   | [PlayerExpCooldownChangeEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerExpCooldownChangeEvent.html) ||
| onFish                | [PlayerFishEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerFishEvent.html)                           ||
| onGameModeChange      | [PlayerGameModeChangeEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerGameModeChangeEvent.html)       ||
| onInteractAtEntity    | [PlayerInteractAtEntityEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerInteractAtEntityEvent.html)   ||
| onInteractEntity      | [PlayerInteractEntityEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerInteractEntityEvent.html)       ||
| onInteract            | [PlayerInteractEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerInteractEvent.html)                   ||
| onItemBreak           | [PlayerItemBreakEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerItemBreakEvent.html)                 ||
| onItemConsume         | [PlayerItemConsumeEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerItemConsumeEvent.html)             ||
| onItemDamage          | [PlayerItemDamageEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerItemDamageEvent.html)               ||
| onItemHeld            | [PlayerItemHeldEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerItemHeldEvent.html)                   ||
| onItemMend            | [PlayerItemMendEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerItemMendEvent.html)                   ||
| onJoin                | [PlayerJoinEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerJoinEvent.html)                           ||
| onKick                | [PlayerKickEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerKickEvent.html)                           ||
| onLevelChange         | [PlayerLevelChangeEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerLevelChangeEvent.html)             ||
| onMove                | [PlayerMoveEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerMoveEvent.html)                           ||
| onPickupArrow         | [PlayerPickupArrowEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerPickupArrowEvent.html)             ||
| onPortal              | [PlayerPortalEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerPortalEvent.html)                       ||
| onQuit                | [PlayerQuitEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerQuitEvent.html)                           ||
| onRespawn             | [PlayerRespawnEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerRespawnEvent.html)                     ||
| onRiptide             | [PlayerRiptideEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerRiptideEvent.html)                     ||
| onShearEntity         | [PlayerShearEntityEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerShearEntityEvent.html)             ||
| onSwapHandItems       | [PlayerSwapHandItemsEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerSwapHandItemsEvent.html)         ||
| onTakeLecternBook     | [PlayerTakeLecternBookEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerTakeLecternBookEvent.html)     ||
| onTeleport            | [PlayerTeleportEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerTeleportEvent.html)                   ||
| onToggleFlight        | [PlayerToggleFlightEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerToggleFlightEvent.html)           ||
| onToggleSneak         | [PlayerToggleSneakEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerToggleSneakEvent.html)             ||
| onToggleSprint        | [PlayerToggleSprintEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerToggleSprintEvent.html)           ||
| onUnleashEntity       | [PlayerUnleashEntityEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerUnleashEntityEvent.html)         ||
| onVelocity            | [PlayerVelocityEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/player/PlayerVelocityEvent.html)                   ||
| onDeath | [PlayerDeathEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/entity/PlayerDeathEvent.html) | `bukkit.event.entity`
| onLeashEntity | [PlayerLeashEntityEvent](https://jd.papermc.io/paper/1.21/org/bukkit/event/entity/PlayerLeashEntityEvent.html) | `bukkit.event.entity`

### spigot.event.player
| Lua Event | Bukkit Event | Notes |
| - | - | - |
| onSpawnLocation | [PlayerSpawnLocationEvent](https://jd.papermc.io/paper/1.21/org/spigotmc/event/player/PlayerSpawnLocationEvent.html) | |

### destroystokyo.paper.event.player
| Lua Event | Bukkit Event | Notes |
| - | - | - |
| onArmorChange               | [PlayerArmorChangeEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerArmorChangeEvent.html) | |                                                  
| onAttackEntityCooldownReset | [PlayerAttackEntityCooldownResetEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerAttackEntityCooldownResetEvent.html) | |
| onElytraBoost               | [PlayerElytraBoostEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerElytraBoostEvent.html) | |                                                  
| onJump                      | [PlayerJumpEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerJumpEvent.html) | |                                                                
| onLaunchProjectile          | [PlayerLaunchProjectileEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerLaunchProjectileEvent.html) | |                                        
| onPickupExperience          | [PlayerPickupExperienceEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerPickupExperienceEvent.html) | |                                        
| onPostRespawn               | [PlayerPostRespawnEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerPostRespawnEvent.html) | |                                                  
| onReadyArrow                | [PlayerReadyArrowEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerReadyArrowEvent.html) | |                                                    
| onSetSpawn                  | [PlayerSetSpawnEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerSetSpawnEvent.html) | |                                                        
| onStartSpectatingEntity     | [PlayerStartSpectatingEntityEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerStartSpectatingEntityEvent.html) | |                              
| onStopSpectatingEntity      | [PlayerStopSpectatingEntityEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerStopSpectatingEntityEvent.html) | |                                
| onTeleportEndGateway        | [PlayerTeleportEndGatewayEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerTeleportEndGatewayEvent.html) | |                                    
| onUseUnknownEntity          | [PlayerUseUnknownEntityEvent](https://jd.papermc.io/paper/1.21/com/destroystokyo/paper/event/player/PlayerUseUnknownEntityEvent.html) | |         

### papermc.paper.event.player
| Lua Event | Bukkit Event | Notes |
| - | - | - |
| onArmSwing                  | [PlayerArmSwingEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerArmSwingEvent.html) | |                                                               
| onBedFailEnter              | [PlayerBedFailEnterEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerBedFailEnterEvent.html) | |                                                       
| onChangeBeaconEffect        | [PlayerChangeBeaconEffectEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerChangeBeaconEffectEvent.html) | |                                           
| onDeepSleep                 | [PlayerDeepSleepEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerDeepSleepEvent.html) | |                                                             
| onFailMove                  | [PlayerFailMoveEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerFailMoveEvent.html) | |                                                               
| onFlowerPotManipulate       | [PlayerFlowerPotManipulateEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerFlowerPotManipulateEvent.html) | |                                         
| onInventorySlotChange       | [PlayerInventorySlotChangeEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerInventorySlotChangeEvent.html) | |                                         
| onItemCooldown              | [PlayerItemCooldownEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerItemCooldownEvent.html) | |                                                       
| onItemFrameChange           | [PlayerItemFrameChangeEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerItemFrameChangeEvent.html) | |                                                 
| onLecternPageChange         | [PlayerLecternPageChangeEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerLecternPageChangeEvent.html) | |                                             
| onLoomPatternSelect         | [PlayerLoomPatternSelectEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerLoomPatternSelectEvent.html) | |                                             
| onNameEntity                | [PlayerNameEntityEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerNameEntityEvent.html) | |                                                           
| onOpenSign                  | [PlayerOpenSignEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerOpenSignEvent.html) | |                                                               
| onPickItem                  | [PlayerPickItemEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerPickItemEvent.html) | |                                                               
| onPurchase                  | [PlayerPurchaseEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerPurchaseEvent.html) | |                                                               
| onShieldDisable             | [PlayerShieldDisableEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerShieldDisableEvent.html) | |                                                     
| onStonecutterRecipeSelect   | [PlayerStonecutterRecipeSelectEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerStonecutterRecipeSelectEvent.html) | |                                 
| onStopUsingItem             | [PlayerStopUsingItemEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerStopUsingItemEvent.html) | |                                                     
| onTrade                     | [PlayerTradeEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerTradeEvent.html) | |                                                                     
| onPreAttackEntity           | [PrePlayerAttackEntityEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PrePlayerAttackEntityEvent.html) | |                                                 
| onShearBlock                | [PlayerShearBlockEvent](https://jd.papermc.io/paper/1.21/io/papermc/paper/event/player/PlayerShearBlockEvent.html) | |                                              