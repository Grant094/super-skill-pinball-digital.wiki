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
    +Box[] boxes
    +fill()
    +Feature[] canHit()
  }
  Feature <|-- Flipper
  Feature <|-- Lane
  Lane <|-- Outlane
  Lane <|-- Inlane
  Feature <|-- Bumper
  Feature <|-- DropTarget
  Feature <|-- SpinnerSpace
    class Box {
    +Coordinates topLeft
    +Coordinates botRight
    +int points
    +fill()
    +clear()
  }
  Box <|-- Combobox
  class FeatureSet {
    +Feature[] members
    +areAllFilled()
    +activate()
    +clear()
  }
  FeatureSet <|-- BumperSet
  FeatureSet <|-- DropTargetSet
  FeatureSet <|-- SkillshotSet
  FeatureSet <|-- SpinnerSet
  class SpinnerSet {
    +Feature[] spaces
  }
  SpinnerSet <|-- OrderedSpinnerSet
  SpinnerSet <|-- UnorderedSpinnerSet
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
    +fill()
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