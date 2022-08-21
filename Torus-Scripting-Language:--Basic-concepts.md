# Basic Concepts

## Compilation

TSL source code is compiled to a byte code representation. This byte code is executed by a virtual processing unit called TPU (Torus Processing Unit). A Torus execution has multiple TPUs running at the same time. Global variables, consts, in-game data base and execution code is shared between all TPUs. You don't have to worry about memory access. Torus take care of critical sections and only one TPU is allowed to access to a critical section on a specific time.

Compilation take a long time compared to Sphere, but this speeds up execution.

## Example

This is an example of a .tscp:

    /*
     * Comment block.
    */
    
    // Single line comment.
    [RESOURCES]
    scripts/example_two.tscp
    
    [DEFNAME d_mount_items]
    mount_0xc8 = 03e9f;  // horse 1
    
    [FUNCTION f_example]
    sysmessage("Hello world!");
    
    [EOF]

## Contexts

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

Each context has different rules (and key words, you can see this in [Key words](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Key-words)).

### Resources context

This context is a list of modules Torus need to load and compile. You can divide your source code on different directories and each directory can has a Resources context including the modules of this directory.

More info in [Resources context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Resources)

### Defname context

This context acts like a namespace where a set of const globals are defined. A defname can depend on other defnames.

More info in [Defname context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Defname)

### Dialog context

This context defines the View layer of a dialog (a window showed in game to interact with).

More info in [Dialog context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Dialog)

### ButtonEvents context

This context defines the Controller layer of a dialog.

More info in [ButtonEvents context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-ButtonEvents)

### Function context

This context defines a specific user defined procedure or function.

More info in [Function context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Function)
 
### Typedefs context

Its a list of types.

More info in [Typedefs context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Typedefs)

### Book context

This context defines a Book.

More info in [Book context](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Context-Book)

### EOF context

This context is always empty. Needs to be placed at the end of each module.