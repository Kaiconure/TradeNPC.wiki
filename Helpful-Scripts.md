## Introduction
These scripts can be dropped into files in your `Windower/scripts` folder for quick access. Scripts are run via the `exec` command, so to run a file named `do_it.txt` you could type `//exec do_it` into the FFXI chat box.

Of course, you can also just run these commands directly or give them key binds if you'd prefer. 

**If you run these commands manually, don't forget to add the leading double-slash `//` or you'll just type the commands out to chat!**

A few notes about these scripts:

1. Each of these scripts uses `send @all` so that they work well with multiboxers. This _will_ still work if you're a single-boxer, but you'll need the `send` addon enabled (it's a standard Windower addon). Alternatively, you could just remove the `send @all` portion if you'd prefer.
1. Any toon that isn't near the intended target will not participate in the trade.
1. Any toon that doesn't have any of the listed items will not participate in the trade.
1. If you have more items than will fit into a single trade, the trade _will_ proceed after being limited to a valid trade size. You may need to just run the script again until it's fully completed. _Example: You have a handful of _all_ Rem's Tale chapters. The first trade will dump chapters 1-8; the second will dump 9-10._

Note that for many trade types, TradeNPC will try to automatically complete the trading process for you. For example, if you trade 3 types of seals to Shami, the addon will detect the wait prompt and periodically send enter keypresses until you exit the interaction.

# Scripts
### BCNM Crests and Seals
Dumps all BCNM crests and seals onto Shami.
```
send @all tradenpc all "Beastmen's Seal" all "Kindred's Seal" all "Kindred's Crest" all "High Kindred's Crest" all "Sacred Kindred's Crest" Shami;
```

### Copper Vouchers
Dumps all copper vouchers onto Rolandienne in Southern San d'Oria. Swap out the NPC name with your preferred nation's sparks NPC.
```
send @all tradenpc all "Copper Voucher" Rolandienne;
```

### Rem's Tales
Dumps all rem's tale chapters onto Monisette. 
```
send @all tradenpc all "Rem's Tale Ch.1" all "Rem's Tale Ch.2" all "Rem's Tale Ch.3" all "Rem's Tale Ch.4" all "Rem's Tale Ch.5" all "Rem's Tale Ch.6" all "Rem's Tale Ch.7" all "Rem's Tale Ch.8" all "Rem's Tale Ch.9" all "Rem's Tale Ch.10" Monisette;
```
