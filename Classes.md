This page will contain the design of classes and subclasses for a pin.

## Classes

```mermaid
classDiagram
  class Coordinates {
    +x-coord
    +y-coord
  }
  class Feature {
    +Coordinates
  }
  Feature <|-- Flipper
  Feature <|-- Lane
  Lane <|-- Outlane
  Lane <|-- Inlane
  Feature <|-- Alley
  Feature <|-- Bumper
  Feature <|-- DropTarget
  Feature <|-- Spinner
  Spinner <|-- Ordered Spinner
  Spinner <|-- Unordered Spinner
  class Box {
    +Coordinates
  }
  Box <|-- Combobox
  class FeatureSet
  FeatureSet <|-- BumperSet
  FeatureSet <|-- DropTargetSet
  FeatureSet <|-- SkillshotSet
  class Zone
  class Bonus
  class BonusIndicator
  class Ball
```