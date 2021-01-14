Planck.js library does not include any rendering or graphics, however the repository includes _testbed_ which is used to run and visualize examples. In this page testbed API and usage are explained.

Please note that you don't need to use testbed to use Planck.js, you could render your world yourself or integration Planck.js with a rendering library, see [Rendering](./Rendering) page for more details.

## Testbed API

```js
// first thing you need to do is calling planck.testbed and pass your code in a callback function
// testbed will setup everything and will call your function asynchronously
planck.testbed(function(testbed) {
  // your function will be called with a testbed object
  // use testbed to setup testbed

  // set viewbox center and size
  testbed.x = 0;
  testbed.y = 0;
  testbed.width = 30;
  testbed.height = 20;

  // create a world
  var world = planck.World();

  // rest of your code
  // make sure you return the world
  return world;
});
```

## Run Testbed Code

There are three different way to run testbed scripts.

#### 1. Space

Space is an inline playground for Planck.js, it runs testbed scripts and you can use it to edit, run and share your code online. [Planck.js examples](https://piqnt.com/planck.js/) are hosted on Space. This is the easiest way to try and learn Planck.js.

#### 2. Add tesbed to your page

If you would like to run testbed directly simply add `planck-with-testbed.js` script to your HTML code and call `planck.testbed(callback)` with your code in callback. For example:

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


#### 3. Run testbed locally with live build

You normally don't need to do this, however you can run examples and testbed locally with a live build. This is helpful if you would like to work on the library.

1. Install `git` and `npm`, and clone or download this repository

1. Install npm dependencies:

        npm install

1. Run testbed and open it in your web browser (see command-line output for URL to open):

        npm run testbed
