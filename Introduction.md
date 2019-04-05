Let us consider a [Game Loop](http://gameprogrammingpatterns.com/game-loop.html) pattern like this:

```c
input();
update();
draw();
```

Here, the `input` function reads the user inputs, the `update` function handles the business rules, and `draw` renders everything to screen.
Most of the times, during the development process, we want to modify the behaviour of our objects, but we do not want to change and recompile C++ code everytime this happens. The best solution would be attaching a script, runnable at runtime, to our objects. In order to do that, we will need to load the scripts and feed them to a Python interpreter.

We can create a python interpreter simply by instantiating the `pyspot::Interpreter` class, which by default will add the `<cwd>/script/` folder to its include paths:

```c
#include <pyspot/Interpreter.h>

namespace pst = pyspot;

pst::Interpreter interpreter;
```


Now, consider a really simple `hello.py` script, containing two methods:

```python
#!/usr/bin/python

def say_hello():
	return “Hello!”

def say_hello_to( name ):
	return “Hello %s!” % name
```

We can import it as a python module just by instantiating a `pyspot::Module`, thus we can easily call its methods by means of `Module::Invoke`.

```c++
pst::Module hello { "hello" };
pst::Object result { hello.Invoke( "say_hello" ) };
```

Cool, isn’t it?

But how do we feed parameters to the `say_hello_to` method?
The python interpreter expects an `args` parameter as a python tuple
so, in this specific case, we need to construct a tuple containing a single python string. With pyspot that is super easy:

```c
pst::String name { "Amrik" };
pst::Tuple args { name };
pst::Object result { hello.Invoke( "say_hello_to", args ) };
```

As you may already have noticed, the return type of a python function is a `pyspot::Object` (aka python object handle). It is up to you to know the exact type returned by a specific python method, and reinterpret the result in the right way.

# Example

So, what if we want to make a script for water drops? We would really like to write something like this in a file called `drop.py`:

```py
#!/usr/bin/python
import sunspot

CLOUD_Y    = 128.0
GROUND_Y   =   0.0
DROP_SPEED =  42.0

def init( drop ):
	drop.transform.position.y = CLOUD_Y

def update( drop, delta ):
	drop.transform.position.y -= DROP_SPEED * delta
	if drop.transform.position.y <= GROUND_Y:
		drop.enabled = false
```

Here, `drop` and `delta` represent objects passed from our engine, but Python accepts only python objects as function arguments, so we must create our custom python modules, actually implemented with C/C++ code. We will need modules for components, entities, and every part of the engine we want to expose as API for the scripts. Oh my gosh, this sounds like a ton of work.

Hang loose! PySpot has some super cool scripts which can generate these classes for you from simple json descriptions.
Go on, [generate your extension](https://github.com/Fahien/pyspot/wiki/Extension-Generator)!
