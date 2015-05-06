## Getting Started

### Installation

[[Installation|Installation]]

### Running an Example

```bash
$ git clone https://github.com/tokoro10g/torqml.git
$ cd torqml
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

* You need to `import` these modules:
   * `TorQML 0.1` : Provides `TQModel`
   * `TorQML.Shapes 0.1` : Provides Shapes (e.g. `TQBox`, `TQCylinder`, etc.)
   * `TorQML.Views 0.1` : Provides `TQBasicView`
* The `TQBasicView` displays models in the `models` property
* Save this as a QML file (`poyo.qml`)
* `$ torqml poyo.qml` to execute

![Result](./img/result_minimum.png)

### Building Model Structure

* Setting shape properties

``` qml
TQModel {
   TQBox {
      // Dimensions
      xLength: 1.0
      yWidth: 0.3
      zDepth: 0.3
      color: "green" // Hex format is also allowed: "#00FF00"
   }
}
```

![Result](./img/result_tutorial_1.png)

Some of the predefined shapes have extra properties (e.g. `radius`, `length`).
See [[Documentations|Documentations]] for details.

* Rotations and translations  
  You need to `import` a module `Qt3D 2.0`.
  For better understanding, learning about coordinate transformations is recommended.

``` qml
TQModel {
   TQBox {
      xLength: 0.5
      yWidth: 0.3
      zDepth: 0.3
      transform: [
         Rotation3D { angle: 30; axis: "0,0,1" },
         Translation3D { translate: "1,0,0" }
      ]
   }
}
```

* Describing linked structures using nested structures

``` qml
TQModel {
   TQBox {
      xLength: 0.5
      yWidth: 0.3
      zDepth: 0.3
      TQBox {
         xLength: 1.0
         yWidth: 0.3
         zDepth: 0.3
         color: "blue"
         transform: [
            Rotation3D { angle: 30; axis: "0,0,1" }
         ]
         TQBox {
            xLength: 0.5
            yWidth: 0.3
            zDepth: 0.3
            color: "green"
            transform: [
               Rotation3D { angle: 30; axis: "0,0,1" }
            ]
         }
      }
   }
}
```

![Result](./img/result_tutorial_2.png)

* 

### Setting Camera and Light

### Configure Animation

