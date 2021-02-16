To create a new Unity scene from scratch and be able to play in it, you need to provide it with a few fundamental components. They are all located in the folder `/Prefabs/Gameplay`.

1. **Drag the Prefab "EditorInitializer" to the scene**  
Once you press Play this Prefab loads the necessary "manager" scenes to make the game playable. If you don't include this, the player won't be spawned when pressing Play.
2. **Drag the Prefab "CameraSystem" into the scene**  
This Prefab contains the main Camera (which includes the Cinemachine Brain component) and the main Cinemachine virtual camera, a FreeLook, which follows the player character during gameplay. The FreeLook is initially without a target, this will be provided dynamically when the game enters Play Mode.
3. **Drag the Prefab "SpawnSystem" into the scene**  
This Prefab takes care of spawning the player. In a normal game situation, it would spawn it in a specific position (entry point) depending on which scene the player is coming from. When testing individual scenes, it will spawn it in a default location (see children GameObjects).
4. **Add some geometry to walk on**  
Add a plane, or any geometry that the character can walk on. Ensure it has a collider (any), and that the default spawn location GameObject under the SpawnSystem is placed above it.
5. **Press Play**