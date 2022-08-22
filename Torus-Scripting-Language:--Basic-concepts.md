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
