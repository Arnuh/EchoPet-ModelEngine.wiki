Basic information about what each configuration option is, can be found on the original [EchoPet Wiki](https://github.com/Arnuh/EchoPet/wiki/Config.yml#pets-section)

The example config will show kindletronsr and scarecrow which can be found at the [Model Engine Wiki](https://github.com/Ticxo/Model-Engine-Wiki/blob/master/README.md#demo)

To add more pets from model engine, add to the list under `pets.<type>` with the `<type>` being the model name.

Note: By default, `pets.<type>.allow.ride` is false and has to be manually set to true for models that have a [mounting point](https://github.com/Ticxo/Model-Engine-Wiki/wiki/Making-your-first-model#driver--passenger-points). The `Ride` Pet data will automatically be added to the Pet DataMenu if such mounting point is found.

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
      hat: true
      ride: false
    force:
      hat: false
      ride: false
  scarecrow:
    enable: true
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
      hat: true
      ride: false
    force:
      hat: false
      ride: false
```