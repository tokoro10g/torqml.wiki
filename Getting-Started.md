## Getting Started

### Installation

[[Installation|Installation]]

### Running Examples

```bash
$ git clone https://github.com/tokoro10g/torqml.git
$ cd torqml/examples/Tutorial
$ torqml main_00_minimal.qml
$ torqml main_01_property.qml
$ torqml main_02_pose.qml
$ torqml main_03_link.qml
$ torqml main_04_importmodel.qml
$ torqml main_05_cameralight.qml
$ torqml main_06_animation.qml
```

This page will describe how to create model structures and animate them using examples.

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
          transform: Transform {
             Rotate { angle: 30; axis: "0,0,1" },
             Translate { translation: "1,0,0" }
          }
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
             transform: Transform {
                Rotate { angle: 30; axis: "0,0,1" }
             }
             TQBox {
                xLength: 0.5
                yWidth: 0.3
                zDepth: 0.3
                color: "green"
                transform: Transform {
                   Rotate { angle: 30; axis: "0,0,1" }
                }
             }
          }
       }
    }
    ```
    
    ![Result](./img/result_tutorial_2.png)
    
* Saving a model QML file and importing  
    You can save constructed models into QML files (here, `MyModel.qml`), and import them to be displayed.
    
    MyModel.qml
    
    ```qml
    import TorQML 0.1
    import TorQML.Shapes 0.1
    import Qt3D 2.0
    
    TQModel {
       TQBox { }
       // ...
    }
    ```
    
    main.qml
    
    ```qml
    import TorQML 0.1
    import TorQML.Shapes 0.1
    import TorQML.Views 0.1
    
    TQBasicView {
       models: MyModel { }
    }
    ```

### Configuring Camera and Light

```qml
import Qt3D 2.0
import Qt3D.Renderer 2.0  // For Light component
import TorQML 0.1
import TorQML.Shapes 0.1
import TorQML.Views 0.1

TQBasicView {
    light: PointLight {
        position: "0,0,5"
        color: "white"
    }
    camera: TQCamera {
        viewCenter: "0,0,1"
        position: "8,8,8"
    }

// ...
```

### Configure Animation

1. Create alias properties of angles, positions, etc.  
    
    MyModel.qml
    ```qml
    import Qt3D 2.0
    import TorQML 0.1
    import TorQML.Shapes 0.1
    
    TQModel {
        property alias theta1: _theta1.angle
        property alias theta2: _theta2.angle
    
        TQBox {
            xLength: 0.5
            yWidth: 0.3
            zDepth: 0.3
            transform: Transform {
                Rotate { id: _theta1; angle: 30; axis: "0,0,1" }
            }
            TQBox {
                xLength: 1.0
                yWidth: 0.3
                zDepth: 0.3
                color: "blue"
                transform: Transform {
                    Rotate { id: _theta2; angle: 30; axis: "0,0,1" }
                }
            }
        }
    }
    ```

1. Set `dataSource` property of the model  
    You need to `import TorQML.DataSources 0.1` in the main QML.  
    Assign angle/position values in `onDataTriggered` event handler.  
    See [[Documentations|Documentations]] for the details of data sources.
    
    main.qml
    
    ```qml
    import TorQML 0.1
    import TorQML.Shapes 0.1
    import TorQML.Views 0.1
    import TorQML.DataSources 0.1
    
    TQBasicView {
        models: MyModel {
            id: model
            dataSource: TQLinearDataSource {
                onDataTriggered: {
                    model.theta1 = value_at(0) * 5
                    model.theta2 = value_at(0) * 5
                }
            }
        }
    }
    ```

1. Set frame duration with `msPerFrame` property of `TQBasicView`
    
    main.qml  
    
    ```qml
    // ...
    TQBasicView {
        msPerFrame: 20
        models: MyModel {
    // ...
    ```  
      
1. Launch TorQML  
    
    ```bash
    $ torqml main.qml
    ```
    
    Click on the play button to start animation.
    
    ![Result](./img/result_tutorial_3.png)

### Capturing Frames

Note: mp4 capture mode is currently unavailable (due to the conflict between `avconv` and `ffmpeg`)

1. Click on the capture button (camera icon) on the viewer.
2. Set preferences in the dialog, then click OK.  
![Dialog](./img/capture_window.png)
3. It will capture frames automatically.
    Image files will be saved in the specified directory.

### Need More Information?

* [[Documentations|Documentations]]
* [Qt Quick QML Documentation](http://doc.qt.io/qt-5/qtqml-index.html)
* [Qt3D Documentation](http://doc.qt.io/qt-5/qt3d-index.html)
