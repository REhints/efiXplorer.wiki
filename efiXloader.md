`efiXloader` is an IDA Pro loader module, responsible for processing UEFI drivers within single IDA Pro instance.

![loader_1.gif](img/loader_1.gif)

## Features

### UEFI drivers entry points identification

During UEFI drivers analysis `efiXloader` identifies each driver's entry.

![loader_2.gif](img/loader_6.gif)

### Navigation between different UEFI drivers

Each UEFI driver is accessible within single IDA Pro instance for reverse-engineering.

![loader_3.gif](img/loader_3.gif)

### UEFI drivers extraction

All processed UEFI drivers are dropped into prepared folder.

![loader_4.gif](img/loader_4.gif)

### efiXplorer + efiXloader in action

All `efiXplorer` analysis capabilities can be applied to the whole UEFI firmware image.

![loader_5.gif](img/loader_5.gif)

<<<<<<< HEAD
### Dependency graph

If you run `efiXplorer` analysis on whole firmware image opened with `efiXloader`, at the end of the analysis you will see a separate window with a graph of dependencies between DXE drivers.

![dep_graph.png](img/dep_graph.png)

## Limitations

- supports only 64-bit UEFI drivers
=======
## Limitations

- only `x64` UEFI drivers is supported
- only Windows operating system is supported
>>>>>>> 78e08a633c730326ff6245b034077fb7c8ccf0d2
