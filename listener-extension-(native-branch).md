The **listener extension** allows a **[View](https://github.com/sudo-js/make-me-a-sandwich/wiki/view)** type Class to declare any/all of its event listeners via a hash (or collection of hashes) and have them be bound automagically. As with all **extension** objects you must extend your class 
with it, perhaps in the constructor of a subclass:

    var Foo = function(el, data) {
      this.construct(el, data);
      sudo.extend(this, sudo.extensions.listener);
      this.bindEvents();
    }

Notice the call to `this.bindEvents` in the above constructor. This is one of 
three methods exposed by the **listener extension** and the one you must call before
your event binding will take place. Though the above call is placed in the constructor
in can happen from anywhere at anytime.

###bindEvents

Expects that this object has an 'event' hash or an 'events' array (of hashes) in its
model. Each 'event hash' can be done one of three ways:

    // One
    event: {
      click: 'clicked' //or anonymous fn
    }

    // Two
    event: {
      click: {
        '.foo': 'fooClicked',
        '.bar': 'barClicked'
      }
    }

    // Three
    event: {
      click: {
        '.foo': {
          fn: 'fooClicked',
          data: {bar: 'baz'},
          capture: true // optional override default bubble phase
        }
      }
    }

####The Key is the Event Name

A DOM event name in all three forms. 

+ **Form one**: The value is either a string, which is assumed to be a method name on `this` object, or an anonymous function. In the string case the method is bound to the context of `this` object, in the function case no context manipulation occurs. Both are set as the callback in either case

+ **Form two**: The value is another object with CSS selectors as keys. This allows you to delegate the listeners to only be fired when the event target matches they key. The value of each key is the same as form one from here (a string or function). This form allows you to bind different targets for the same event via the selector delegation (only one listener is used however for efficiency). 

+ **Form three**: One more object is used here (compared to form two above) to allow custom data to be appended to the event object as well as allow capture phase to be used if desired. Notice the keys are still Event name and CSS selector.

####More on the custom data

This will be directly placed into the Event passed to 'someFunction', available like so:

    someFunction: function(event) {
      console.log(event.data.foo); // => 'bar'
    }

Very useful in situation where you want to bind an event handler to a **View**
object's **send** function (for example) and you need to specify a **sendMethod**:

    event: {
      click: {
        'btn.foo': {
          data: {sendMethod: 'handleFooClick'},
          fn: 'send'
        }
      }
    }

This would instruct the **[View](https://github.com/sudo-js/make-me-a-sandwich/wiki/view)** class to invoke it's send method, passing itself to a method named 'handleFooClick' on its parent (or parent's parent etc...).

###unbindEvents

Instruct the **View** to unbind the event(s) located in it's event(s) hash.

###rebindEvents

Sometimes the markup in the view's `el` will have changed and need new listeners to be bound. Use `rebindEvents` to ensure that any previous listeners are unbound first. 