This page describes config.yml in a very detailed way. For quick configuration, please refer to page [Quick Start](https://github.com/connection-lost/LockettePro/wiki/Quick-Start).


    enable-quick-protect: <true/false/sneak>
This will change quick protect settings. A quick protect action is whenever a user right click a lockable block with a sign in his hand. Set to true to enable quick protect, set to sneak requires players to sneak in order to quick protect, set to false to disable.

    block-interfere-placement: <true/false>
This will block players from placing blocks that may potentially interfere with a locked block. For instance, it will block other players from placing hoppers next to a locked chest.

    block-item-transfer-in: <true/false>
    block-item-transfer-out: <true/false>
This will block items from transferring in/out a locked container.

    block-hopper-minecart: remove


cache-time-seconds: 0
private-signs:
- '[Private]'
- '[private]'
additional-signs:
- '[More Users]'
- '[more users]'
everyone-signs:
- '[Everyone]'
- '[everyone]'
timer-signs:
- '[Timer:@]'
- '[timer:@]'
lockables:
- CHEST
- TRAPPED_CHEST
- FURNACE
- HOPPER
- BREWING_STAND
- DIAMOND_BLOCK
- WOODEN_DOOR
- SPRUCE_DOOR
- BIRCH_DOOR
- JUNGLE_DOOR
- ACACIA_DOOR
- DARK_OAK_DOOR
- IRON_DOOR_BLOCK