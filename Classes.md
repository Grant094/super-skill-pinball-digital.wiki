This page will contain the design of classes and subclasses for a pin.

## Classes

```mermaid
classDiagram
  class Coordinates {
    +x-coord
    +y-coord
  }
  class Feature {
    +Coordinates ballCoord
    +bool enterableFromAbove = True
    +crossout()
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
    +Coordinates topLeft
    +Coordinates botRight
    +int points
    +clear()
  }
  Box <|-- Combobox
  class FeatureSet {
    +Feature[] members
    +isFilled()
    +clear()
    +activate()
  }
  FeatureSet <|-- BumperSet
  FeatureSet <|-- DropTargetSet
  FeatureSet <|-- SkillshotSet
  class Zone {
    +Feature[] members
  }
  class Bonus {
    +Coordinates topLeft
    +Coordinates botRight
    +activate()
  }
  class BonusIndicator {
    +Coordinates center
    +int radius
    +crossout()
  }
  class Ball
  class Score {
    +increase(int amount)
  }
  class Game {
    +int nudgesUsed
    +int round
    +Roll roll
    +Score score
    +int[] skillshotsAvailable
    +tilt()
    +nudge(Die die, int newValue)
  }
  class Roll {
    +Die die1
    +Die die2
  }
  class Die {
    +int value
    +nudge(int newValue)
  }
```