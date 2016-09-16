Generates a random level for the set amount of columns and/or rows. When these are not passed by the parameters. The full map will be filled with random blocks.

Examples:
~~~~
robotArm.randomLevel(); // Generates a 10x7 map of blocks
~~~~

~~~~
robotArm.randomLevel(5); // Generates a 5x7 map of blocks
~~~~

~~~~
robotArm.randomLevel(null, 2); // Generates a 10x2 map of blocks
~~~~