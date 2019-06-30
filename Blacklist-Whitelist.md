# Blacklist/Whitelist

Attempts to do a general match by mod, then a closer match by item.

If set to blacklist:
1) Check if the crop exists in the blacklist
2) If it matched exactly, disallow it.
2) If it matched by mod, we check the whitelist to see if it matches exactly, and if so we allow it.
3) Otherwise allow it.

If set to whitelist:
1) Check if the crop exists in the whitelist
2) If it match exactly, allow it.
2) If it matched by mod, we check the blacklist to see if it matches exactly, and if so we disallow it.
3) Otherwise disallow it.

All crops are allowed:
```
S:filterMode=none
```

All crops except potatoes are allowed:
```
S:filterMode=blacklist
S:blacklist <
    minecraft:potatoes
>
S:whitelist <
>
```

Only wheat is allowed:
```
S:filterMode=whitelist
S:blacklist <
>
S:whitelist <
    minecraft:wheat
>
```

No vanilla Minecraft crops are allowed except for potatoes, but all other mods' crops are allowed.
```
S:filterMode=blacklist
S:blacklist <
    minecraft
>
S:whitelist <
    minecraft:potatoes
>
```

All vanilla Minecraft crops are allowed except for wheat, but all other mods' crops are disallowed.
```
S:filterMode=whitelist
S:blacklist <
    minecraft:wheat
>
S:whitelist <
    minecraft
>