## Rendering and Simulation

Planck.js library does not include any graphics by default. For development and debugging you can use [Testbed](./Testbed) provided with the library. For production you can use an existing integration or create a new one.

To create a renderer or integrate with a rendering library you need to:
- Advance physics simulation by calling `world.step(timeStep)` in each frame
- Iterate over world entities to draw or update them
- Optionally listen to world events for objects which are removed simulation and remove them from rendering


```js
  var world = planck.World();

  // Rendering function
  function render() {
    // Iterate over bodies and fixtures
    for (var body = world.getBodyList(); body; body = body.getNext()) {
      for (var fixture = body.getFixtureList(); fixture; fixture = fixture.getNext()) {
        // Draw or update fixture
      }
    }
  }

  // Fixture removal listener
  world.on('remove-fixture', function(fixture) {
    // Remove fixture from UI if required
  });

  // Game loop
  function loop() {
    // In each frame call world.step with fixed timeStep
    world.step(1 / 60);

    // Request a new frame
    window.requestAnimationFrame(loop);
  }

  // Start game loop
  loop();
```

### Pixels and Coordinate Systems
Planck.js uses MKS (meters, kilograms, and seconds) units and
radians for angles, however rendering is done in pixels.
So you need to transformation world geometry into screen and vice versa.

You should consider using MKS units in your game code and find a scale to convert
to pixels when you render. This will simplify your game logic and reduce
the chance for errors since the rendering conversion can be isolated to
a small amount of code.

If you use a conversion factor, you should try tweaking it globally to
make sure nothing breaks. You can also try adjusting it to improve
stability.

## Integration Projects

 - [notchris/phaser3-planck](https://github.com/notchris/phaser3-planck) Phaser 3 Planck.js Plugin by Chris McGrane
 - [RealPeha/planck-renderer](https://github.com/RealPeha/planck-renderer)
 - [Phaser 3 with Planck.js](https://www.emanueleferonato.com/2019/10/12/use-box2d-physics-in-your-phaser-3-projects-with-planck-js-javascript-physics-engine/) by Emanuele Feronato
