# Profili dei giochi: criteri e fonti

Controllo delle fonti: 10 dicembre 2026. I dati usati dall'app sono in `src/data/GameProfiles.ps1`.

## Regole seguite

- Nessuna iniezione, overlay, modifica di priorità o di memoria dei processi di gioco.
- L'app scrive solo: preferenza GPU di Windows per l'eseguibile (con due o più schede video), flag di compatibilità per le ottimizzazioni a schermo intero (solo LoL e Valorant, scelta manuale) e voci già presenti nei file di configurazione dei giochi dove è tollerato.
- File modificati solo a gioco chiuso, con copia di backup; il ripristino rimette le sole voci cambiate dall'app e rispetta le modifiche fatte dopo nel gioco.
- Mai scritti: PUBG (ban per modifiche agli .ini), Delta Force (sospensioni), Marvel Rivals, ARC Raiders, Call of Duty, e i giochi che riscrivono o sincronizzano le impostazioni (Valorant, LoL).
- Dove manca un permesso esplicito dell'editore (la maggior parte dei giochi) la modifica resta una scelta dell'utente, richiesta con conferma.
- Nessuna percentuale di FPS promessa: l'effetto dipende da hardware e scena. Gli effetti sono indicati per tipo.

## Limiti della ricerca

- PCGamingWiki, epicgames.com, developer.valvesoftware.com e docs.comfig.app non erano leggibili direttamente: per quelle pagine ci si è basati sui riassunti dei motori di ricerca.
- I valori nei file di configurazione provengono per lo più dalla community: dimostrano che la chiave esiste, non che ogni valore sia documentato dall'editore.
- Eseguibili e cartelle dei giochi non installati su questo PC non sono stati provati dal vivo.
- I nomi italiani dei menu non sono verificati (salvo League of Legends): le impostazioni usano i nomi inglesi.

## Fonti generali

- Preferenza GPU (formato del registro, non documentato da Microsoft): https://github.com/SwisserDev/OpenTweak/blob/main/docs/tweaks/gpu-priority.md
- Ottimizzazioni a schermo intero (Microsoft): https://devblogs.microsoft.com/directx/demystifying-full-screen-optimizations/
- Giochi con NVIDIA Reflex: https://www.nvidia.com/en-us/geforce/technologies/reflex/supported-products/
- Latenza (guida NVIDIA): https://www.nvidia.com/en-us/geforce/guides/system-latency-optimization-guide/
- Scalabilità Unreal Engine (Epic): https://dev.epicgames.com/documentation/en-us/unreal-engine/scalability-reference-for-unreal-engine
- MMCSS (Microsoft): https://learn.microsoft.com/en-us/windows/win32/procthread/multimedia-class-scheduler-service

## Counter-Strike 2

- Anti-cheat: VAC.
- Eseguibile cercato: `game\bin\win64\cs2.exe`.
- Scritto dall'app (solo se la voce esiste): `setting.shaderquality=0`, `setting.videocfg_particle_detail=0`, `setting.videocfg_ao_detail=0`, `setting.mat_vsync=0` in `{Steam}\userdata\*\730\local\cfg\cs2_video.txt`.
- Verifica: Chiavi e formato controllati su un file reale (2026-12-10); il significato dei valori viene da fonti della community.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, sola visibilità, scatti / 1% low.
- Fonti:
  - https://help.steampowered.com/en/faqs/view/09A0-4879-4353-EF95
  - https://github.com/gucu112/cs2-config/blob/master/cs2_video.txt
  - https://www.nvidia.com/en-us/geforce/technologies/reflex/supported-products/
  - https://github.com/SwatX18/vibranceGUI/issues/61
  - https://skinsmonkey.com/blog/csgo-launch-options-in-depth-guide/
  - https://tier1settings.com/best-cs2-settings-for-fps/

## VALORANT

- Anti-cheat: Vanguard.
- Eseguibile cercato: `ShooterGame\Binaries\Win64\VALORANT-Win64-Shipping.exe`.
- File del gioco: l'app non li modifica. Le impostazioni sono salvate anche sui server Riot e verrebbero sovrascritte: meglio impostarle nel gioco.
- Facoltativo: disattivazione delle ottimizzazioni a schermo intero (risoluzione di problemi, non aumenta gli FPS).
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi.
- Fonti:
  - https://support.riotgames.com/valorant/performance/your-firewall-vs-valorant
  - https://support.riotgames.com/en-us/riot/performance/error-van-140
  - https://support.riotgames.com/en-us/riot/performance/reset-configuration-files
  - https://github.com/SteffenCarlsen/ValorantForceLowSettings
  - https://github.com/JoShMiQueL/VALORANT-CONFIG/blob/main/GameUserSettings.ini
  - https://ghostcfg.com/valorant-config
  - https://en.wikipedia.org/wiki/Riot_Vanguard

## League of Legends

- Anti-cheat: Vanguard.
- Eseguibile cercato: `Game\League of Legends.exe`.
- File del gioco: l'app non li modifica. Il client riscrive game.cfg dalle proprie impostazioni: modificare il file non serve.
- Facoltativo: disattivazione delle ottimizzazioni a schermo intero (risoluzione di problemi, non aumenta gli FPS).
- Effetto atteso delle impostazioni consigliate: FPS medi, scatti / 1% low, latenza.
- Fonti:
  - https://support.riotgames.com/it-it/league-of-legends/performance/low-frame-rate-lag
  - https://support.riotgames.com/en-us/league-of-legends/performance/lag-disabling-full-screen-optimization
  - https://support.riotgames.com/en-us/riot/performance/reset-configuration-files
  - https://gist.github.com/matootie/dcfef766dec2a4b74df9457d6933e599
  - https://support.riotgames.com/en-us/league-of-legends/performance/low-frame-rate-lag

## Dota 2

- Anti-cheat: VAC.
- Eseguibile cercato: `game\bin\win64\dota2.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, scatti / 1% low.
- Fonti:
  - https://prosettings.net/guides/dota-2-options/
  - https://hawk.live/posts/dota-2-launch-options
  - https://github.com/rbutera/dota2/blob/master/video.txt
  - https://support.steampowered.com/kb/7849-RADZ-6869/

## Fortnite

- Anti-cheat: Easy Anti-Cheat.
- Eseguibile cercato: `FortniteGame\Binaries\Win64\FortniteClient-Win64-Shipping.exe`.
- Scritto dall'app (solo se la voce esiste): `sg.ShadowQuality=0`, `sg.PostProcessQuality=0`, `sg.EffectsQuality=0`, `sg.FoliageQuality=0`, `bUseVSync=False`, `bMotionBlur=False` in `{LocalAppData}\FortniteGame\Saved\Config\WindowsClient\GameUserSettings.ini`.
- Opzione di avvio proposta (da copiare a mano): `-d3d12 -FeatureLevelEs31`.
- Verifica: Chiavi controllate su un file reale (2026-12-10); scala 0-3 documentata da Epic.
- Effetto atteso delle impostazioni consigliate: FPS medi, latenza, sola visibilità, scatti / 1% low.
- Fonti:
  - https://www.epicgames.com/help/c-34254770/c-38015632/troubleshooting-low-frame-rate-fps-in-fortnite-a26749910
  - https://www.epicgames.com/help/en-US/c-202300000001636/c-Trending_0/my-rendering-mode-option-in-fortnite-was-not-saved-a202300000017914
  - https://dev.epicgames.com/documentation/en-us/unreal-engine/scalability-reference-for-unreal-engine
  - https://windowsreport.com/windows-cannot-find-fortnite-client-win64-shipping-exe/
  - https://github.com/wispurn/Fortnite-Optimized-Settings/blob/main/GameUserSettings.ini
  - https://www.epicgames.com/help/c-34254770/c-33726977/a25166658
  - https://www.nvidia.com/en-us/geforce/news/reflex-low-latency-platform/

## Apex Legends

- Anti-cheat: EA Javelin.
- Eseguibile cercato: `r5apex_dx12.exe`, `r5apex.exe`.
- File del gioco: l'app non li modifica. Il gioco riscrive videoconfig.txt e usa un anti-cheat appena cambiato (Javelin): meglio impostare dal gioco.
- Effetto atteso delle impostazioni consigliate: latenza, scatti / 1% low, FPS medi.
- Fonti:
  - https://help.ea.com/en/articles/apex-legends/change-and-cap-fps/
  - https://coretechtips.com/news/apex-legends-ea-javelin-anticheat-september-2026
  - https://x.com/PlayApex/status/1902737807250207150
  - https://github.com/240hz/ApexConfigs/blob/master/videoconfig.txt
  - https://apexdb.gg/launch-options/
  - https://neuralboost.gg/blog/apex-legends-best-settings-pc-video-fov-sensitivity-and-console-120-fps

## Overwatch

- Anti-cheat: Blizzard.
- Eseguibile cercato: `Overwatch.exe`, `_retail_\Overwatch.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, scatti / 1% low.
- Fonti:
  - https://www.nvidia.com/en-gb/geforce/news/overwatch-reflex-out-now/
  - https://overwatch.blizzard.com/en-us/news/24173281/defense-matrix-keeping-overwatch-2-fair-and-fun-for-every-player/
  - https://dotesports.com/overwatch/news/blizzard-overwatch-2-rename
  - https://us.forums.blizzard.com/en/overwatch/t/how-to-reset-game-settings/615760
  - https://gist.github.com/davidmottet/da5c016c4432f926263f51e86aa210e5
  - https://pastebin.com/dkeL59S6
  - https://fpstweak.com/blog/best-overwatch-2-settings-for-fps-and-low-input-lag-2026-pc-guide

## Rocket League

- Anti-cheat: Easy Anti-Cheat.
- Eseguibile cercato: `Binaries\Win64\RocketLeague.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: FPS medi, sola visibilità, latenza, scatti / 1% low.
- Fonti:
  - https://www.epicgames.com/help/c-202300000001622/c-202300000001682/how-do-i-adjust-the-in-game-video-settings-in-rocket-league-a202300000010466
  - https://www.shacknews.com/article/148822/rocket-league-easy-anti-cheat
  - https://github.com/willfaust/Madeira/pull/265
  - https://github.com/pgap22/RocketLeagueFpsBoost/blob/master/TASystemSettings.ini
  - https://www.pcgamingwiki.com/wiki/Rocket_League
  - https://www.epicgames.com/help/c-202300000001622/c-202300000001682/easy-anti-cheat-is-now-available-in-rocket-league-a202300000084633
  - https://escharts.com/news/rocket-league-set-historic-unreal-engine-6-upgrade

## THE FINALS

- Anti-cheat: Denuvo + Elytra.
- Eseguibile cercato: `Discovery.exe`, `Discovery\Binaries\Win64\Discovery.exe`.
- File del gioco: l'app non li modifica. Embark sconsiglia gli strumenti di terze parti: l'app non tocca i file del gioco.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, scatti / 1% low.
- Fonti:
  - https://id.embark.games/the-finals/support/faq/200-ban-enforcement-policy
  - https://www.nvidia.com/en-us/geforce/news/reflex-2-the-finals-pc-latency-optimization-guide/
  - https://steamcommunity.com/app/2073850/discussions/0/4031348273656596574/
  - https://pastebin.com/J5uFvn7y
  - https://www.reachthefinals.com/patchnotes/11-30
  - https://liquipedia.net/thefinals/Patch_11.0.0

## Marvel Rivals

- Anti-cheat: NetEase.
- Eseguibile cercato: `MarvelGame\Marvel\Binaries\Win64\Marvel-Win64-Shipping.exe`.
- File del gioco: l'app non li modifica. NetEase punisce le modifiche non autorizzate ai file: si imposta solo dal gioco.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi.
- Fonti:
  - https://www.pcgamesn.com/marvel-rivals/game-files
  - https://frvr.com/blog/news/marvel-rivals/marvel-rivals-mod-suspensions-lifted/
  - https://steamcommunity.com/app/2767030/discussions/0/596260472619131921/
  - https://github.com/Natram1zh/Marvel-Rivals-Config/blob/main/GameUserSettings.ini
  - https://tier1settings.com/marvel-rivals-lowest-input-lag-settings/

## Deadlock

- Anti-cheat: VAC.
- Eseguibile cercato: `game\bin\win64\deadlock.exe`, `game\bin\win64\project8.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, sola visibilità, scatti / 1% low.
- Fonti:
  - https://www.nvidia.com/en-us/geforce/news/reflex-deadlock/
  - https://github.com/Oskar-Sterner/deadlock-dedicated-proton-server
  - https://forums.playdeadlock.com/threads/exe-shortcut-title-should-be-deadlock-not-project8-exe.12740/
  - https://github.com/maxz-GitHub/deadlock/blob/main/video.txt
  - https://guides-factory.com/guides/deadlock-settings-guide

## Team Fortress 2

- Anti-cheat: VAC.
- Eseguibile cercato: `tf_win64.exe`, `tf.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: FPS medi, latenza, scatti / 1% low.
- Fonti:
  - https://docs.comfig.app/
  - https://www.pcgamingwiki.com/wiki/Team_Fortress_2
  - https://www.gamingonlinux.com/2024/04/team-fortress-2-gets-64bit-support-released-plus-vulkan-for-linux-via-dxvk/
  - https://docs.comfig.app/9.10.1/customization/launch_options/

## SPLITGATE: Arena Reloaded

- Anti-cheat: RedKard.
- Eseguibile cercato: `PortalWars2\Binaries\Win64\PortalWars2-Win64-Shipping.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, scatti / 1% low.
- Fonti:
  - https://support.splitgate.com/hc/en-us/articles/32048091883031-SPLITGATE-Arena-Reloaded-FAQ
  - https://hone.gg/blog/best-splitgate-2-settings/
  - https://tier1settings.com/splitgate-2-stuttering-fix/

## Battlefield 6

- Anti-cheat: EA Javelin.
- Eseguibile cercato: `bf6.exe`.
- File del gioco: l'app non li modifica. EA Javelin vieta strumenti che alterano il gioco: l'app non tocca i suoi file.
- Effetto atteso delle impostazioni consigliate: latenza, scatti / 1% low, sola visibilità.
- Fonti:
  - https://help.ea.com/en/articles/platforms/pc-ea-anticheat/
  - https://www.nvidia.com/en-us/geforce/news/battlefield-6-dlss-4-multi-frame-generation-nvidia-reflex
  - https://github.com/Recol/bf6-settings-manager
  - https://github.com/tomerlevy1/bf6-settings
  - https://prosettings.net/guides/battlefield-6-options/
  - https://www.ea.com/games/battlefield/battlefield-6/news/battlefield-6-anticheat-update-season-4

## Battlefield 2042

- Anti-cheat: EA.
- Eseguibile cercato: `BF2042.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, sola visibilità.
- Fonti:
  - https://www.nvidia.com/en-us/geforce/technologies/reflex/supported-products/
  - https://forums.ea.com/discussions/battlefield-2042-technical-issues-en/settings-resets-to-default/6878934/replies/6878935

## SMITE 2

- Anti-cheat: Easy Anti-Cheat.
- Eseguibile cercato: `Windows\Hemingway\Binaries\Win64\Hemingway-Win64-Shipping.exe`.
- Scritto dall'app (solo se la voce esiste): `sg.ShadowQuality=0`, `sg.PostProcessQuality=0`, `sg.EffectsQuality=0`, `sg.FoliageQuality=0`, `bUseVSync=False` in `{LocalAppData}\SMITE2Alpha\Saved\Config\Windows\GameUserSettings.ini`.
- Verifica: Scala Unreal documentata da Epic; file del gioco non verificato su un'installazione reale.
- Effetto atteso delle impostazioni consigliate: latenza, scatti / 1% low.
- Fonti:
  - https://www.pcgamingwiki.com/wiki/Smite_2
  - https://dev.epicgames.com/documentation/en-us/unreal-engine/scalability-reference-for-unreal-engine
  - https://steamcommunity.com/app/2437170/discussions/0/603023421978191983/
  - https://steamcommunity.com/sharedfiles/filedetails/?l=english&id=3327617969
  - https://github.com/RiseFox/smite2-patcher
  - https://store.steampowered.com/app/2437170/SMITE_2/

## Quake Champions

- Anti-cheat: non documentato.
- Eseguibile cercato: `client\bin\pc\QuakeChampions.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, scatti / 1% low, FPS medi.
- Fonti:
  - https://www.nvidia.com/en-us/geforce/technologies/reflex/supported-products/
  - https://steamcommunity.com/app/611500/discussions/0/1759104257585963036/
  - https://steamcommunity.com/sharedfiles/filedetails/?id=1123152351
  - https://www.gamingonlinux.com/2026/09/quake-champions-goes-from-free-to-paid-with-no-more-content-updates-planned/

## Call of Duty (HQ, Warzone, BO7, MW4)

- Anti-cheat: RICOCHET.
- Eseguibile cercato: `cod.exe`, `cod26-cod.exe`, `cod25-cod.exe`.
- File del gioco: l'app non li modifica. La policy Activision vieta i software che modificano i dati di gioco: l'app non tocca i file.
- Effetto atteso delle impostazioni consigliate: latenza, scatti / 1% low, FPS medi.
- Fonti:
  - https://support.activision.com/mwPolicy
  - https://www.pcgamingwiki.com/wiki/Call_of_Duty:_Modern_Warfare_4
  - https://support.activision.com/modern-warfare-4/articles/pc-system-requirements-for-modern-warfare-4
  - https://support.activision.com/tpm
  - https://metka.gg/en/settings/

## Rainbow Six Siege X

- Anti-cheat: BattlEye + Ubisoft.
- Eseguibile cercato: `RainbowSix.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi.
- Fonti:
  - https://www.pcgamingwiki.com/wiki/Tom_Clancy%27s_Rainbow_Six_Siege_X
  - https://www.ubisoft.com/en-us/game/rainbow-six/siege/news-updates/r8JQttOHXnT902HHbw7x3/player-protection-core-rules
  - https://www.ubisoft.com/en-gb/game/rainbow-six/siege/news-updates/seasons/prepphase
  - https://raw.githubusercontent.com/N0tLuk3/R6-config/main/GameSettings.ini

## PUBG: Battlegrounds

- Anti-cheat: BattlEye.
- Eseguibile cercato: `TslGame\Binaries\Win64\TslGame.exe`.
- File del gioco: l'app non li modifica. Le regole PUBG puniscono con il ban permanente le modifiche ai file .ini: l'app non li tocca.
- Effetto atteso delle impostazioni consigliate: FPS medi, sola visibilità, latenza, scatti / 1% low.
- Fonti:
  - https://pubg.com/en/clause/rules_of_conduct
  - https://www.pcgamingwiki.com/wiki/PUBG:_Battlegrounds
  - https://github.com/jaybeecave/pubg_settings

## Escape from Tarkov

- Anti-cheat: BattlEye.
- Eseguibile cercato: `EscapeFromTarkov.exe`, `build\EscapeFromTarkov.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, scatti / 1% low, FPS medi.
- Fonti:
  - https://www.pcgamingwiki.com/wiki/Escape_from_Tarkov
  - https://raw.githubusercontent.com/sp-tarkov/installer/master/SPTInstaller/Helpers/PreCheckHelper.cs
  - https://github.com/alexipeck/Escape-from-Tarkov-Config/blob/master/local.ini
  - https://x.com/Emilio_EFT/status/1542957486407163904

## Hunt: Showdown 1896

- Anti-cheat: Easy Anti-Cheat.
- Eseguibile cercato: `bin\win_x64\HuntGame.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, scatti / 1% low, sola visibilità.
- Fonti:
  - https://huntshowdown.wiki.gg/wiki/Update/2.1
  - https://www.pcgamingwiki.com/wiki/Hunt:_Showdown_1896
  - https://github.com/Gitorian/hunt-showdown-configs

## Destiny 2

- Anti-cheat: BattlEye.
- Eseguibile cercato: `destiny2.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, sola visibilità, scatti / 1% low.
- Fonti:
  - https://www.nvidia.com/en-us/geforce/news/destiny-2-pc-graphics-and-performance-guide/
  - https://help.bungie.net/hc/en-us/articles/360049199891
  - https://www.bungie.net/7/en/News/article/d2_may_21_2026
  - https://help.bungie.net/hc/en-us/articles/360049202131
  - https://github.com/linblo/destiny2config/blob/master/cvars.xml

## Rust

- Anti-cheat: Easy Anti-Cheat.
- Eseguibile cercato: `RustClient.exe`.
- File del gioco: l'app non li modifica.
- Opzione di avvio proposta (da copiare a mano): `+gc.buffer 4096`.
- Effetto atteso delle impostazioni consigliate: latenza, scatti / 1% low, FPS medi, sola visibilità.
- Fonti:
  - https://rust.facepunch.com/news/Built-Different
  - https://rust.wiki/launch-options
  - https://www.pcgamingwiki.com/wiki/Rust
  - https://pastebin.com/j9VRdsmR
  - https://github.com/QuietusPlus/Rust-Easy_Config/blob/master/docs/Rust-Variables.md

## Dead by Daylight

- Anti-cheat: Easy Anti-Cheat.
- Eseguibile cercato: `DeadByDaylight\Binaries\Win64\DeadByDaylight-Win64-Shipping.exe`, `DeadByDaylight\Binaries\Win64\DeadByDaylight-EGS-Shipping.exe`.
- Scritto dall'app (solo se la voce esiste): `sg.ShadowQuality=0`, `sg.PostProcessQuality=0`, `sg.EffectsQuality=0`, `sg.FoliageQuality=0`, `bUseVSync=False` in `{LocalAppData}\DeadByDaylight\Saved\Config\WindowsClient\GameUserSettings.ini`, `{LocalAppData}\DeadByDaylight\Saved\Config\EGS\GameUserSettings.ini`, `{LocalAppData}\DeadByDaylight\Saved\Config\WinGDK\GameUserSettings.ini`.
- Verifica: Scala Unreal documentata da Epic; file del gioco non verificato su un'installazione reale.
- Effetto atteso delle impostazioni consigliate: scatti / 1% low, FPS medi.
- Fonti:
  - https://www.pcgamingwiki.com/wiki/Dead_by_Daylight
  - https://dev.epicgames.com/documentation/en-us/unreal-engine/scalability-reference-for-unreal-engine
  - https://forums.bhvr.com/dead-by-daylight/discussion/321000/cannot-change-engine-ini-anymore
  - https://raw.githubusercontent.com/oncody/dead-by-daylight-settings/main/GameUserSettings.ini

## War Thunder

- Anti-cheat: BattlEye.
- Eseguibile cercato: `win64\aces.exe`.
- File del gioco: l'app non li modifica. Il gioco riscrive config.blk all'avvio: si imposta dal menu.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, scatti / 1% low.
- Fonti:
  - https://wiki.warthunder.com/mechanics/anticheat
  - https://www.pcgamingwiki.com/wiki/War_Thunder
  - https://steamcommunity.com/app/236390/discussions/4/777534280312057817/
  - https://forum.warthunder.com/t/changes-in-config-blk-are-overwritten-and-effectively-erased-by-the-game-at-launch/237238
  - https://x.com/WarThunder/status/1351589600498737153
  - https://github.com/nottux/war_thunder_updater/blob/master/config.blk

## World of Tanks

- Anti-cheat: nessuno noto.
- Eseguibile cercato: `WorldOfTanks.exe`, `win64\WorldOfTanks.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: FPS medi, scatti / 1% low, latenza.
- Fonti:
  - https://wargaming.net/support/en/products/wot/article/10241/
  - https://www.pcgamingwiki.com/wiki/World_of_Tanks
  - https://github.com/Mixaill/galaxy-integration-wargaming/blob/master/wgc/wgc_location.py
  - https://wargaming.net/support/en/products/wot/article/10218/

## Delta Force

- Anti-cheat: ACE.
- Eseguibile cercato: `Game\DeltaForce\Binaries\Win64\DeltaForceClient-Win64-Shipping.exe`.
- File del gioco: l'app non li modifica. Il team di sicurezza sospende chi modifica i file .ini, anche solo per le prestazioni: l'app non li tocca.
- Effetto atteso delle impostazioni consigliate: latenza, scatti / 1% low, FPS medi.
- Fonti:
  - https://steamcommunity.com/games/2507950/announcements/detail/510709111894049819
  - https://www.pcgamingwiki.com/wiki/Delta_Force_(2024)
  - https://www.protondb.com/app/2507950
  - https://www.pcgamesn.com/delta-force/ini-files-warning
  - https://www.pcgamingwiki.com/wiki/Delta_Force_(2024

## ARC Raiders

- Anti-cheat: Denuvo.
- Eseguibile cercato: `PioneerGame.exe`, `PioneerGame\Binaries\Win64\PioneerGame.exe`.
- File del gioco: l'app non li modifica. Embark interviene contro le modifiche ai file di configurazione: si imposta solo dal gioco.
- Effetto atteso delle impostazioni consigliate: FPS medi, latenza, sola visibilità.
- Fonti:
  - https://www.pcgamingwiki.com/wiki/ARC_Raiders
  - https://gamerant.com/arc-raiders-config-file-fov-cheat-unreal-engine-console-exploit-fixed/
  - https://pastebin.com/J5uFvn7y
  - https://www.arcraiders.com/news/ensuring-fair-play

## NARAKA: BLADEPOINT

- Anti-cheat: NEAC.
- Eseguibile cercato: `NarakaBladepoint.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: latenza, FPS medi, scatti / 1% low.
- Fonti:
  - https://www.pcgamingwiki.com/wiki/Naraka:_Bladepoint
  - https://steamcommunity.com/sharedfiles/filedetails/?id=3469028011

## Halo Infinite

- Anti-cheat: Arbiter + Easy Anti-Cheat.
- Eseguibile cercato: `HaloInfinite.exe`.
- File del gioco: l'app non li modifica.
- Effetto atteso delle impostazioni consigliate: scatti / 1% low, FPS medi, latenza.
- Fonti:
  - https://www.pcgamingwiki.com/wiki/Halo_Infinite
  - https://pastebin.com/wbMpqxPq
  - https://steamcommunity.com/app/1240440/discussions/0/4036977784141344763/
  - https://support.halowaypoint.com/hc/en-us/articles/24540901669780-Halo-Infinite-Content-Update-31-Patch-Notes

## Paladins

- Anti-cheat: Easy Anti-Cheat.
- Eseguibile cercato: `Binaries\Win64\Paladins.exe`.
- Scritto dall'app (solo se la voce esiste): `DynamicShadows=False`, `bAllowWholeSceneDominantShadows=False`, `AmbientOcclusion=False`, `DepthOfField=False`, `LensFlares=False`, `bAllowLightShafts=False`, `Bloom=False` in `{Documents}\My Games\Paladins\ChaosGame\Config\ChaosSystemSettings.ini`, `{Install}\ChaosGame\Config\ChaosSystemSettings.ini`.
- Verifica: Chiavi da fonti della community; non verificate su un'installazione reale.
- Effetto atteso delle impostazioni consigliate: scatti / 1% low, latenza.
- Fonti:
  - https://www.pcgamingwiki.com/wiki/Paladins
  - https://www.esportstales.com/paladins/how-to-increase-fps-chaossystemsettings-video-settings-launch-options

## Roblox

- Anti-cheat: Hyperion.
- Eseguibile cercato: `RobloxPlayerBeta.exe`.
- Scritto dall'app (solo se la voce esiste): `SavedQualityLevel=1` in `{LocalAppData}\Roblox\GlobalBasicSettings_13.xml`.
- Verifica: Voce SavedQualityLevel controllata su un file reale (2026-12-10); scala documentata da Roblox.
- Effetto atteso delle impostazioni consigliate: scatti / 1% low.
- Fonti:
  - https://create.roblox.com/docs/reference/engine/enums/SavedQualitySetting
  - https://devforum.roblox.com/t/allowlist-for-local-client-configuration-via-fast-flags/3966569
  - https://devforum.roblox.com/t/introducing-the-maximum-framerate-setting/2995965
  - https://devforum.roblox.com/t/an-update-on-automated-action-against-modified-clients/3640609
  - https://www.pcgamingwiki.com/wiki/Roblox
