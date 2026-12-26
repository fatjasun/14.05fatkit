# PS4 9.00 - 14.05 WebKit jailbreak host (fork)

Page footer credit: **© mansoor0x · fix by [@Fatapotamis_](https://discord.gg/tXMZmU5NE2)**

**Discord (help / chat / updates): https://discord.gg/tXMZmU5NE2**

One site for PS4 firmware **9.00 - 14.05**, with offline cache support.

| Firmware | Chain | GoldHEN |
| --- | --- | --- |
| 9.00 - 14.02 | Wobkot + Afterglow | 2.4b19 |
| 14.04 | AF_UNIX + Fire BH stages | 2.4b19 |
| 14.05 | 14.05 chain (own page) | 2.4b19.3 |

## How to use

1. Power on the console (not Rest Mode).
2. Open the site in the PS4 browser.
3. Press **Start** and wait for GoldHEN to load.
4. On 14.05 the page opens `host/1405/index.html`, press **START** there.

After the first load the files are cached for offline use. On 14.05, press Start
once while online so the 14.05 page caches too, then you can go offline.

## Layout

- `index.html` - opens `host/index.html`
- `host/index.html` - picks the chain for the firmware
- `host/src/` - Wobkot / Afterglow (9.00 - 14.02)
- `host/js/` - AF_UNIX chain (14.04), `host/patches/1404.bin` + `host/payload.bin`
- `host/1405/` - 14.05 page + its `goldhen.bin`, `f.ttf`, `rpc_worker.js`

## 14.05 changes in this fork

- `LOGSOCK`: the socket connect now goes to closed loopback `127.0.0.1:1`, so it
  fails at once instead of waiting on `192.168.0.111:1992`.
- PERS: if the page walk does not reach page 16 and all addresses are page
  aligned in `0x10000..0x80000000`, the kit maps one range for every page,
  writes the safe struct file, reads it back and continues (PS4 Pro path).
- Extra log tags: `X1408S-PERS-M`, `X1408S-PERS-V`, `X1408S-RACE`,
  `X1408S-RACE-T`, `X1408S-QCHK`.

Not tested on every firmware from here. 14.05 was tested on a PS4 Pro.

## Credits

- **ufm42** - Wobkot (9.00 - 14.02)
- **SaudiDos** - 14.04 exploit
- **Mansour (mansoor0x)** - 14.04 kernel work, 14.05 exploit, page
- **THE GAMING MASTER (gm13j)** - 14.05 host files
- **SiSTR0 / GoldHEN team** - GoldHEN
- **Ray Larabie (Typodermic Fonts)** - Pricedown font, used on the 14.05 page (`host/1405/pricedown.ttf`). Free for personal use.
- Host layout based on the public `ps4-jb` project (built from the work above)

## License

AGPL-3.0. See `LICENSE`. For consoles you own.
