# Definitions

TSL source code is divided in modules. Each module is a single file, that is divided in blocks (like sphere). We name this blocks "contexts". We have the following contexts:

- Resources
- Defname
- Dialog
- ButtonEvents
- Function
- Typedefs
- Book
- New contexts are coming...
- EOF

Each context has different rules (and keywords, you can see this in [Keywords](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Key-words)).

## Resources context

This context is a list of modules Torus need to load and compile. You can divide your source code on different directories and each directory can has a Resources context including the modules of this directory.

More info in [Resources context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Resources)

## Defname context

This context acts like a namespace where a set of const globals are defined. A defname can depend on other defnames.

More info in [Defname context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Defname)

## Dialog context

This context defines the View layer of a dialog (an interactable window).

More info in [Dialog context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Dialog)

## ButtonEvents context

This context defines the Controller layer of a dialog.

More info in [ButtonEvents context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-ButtonEvents)

## Function context

This context defines a specific user defined procedure or function.

More info in [Function context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Function)
 
## Typedefs context

Its a list of types.

More info in [Typedefs context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Typedefs)

## Book context

This context defines a Book.

More info in [Book context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Book)

## EOF context

This context is always empty. Needs to be placed at the end of each module.