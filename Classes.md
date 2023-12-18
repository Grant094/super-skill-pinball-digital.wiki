This page will contain the design of classes and subclasses for a pin.

## Classes

```mermaid
classDiagram
  class Feature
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
  class Box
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