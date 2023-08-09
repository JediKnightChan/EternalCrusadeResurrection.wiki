# Most interesting bugs and issues from our development experience

- [Root motion replication problems in 5.1 (5.1 Engine problem)](https://forums.unrealengine.com/t/melee-horrible-server-to-non-owning-client-position-replication/1191124/3)
- [Unusual port forwarding arg in Docker for UE dedicated server (-p 7777:7777/udp)](https://forums.unrealengine.com/t/ue4-dedicated-server-docker-cant-set-up-port-forwarding/1205722/2)
- [How to compile OnlineSubsystemEOS for Linux (Copypaste to project Plugins, add changes for Linux support)](https://forums.unrealengine.com/t/how-to-compile-onlinesubsystemeos-for-linux/1204089/2)
- [Windows Server dedicated server freezes after several minutes of gameplay, when text in console is selected or console is not focused (disable Quickedit mode in cmd)](https://forums.unrealengine.com/t/windows-dedicated-server-freezes-in-several-minutes/1204084)
- [EOS causing game freezing in 1 hour because not updating token (change to bUseEAS=True, NativePlatformService=EOS)](https://forums.unrealengine.com/t/eos-how-to-refresh-access-token-after-i-login-it-only-works-for-2-hours-then-the-game-freezes/1163637/2)
- [Replays recoreded by client have missing / invisible / invalid / no actors (check Is Replicated checkbox on actors)](https://forums.unrealengine.com/t/replays-actors-not-visible-not-valid-when-replay-is-recorded-from-client/1254981)
- [Changed you make in DefaultEngine.ini config not applied to the actual game / Replays working in development built game, but not in shipping (delete cached configs)](https://forums.unrealengine.com/t/ue5-1-records-replays-in-the-development-built-game-but-not-in-shipping/1255079)
- [Python API k2_gather_subobject_data_for_blueprint incorrect in 5.0 and working in 5.1](https://forums.unrealengine.com/t/python-trying-to-create-subobject-in-blueprint-getting-not-valid-handles/855866/3)
- [Dedicated server destroyes projectiles (if they are not always relevant)](https://forums.unrealengine.com/t/dedicated-server-destroys-projectile-how-not-to/1214840/3)

# Tips

- There are problems with removing Gameplay Effects by handle or tags, so for infinite effects limit their stack when possible (eg if we have ability GA_Sprint, which applies infinite GE_Sprint in ActivateAbility and then removes it in EndAbility, you should limit stack of GE_Sprint to 1, aggregation by target)
- Use Steam Online Subsystem instead of EOS if you want to get out of the box number of player in session and ping to the session host