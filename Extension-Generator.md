> Deprecated! You can generate an extension using a simple annotation with [Pywrap](https://github.com/Fahien/pywrap)!

We can use the *PySpot extension generator* to create *extensions*. For extension, I mean a Python module, implemented in C/C++, that we could import in our scripts. Looking again at the example in the [introduction](https://github.com/Fahien/pyspot/wiki/Introduction), the extension name would be *sunspot*, and it should contain definitions for an *entity* class (the drop), containing a *transform*, with a *position*. Here is how we can define it.

```
extension
├─ Sunspot.json
├─ component
│  └─ Transform.json
├─ entity
│  └─ Entity.json
└─ math
   └─ Vec3.json
```

`Sunspot.json`

```json
{
	"import": [],
	"name": "Sunspot",
	"methods": [],
	"components": [
		"entity::Entity",
		"component::Transform",
		"math::Vec3"
	]
}

```

`Vec3.json`

```json
{
	"namespace": "math",
	"name": "Vec3",
	"members": [
		{
			"name": "x",
			"type": "float"
		},
		{
			"name": "y",
			"type": "float"
		},
		{
			"name": "z",
			"type": "float"
		}
	]
}
```

`Transform.json`

```json
{
	"namespace": "component",
	"name": "Transform",
	"members": [
		{
			"name": "position",
			"type": "math::Vec3"
		}
	]
}
```

`Entity.json`

```json
{
	"namespace": "entity",
	"name": "Entity",
	"members": [
		{
			"name": "transform",
			"type": "component::Transform"
		}
	]
}
```

Then you just need to run the generator scripts, choosing the target python version, either 2 or 3.

```bash
# Extension.h
> python generate-extension.py {2|3} <Extension.json> -h <output/directory/Extension.h>

# Estension.cpp
> python generate-extension.py {2|3} <Extension.json> <output/directory/Extension.cpp>

# Component.h
> python generate-component.py {2|3} <Extension name> <Component.json> <output/directory/Component.h>
```

However, under the `cmake` folder, there is a very handful module: `ExtensionGenerator.cmake`. You can include it in your cmake project and call the `generate_extension` macro which will generate these files adding their names to a list (`EXTENSION_SOURCES`) that you can add to your [target sources](https://cmake.org/cmake/help/v3.1/command/target_sources.html). Remember to set `PST_SCRIPT_DIR` for the Extension Generator, otherwise it will not find the python scripts.
```cmake
set(EXTENSION_DIR ${CMAKE_CURRENT_SOURCE_DIR}/extension)
set(EXTENSION_NAME Sunspot)
set(PST_SCRIPT_DIR ${CMAKE_CURRENT_SOURCE_DIR}/pyspot/script)

include(ExtensionGenerator)
generate_extension(${EXTENSION_DIR} ${EXTENSION_NAME})

list(APPEND SUNSPOT_SOURCES ${EXTENSION_SOURCES})
```
When you attempt to build your cmake project, the following files will be generated for you.

```
build
├─ include
│  └─ sunspot
│     ├─ component
│     │  └─ Transform.h
│     ├─ entity
│     │  └─ Entity.h
│     ├─ extension
│     │  └─ Sunspot.h
│     └─ math
│        └─ Vec3.h
└─ src
   └─ sunspot
      └─ extension
         └─ Sunspot.cpp
```
