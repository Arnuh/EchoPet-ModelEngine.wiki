Basic information about what each configuration option can be found on the original [EchoPet Wiki](https://github.com/Arnuh/EchoPet/wiki/Config.yml#pets-section)

The example config will show kindletronsr and scarecrow which can be found at the [Model Engine Wiki](https://github.com/Ticxo/Model-Engine-Wiki/blob/master/README.md#demo)

To add more pets from model engine, add to the list under `pets.<type>` with the `<type>` being the model name.

```
pets:
  kindletronsr:
    enable: true
    tagVisible: true
    defaultName: Kindletron Senior
    interactMenu: true
    startFollowDistance: 6
    stopFollowDistance: 2
    teleportDistance: 10
    followSpeedModifier: 1
    walkSpeed: 0.37
    rideSpeed: 0.2
    flySpeed: 0.5
    jumpHeight: 0.6
    ignoreFallDamage: true
    canFly: false
    allow:
      riders: true
  scarecrow:
    enable: false
    tagVisible: true
    defaultName: Scarecrow Test
    interactMenu: true
    startFollowDistance: 6
    stopFollowDistance: 2
    teleportDistance: 10
    followSpeedModifier: 1
    walkSpeed: 0.37
    rideSpeed: 0.2
    flySpeed: 0.5
    jumpHeight: 0.6
    ignoreFallDamage: true
    canFly: false
    allow:
      riders: true
```