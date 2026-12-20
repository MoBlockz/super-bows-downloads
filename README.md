# Super Bows for Minecraft Bedrock

[Download Super Bows v1.2.1](https://github.com/MoBlockz/super-bows-downloads/releases/download/v1.2.1/SuperBows.mcaddon)

**Back up your world first.** Choose **Copy World** and play on the copy. Riptide and Cataclysm permanently remove buildings and can cut into hills. Water remains after the waves collapse. Lightning can start fires. Other players and pets can take damage.

## Play

1. Open the downloaded SuperBows.mcaddon in Minecraft Bedrock 1.21.130 or later.
2. Activate Super Bows BP and RP in the copy of your world. Check that both show version 1.2.1.
3. Find the bows in Creative equipment and pick up regular arrows. With cheats enabled, use `/function superbows` for the full set and 64 arrows.
4. Shoot into an open area. The power starts where the arrow lands. Wait for it to finish before firing another special shot.

| Bow | What happens |
| --- | --- |
| Vortex | A moving 50-block tornado pulls creatures into the air. |
| Riptide | Two curling 70-block waves sweep through structures, shrink to 3 blocks, and collapse into flowing water. |
| Thunderstrike | Four lightning strikes land within 40 blocks of the target and ignite nearby wood. |
| Event Horizon | A 50-block black hole opens. Jupiter, the Moon, Earth, Uranus and the Sun strike in order, damaging creatures within 20 blocks. |
| Cataclysm | All four powers trigger together. |

Bedrock Dedicated Server 1.26.70.3 confirmed that both Riptide and Cataclysm leave water that spreads beyond the collapse zone. All five bows passed Creative and Survival shooting tests. Model checks verified the shrinking wave geometry. Direct client rendering and mobile performance still need testing.

## Verify the download

Run `Get-FileHash .\SuperBows.mcaddon -Algorithm SHA256` in PowerShell and compare the result with the SHA-256 below.

`CDF60DF1397817844BB63E2EE39EB93481920B8D85E3E49AB5CDB96E3491AB5C`
