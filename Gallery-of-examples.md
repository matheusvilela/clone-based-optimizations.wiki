In this page we show some examples of programs, and the results that Wu's static profiler produces for them. We use the following keys in the table:

  * **C-Src**: the C program that we have analyzed. This is an actual program, i.e., the very input to the static profiler.
  * **CFG**: the Control Flow Graph (CFG) of the program converted to SSA-form. The numbers on the edges of the CFG are the static probabilities (in a range of 0 to 1) of the branches being taken.

| **C-Src** | **CFG** | **Comments** |
|:----------|:--------|:-------------|
| [![](http://homepages.dcc.ufmg.br/~fernando/images/c.jpg)](https://raw.githubusercontent.com/matheusvilela/clone-based-opts/master/doc/static-profiler-gallery/fact.c) | ![![](http://homepages.dcc.ufmg.br/~fernando/images/flowchart.jpg)](https://raw.githubusercontent.com/matheusvilela/clone-based-opts/master/doc/static-profiler-gallery/fact.png) |  **fact.c**: a simple example of a function that computes the factorial of a given number.|
| [![](http://homepages.dcc.ufmg.br/~fernando/images/c.jpg)](https://raw.githubusercontent.com/matheusvilela/clone-based-opts/master/doc/static-profiler-gallery/selectionSort.c) | ![![](http://homepages.dcc.ufmg.br/~fernando/images/flowchart.jpg)](https://raw.githubusercontent.com/matheusvilela/clone-based-opts/master/doc/static-profiler-gallery/selectionSort.png) |  **selectionSort.c**: a simple implementation of the well known selection sort algorithm.