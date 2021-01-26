Planck.js library does not include any rendering or graphics, however the project includes _testbed_ which can be used to run and visualize your world.
In this page testbed API and usage are explained.

Please note that you don't need to use testbed to use Planck.js, you could render your world yourself or integration Planck.js with a rendering library, see [Rendering](./Rendering) page for more details.

## API

First you need to call planck.testbed and pass your code in a callback function.
This will setup everything and will call your function asynchronously.
```js
planck.testbed(function(testbed) {
  // your code
});
```

Next you need to create a world and return it.

```js
planck.testbed(function(testbed) {
  // create a world
  var world = planck.World();

  // make sure you return the world
  return world;
});
```

Your function will be called with a testbed object, you can use it to setup testbed.

```js
planck.testbed(function(testbed) {
  // set viewbox center and size
  testbed.x = 0;
  testbed.y = 0;
  testbed.width = 30;
  testbed.height = 20;
});
```

You can add a game loop callback to testbed, it will be called in each frame.

```js
planck.testbed(function(testbed) {
  testbed.step = function() {
    // code to run in each game loop
  };
});
```


## Usage

There are few different way to run testbed scripts.

#### 1. Space

[Space](https://piqnt.com/space/) is an online playground for Planck.js, it is the easiest way to run testbed scripts.
You can use it to edit, run and share your code online. [Planck.js examples](https://piqnt.com/planck.js/) are hosted on Space.

#### 2. In a web page

If you like to run testbed directly simply add `planck-with-testbed.js` script to your page, and then call `planck.testbed(callback)` with your code in callback. For example:

```html
<html><body>
  <script src="//cdn.jsdelivr.net/npm/planck-js@latest/dist/planck-with-testbed.js"></script>
  <script>
    planck.testbed(function(testbed) {
      // your testbed code
    });
  </script>
</body></html>
```

#### 3. Local with live build

You normally don't need to do this, however you can run examples and testbed locally with a live build. This is helpful if you would like to work on the library.

1. Install `git` and `npm`, and clone or download this repository

1. Install npm dependencies:

        npm install

1. Run testbed and open it in your web browser (see command-line output for URL to open):

        npm run testbed
