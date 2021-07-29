We have recurring elements in all location scenes, divided into categories by empty separator GameObjects.

**[TODO: ADD HIERARCHY PIC]**

## Table of Contents
- [Manager prefabs](#Manager-prefabs)
- [Lighting](#Lighting)
- [Gameplay logic](#Gameplay-logic)
- [Environment](#Environment)

### Manager prefabs
In this category we have some prefabs that act as global managers, who are generally necessary to play the game, and only exist in one copy.

Many of these managers rely on an event (see [Event System](https://github.com/UnityTechnologies/open-project-1/wiki/Event-system)) called OnSceneReady, which is fired by the SceneLoader script present in the scene PersistentManagers

**Music player** fires an event on an [AudioCueEventChannel](https://github.com/UnityTechnologies/open-project-1/wiki/Event-system) to notify the AudioManager (present in the PersistentManagers scene) to play the music associated to the current location.