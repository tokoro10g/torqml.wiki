## Getting Started

### Installation

[[Installation|Installation]]

### Running an Example

```bash
$ torqml examples/example_basic.qml
```

### Viewer GUI
![Viewer](./img/viewer_main.png)

### Minimum Code

```qml
import TorQML 0.1
import TorQML.Shapes 0.1
import TorQML.Views 0.1

TQBasicView {
   models: TQModel {
      // Display a box with default properties
      TQBox { }
   }
}
```

* You must `import` these modules:
   * `TorQML 0.1` : Provides `TQModel`
   * `TorQML.Shapes 0.1` : Provides Shapes (e.g. `TQBox`, `TQCylinder`, etc.)
   * `TorQML.Views 0.1` : Provides `TQBasicView`

### Setting Camera and Light

### Building Model Structure

* 

### Visualize


