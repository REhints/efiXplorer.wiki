# Features summary table

| Feature name | 32-bit | 64-bit |
| --- | --- | --- |
| Boot Services | + | + |
| Runtime Services | + | + |
| SMM services | - | + |
| PEI Services | + | - |
| Protocols | + | + |
| GUIDS | + | + | 
| Loader | - | + |
| Dependency graph | - | + |

## Identify available Boot Services automatically

Annotate Boot Services calls in assembly code automatically

![bs](https://github.com/binarly-io/efiXplorer/blob/master/pics/loader_2.gif)

## Identify available Runtime Services automatically

Annotate Runtime Services calls in assembly code automatically

![rt](https://github.com/binarly-io/efiXplorer/blob/master/pics/efiXplorer_new_3.gif)

## Identify available SMM services automatically

Annotate SMM Services calls in assembly code automatically

![efiXplorer_new_6](https://github.com/binarly-io/efiXplorer/blob/master/pics/efXplorer_new_6.gif)

## Identify available PEI services automatically

Annotate PEI Services calls in assembly code automatically

![efiXplorer_new_6](https://github.com/binarly-io/efiXplorer/blob/master/pics/efXplorer_new_7.gif)


## Identify available EFI Protocols automatically

* Build the list of EFI Protocols firmware consumes and installs

![protocols](https://github.com/binarly-io/efiXplorer/blob/master/pics/efiXplorer_new_4.gif)

## Identify known EFI GUID's

* Build the list of identified EFI GUID's (including protocol names for known GUIDS)

![guids](https://github.com/binarly-io/efiXplorer/blob/master/pics/efiXplorer_new_5.gif)

# efiXloader Key features

* `efiXloader` is an IDA Pro loader module, responsible for processing UEFI drivers within single IDA Pro instance.

![loader_1.gif](https://github.com/binarly-io/efiXplorer/blob/master/pics/loader_1.gif)

## UEFI drivers entry points identification

* During UEFI drivers analysis `efiXloader` identifies each driver's entry.

![loader_2.gif](https://github.com/binarly-io/efiXplorer/blob/master/pics/loader_6.gif)

## Navigation between different UEFI drivers

* Each UEFI driver is accessible within single IDA Pro instance for reverse-engineering.

![loader_3.gif](https://github.com/binarly-io/efiXplorer/blob/master/pics/loader_3.gif)

## UEFI drivers extraction

* All processed UEFI drivers are dropped into prepared folder.

![loader_4.gif](https://github.com/binarly-io/efiXplorer/blob/master/pics/loader_4.gif)

## efiXplorer + efiXloader in action

* All `efiXplorer` analysis capabilities can be applied to the whole UEFI firmware image (instead of reverse-engineering each single executable in a separate IDA session)

![loader_5.gif](https://github.com/binarly-io/efiXplorer/blob/master/pics/loader_5.gif)

## SMI handlers identification within the whole firmware

![loader_5.gif](https://github.com/binarly-io/efiXplorer/blob/master/pics/loader_7.gif)

## Dependency graph between DXE drivers

In conjunction with the loader, efiXplorer can build a dependency graph between DXE drivers based on protocols usage.

![graph.png](https://github.com/binarly-io/efiXplorer/blob/master/pics/graph.png)
