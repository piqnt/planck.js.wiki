>_This document is ported from [Box2D documentation](https://box2d.org/documentation/) with modification for Planck.js with permission from Erin Catto._

### Factories and Definitions

To create a Body or a Joint, you need to call the factory functions on World:


```js
body = world.createBody(bodyDef);
joint = world.createJoint(jointDef);
```

And there are corresponding destruction functions:

```js
world.destroyBody(body)
world.destroyJoint(joint)
```

When you create a body or joint, you need to provide a definition. These
definitions contain all the information needed to build the body or
joint. By using this approach we can prevent construction errors, keep
the number of function parameters small, provide sensible defaults, and
reduce the number of accessors.

Since fixtures (shapes) must be parented to a body, they are created and
destroyed using a factory method on Body:

```js
let fixture = body.createFixture(fixtureDef);
body.destroyFixture(fixture);
```

There is also shortcut to create a fixture directly from the shape and
density.

```js
let fixture = body.createFixture(shape, density);
```


### Implicit Destruction

Often when using Planck.js you will create and destroy many bodies, shapes,
and joints. Managing these entities is somewhat automated by Planck.js. If
you destroy a body then all associated shapes and joints are
automatically destroyed. This is called implicit destruction.

When you destroy a body, all its attached shapes, joints, and contacts
are destroyed. This is called implicit destruction. Any body connected
to one of those joints and/or contacts is woken. This process is usually
convenient. However, you must be aware of one crucial issue:

> **Caution**:
> When a body is destroyed, all fixtures and joints attached to the body
> are automatically destroyed. You must nullify any pointers you have to
> those shapes and joints. Otherwise, your program will die horribly if
> you try to use those shapes or joints later.

To help you nullify your joint pointers, Planck.js world publishes events
(`remove-joint`, `remove-fixture`, `remove-body`) that you can listen
to. Then the world object will notify you when a joint is
going to be implicitly destroyed.

Planck.js provides a callback mechanism to inform your application when
implicit destruction occurs. This gives your application a chance to
nullify the orphaned pointers. This callback mechanism is described
later in this manual.

You can add a listener that allows World to inform
you when a shape or joint is implicitly destroyed because an associated
body was destroyed. This will help prevent your code from accessing
orphaned pointers.

```js
world.on('remove-joint', function(joint) {
  // remove all references to joint.  
})
```


### User Data
The `Fixture`, `Body`, and `Joint` classes allow you to attach user data
as a void pointer. This is handy when you are examining Planck.js data
structures and you want to determine how they relate to the objects in
your game engine.

For example, it is typical to attach an actor pointer to the rigid body
on that actor. This sets up a circular reference. If you have the actor,
you can get the body. If you have the body, you can get the actor.

```js
let actor = gameCreateActor();
actor.body = myWorld.createBody({
  userData: actor
});
```

Here are some examples of cases where you would need the user data:
-   Applying damage to an actor using a collision result.
-   Playing a scripted event if the player is inside an axis-aligned box.
-   Accessing a game structure when Planck.js notifies you that a joint is
    going to be destroyed.

Keep in mind that user data is optional and you can put anything in it.
However, you should be consistent. For example, if you want to store an
actor pointer on one body, you should keep an actor pointer on all
bodies. Don't store an actor pointer on one body, and a foo pointer on
another body. Casting an actor pointer to a foo pointer may lead to a
crash.

User data pointers are null by default.

For fixtures you might consider defining a user data structure that lets
you store game specific information, such as material type, effects
hooks, sound hooks, etc.

```js
let fixture = body.createFixture({
  shape: someShape,
  userData: { materialIndex: 2},
});
```
