## Documentations

### Predefined Shapes

#### Primitives
* Defaults
```qml
// Base component
TQPrimitive {
  // Dimensions
  xLength: 1.0     // x, length
  yWidth: 1.0      // y, width
  zDepth: 1.0      // z, depth

  // Set this true to assume the center of the shape as an origin.
  centered: false

  // Appearance
  texture: ""
  color: "red"
}
```
* Box
```qml
TQBox {
  xLength: 0.5
  yWidth: 0.1
  zDepth: 0.1
}
```
* Cylinder
```qml
TQCylinder {
  length: 0.5
  radius: 0.5 // alias for yWidth and zDepth
}
```
* Cone
```qml
TQCone {
  length: 0.5
  radius: 0.5 // alias for yWidth and zDepth
}
```
* Sphere
```qml
TQSphere {
  radius: 0.5 // alias for xLength, yWidth and zDepth
}
```
* Torus
```qml
TQTorus {
  radius: 0.5
}
```

#### Composites
* Axis
* Coordinate
* Grid
