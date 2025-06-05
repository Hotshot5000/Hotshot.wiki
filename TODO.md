Check Exit function in main menu. Remove exit from mobile menus.
Check reloading level or moving to next level doesn't cause issues.
Readd death animation for player. Done
Add descent vulkan hitscan weapon.
When application goes into background stop the level timers. Done
Add in game back button. Done
Add pause when in in game menu for singleplayer. Done
Support hot reload for game data by using web server. Game data reloads should be applied to object currently in the scene (change health points, ships speeds etc.).
Add large asteroids that function kind of like planets. They rotate but cannot be moved by ships.
Add tutorial mission as first mission.
Send game statistics to Headway Ent. Create LevelStatistics class in statistics package that contains statistics for each level event. See where users got stuck. Measure weapon loadout betweed level events and at the end of the level. Measure weapon usage rankings. Measure speed and afterburner countermeasures and reloader call count. Measure health depletion.
Make AI prioritize enemy cargo ships. Done
Add continue function for when game closes. Save load.
Change angular acceleration factors for human ships. Too hard to control.
Don't forget to test updated game resources message popup. Done
Update stacktrace.php from headway website to the latest version from local BattleStation1.
Check antialiasing/AF enabled.
Make small movements smoother. Add "mouse" acceleration taking into account previous pointer changes. Each change from previous add 10% acceleration.
Add enemy selection by long click on enemy on screen. Use arrow to show direction of enemy when offscreen. Select enemy with arrow for next enemy. No need for long press on screen.
When no enemy selected show the general direction of the enemy. Done. Still some small issues with jumping crosshair for followed ships that are outside of the screen.

Show direction from which player ship is getting hit. The direction is not from where the projectile has hit the ship but from where the launcher ship position is. Hit icons should be similar to HL. Done

Add console output text on screen. Done

Fix playSoundBasedOnDistance when in multiplayer and no playerShip yet created (also not in cutscene). Done
Fix removal of player dropped on dropped frames.

Calling close() in Client.connect() from kryonet seems to block for 7-10 minutes on iOS in selectNow(). Workaround was to comment out the close() call. Thus need to make sure the close() is called manually before a new connect() happens. Create a new Connection object instead of calling close at the end of the session, maybe?

Make hits by other player controlled ships in multiplayer also have physics enabled on impact so that the player ship gets destabilized.
One solution would be to run the physics only on the server and just have dumb clients that just set the position and the orientation coming from server.

Add HTTPS. Secure transmission to game servers somehow.

Check TestFlight out for beta testing the application. Done

Fix bug where a missile doesn't get destroyed when it destroys a player ship in multiplayer. Done

Reloader not working in multiplayer. Should support for it be added? Should we spawn munition randomly in the space? Pickups style?

Add vibration for when firing rockets changing weapons changing between enemies when being hit when being destroyed when entering exiting portals when afterburner active when big cargo ship explodes add option to disable vibration. Done

Could not get player stats when killed in mp. reflectASM not supported on roboVM. Done

Jumps in positions when in mp.

Could not connect to server message too long.

Exit to main menu from mp game and go back to join lobby. Not working anymore. Could not reproduce.

For now trust the client side position and orientation. NOT GOOD!

Check the tcp and udp message sizes. Lower the udp frame sizes coming from the server. Done

Instead of sending all modified frames with every udp message send just 1/4 of the messages every frame.

Add versioning support for MP. Some users might be on older versions and should use older servers?

Check on how to encrypt tcp and udp data in MP. This seems to be a waste of time for non-important data. All data is checked on server as the server is the master. Done

If you die in MP with fire button pressed then it stays pressed after reentering battle. Done

Piranha missiles go crazy in MP. Done

Homing rockets do not follow the enemy. ItemIds are used for followed ships. We need to use the entity id which is the server id. Done

Preload the engine in the server in order to start session right away.

Add explosions launching debris with physics, not just sprites. Done

Check waypoint sectors not overlapping. Done

Add console. Done

Map RenderWindow to Window.
DynamicCubemap handling.
Check registerHlms().
Vulkan/iOS createRenderWindow.
renderWindow->getViewport() not working.

Countermeasure material missing for metal.
Material_explosion_anim.material missing metal.

getActualDimensions() uses the texture size in GET_VIEWPORT.

jclass windowsDisplayClass = 0;
jmethodID javaWindowProc = 0;
Are used in WindowEventUtilities by ogre to redirect events to libgdx.

fillPipelineShaderStageCi crash means that lowLevel shader is fucked.

RGB8 is undefined for Vulkan and other render systems.

Check png decompression: https://github.com/richgel999/fpng

Check texture compression for normal maps etc: https://en.wikipedia.org/wiki/3Dc

Check that alpha and one minus alpha is actually called in vulkan render system. Done

Fix cubeCamera hack to update it's position every frame by doing a string comparison.

Fix renderQueueGroup issue. Why is this not working? Right now we use setRenderQueueSubGroup(1) which works somehow.

The bounding boxes for objects should be read from ship_list, weapon_list etc. This could help with getting rid of loading the whole ogre loading part at the start of the server.
WORKAROUND: getEntityAABB() done in the loading screen for ships, asteroids, etc.