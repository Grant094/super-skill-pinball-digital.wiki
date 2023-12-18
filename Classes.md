This page will contain the design of classes and subclasses for a pin.

## Classes

```mermaid
classDiagram
  class Coordinates {
    +x-coord
    +y-coord
  }
  class Feature {
    +Coordinates coord
    +bool enterableFromAbove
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
    +Coordinates coord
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
  class Score {
    +increase(int amount)
  }
  class Game {
    +int nudgesUsed
    +int round
    +Roll roll
    +tilt()
  }
  class Roll
```