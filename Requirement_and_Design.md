# ISO 15939 Software Measurement Simulator

A Java Swing desktop application that walks the user through the five core
activities of the ISO/IEC 15939 measurement process: collecting profile
information, defining the measurement scope, planning the dimensions/metrics,
collecting raw values, and analysing the resulting scores.

---

## 1. Requirements

### 1.1 Functional Requirements

- The application is structured as a **5-step wizard** with the order
  *Profile → Define → Plan → Collect → Analyse*.
- **Step 1 (Profile)** captures the user's *username*, *school* and *session
  name*. The user cannot move to the next step until every field is filled in;
  missing fields are reported with plain-language messages that say exactly
  what is required.
- **Step 2 (Define)** lets the user pick exactly one *quality type*
  (Product / Process), one *mode* (Health / Education, with Custom planned as
  a bonus) and one *scenario*. Single-selection is enforced through Swing
  components that naturally allow only one option to be active at a time
  (radio buttons / single-selection combo boxes).
- **Step 3 (Plan)** displays the dimensions and metrics belonging to the
  selected scenario as a **read-only table**, including the dimension name
  with its coefficient, and per metric: name, coefficient, direction
  ("Higher is better" / "Lower is better"), valid range and unit.
- **Step 4 (Collect)** shows pre-defined raw values for each metric and
  automatically computes a **score in the [1.0, 5.0] interval** rounded to the
  nearest 0.5, using the formulas in section 4.5.
- **Step 5 (Analyse)** presents three pieces of output:
  1. A weighted average per dimension, visualised with `JProgressBar` (or a
     custom-painted bar).
  2. A **radar chart** drawn with Java 2D Graphics (bonus).
  3. A **gap analysis** that highlights the lowest-scoring dimension, its
     gap value (`5.0 − score`), a quality label
     (Excellent / Good / Needs Improvement / Poor) and a short improvement
     message.
- A **step indicator** is permanently visible at the top of the window. It
  highlights the active step, marks completed steps with a check mark, and
  uses the labels Profile → Define → Plan → Collect → Analyse.
- At least **two modes** are supported, and each mode contains **at least two
  scenarios**.

### 1.2 Non-Functional Requirements / Constraints

- Built on **Java SE 17+** with the **Swing** GUI toolkit only.
- **No third-party libraries** are used; everything relies on the standard
  Java SE library (`javax.swing`, `java.awt`, `java.util`, ...).
- The project must **compile and run from the command line** through `javac`
  and `java`, with no IDE-specific configuration.
- Scenario data is **hard-coded inside Java classes** — no file or database
  I/O is required.
- The codebase follows **OOP principles** (encapsulation, inheritance,
  polymorphism) and a clear **MVC separation**.

---

## 2. Design

### 2.1 Architectural Pattern — MVC

```
model       → data classes, score calculation logic, hard-coded scenario data
view        → Swing panels, step header, radar painter
controller  → wizard flow management and step transitions
```

The view layer never touches scenario data directly. Panels read from and
write to the `MeasurementSession` object through the controller, so the
domain logic stays independent of the GUI and remains unit-testable.

### 2.2 Module Layout

```
src/
├── Main.java
├── model/
│   ├── QualityType.java          (enum  — PRODUCT / PROCESS)
│   ├── Mode.java                 (enum  — HEALTH / EDUCATION  [+ CUSTOM bonus])
│   ├── Metric.java               (abstract base class)
│   ├── MaximizingMetric.java     ("higher is better" — score grows with value)
│   ├── MinimizingMetric.java     ("lower is better"  — score shrinks with value)
│   ├── Dimension.java            (a named, weighted group of metrics)
│   ├── Scenario.java             (a named, mode-bound group of dimensions)
│   ├── MeasurementSession.java   (user input + selections of the current run)
│   ├── ScenarioCatalog.java      (hard-coded scenario data, indexed by mode)
│   └── ScoreUtils.java           (clamp + round-to-nearest-half helpers)
├── controller/
│   ├── StepNavigator.java        (interface — goNext / goBack / goTo)
│   └── WizardManager.java        (implements StepNavigator, owns the flow)
└── view/
    ├── StepView.java             (interface — onEnter() lifecycle hook)
    ├── AppFrame.java             (top-level JFrame, hosts the CardLayout)
    ├── StepHeader.java           (numbered steps with active / done states)
    ├── ProfilePanel.java         (Step 1)
    ├── DefinePanel.java          (Step 2)
    ├── PlanPanel.java            (Step 3)
    ├── CollectPanel.java         (Step 4)
    ├── AnalysePanel.java         (Step 5)
    └── RadarPainter.java         (Graphics2D radar chart — bonus)
```

### 2.3 Domain Model — Class Diagram

```mermaid
classDiagram
    class Metric {
        <<abstract>>
        #name : String
        #coefficient : int
        #minValue : double
        #maxValue : double
        #unit : String
        #value : double
        +getScore() double
        +getDirectionLabel() String
    }

    class MaximizingMetric {
        +getScore() double
        +getDirectionLabel() String
    }

    class MinimizingMetric {
        +getScore() double
        +getDirectionLabel() String
    }

    class Dimension {
        -name : String
        -coefficient : int
        -metrics : List~Metric~
        +addMetric(m)
        +getWeightedScore() double
    }

    class Scenario {
        -name : String
        -mode : Mode
        -dimensions : List~Dimension~
        +addDimension(d)
        +getWeakestDimension() Dimension
    }

    class MeasurementSession {
        -username : String
        -school : String
        -sessionName : String
        -qualityType : QualityType
        -mode : Mode
        -scenario : Scenario
        +isProfileFilled() boolean
        +isScopeChosen() boolean
    }

    class ScenarioCatalog {
        -byMode : Map~Mode, List~Scenario~~
        +listFor(mode) List~Scenario~
    }

    class ScoreUtils {
        <<utility>>
        +clamp(value, lo, hi) double
        +roundToHalf(score) double
    }

    class StepNavigator {
        <<interface>>
        +goNext()
        +goBack()
        +goTo(index)
    }

    class WizardManager {
        -session : MeasurementSession
        -catalog : ScenarioCatalog
        -current : int
        -steps : List~StepView~
        +bindUi(frame)
        +start()
    }

    class StepView {
        <<interface>>
        +onEnter()
    }

    class AppFrame {
        +build()
    }

    Metric <|-- MaximizingMetric
    Metric <|-- MinimizingMetric
    Dimension "1" *-- "many" Metric
    Scenario "1" *-- "many" Dimension
    MeasurementSession --> Scenario
    ScenarioCatalog --> Scenario
    WizardManager ..|> StepNavigator
    WizardManager --> MeasurementSession
    WizardManager --> ScenarioCatalog
    WizardManager --> StepView
    AppFrame --> WizardManager
    Metric ..> ScoreUtils
```

### 2.4 OOP Design Decisions

- **Inheritance.** `MaximizingMetric` and `MinimizingMetric` both extend the
  abstract `Metric` class. The base class holds the shared state (name,
  coefficient, range, unit, value) and the subclasses only differ in *how*
  they map a raw value to a 1–5 score.
- **Polymorphism.** `Metric.getScore()` is declared abstract and overridden
  in each subclass, so `Dimension.getWeightedScore()` can iterate over a
  `List<Metric>` and call `getScore()` without ever checking the concrete
  type — the right formula is dispatched at runtime.
- **Encapsulation.** All fields are `private` (or `protected` only where
  subclasses genuinely need them) and exposed through getters/setters; the
  GUI layer never reaches into a model object's internals directly.
- **Interfaces.** `StepNavigator` defines the navigation contract and lets
  views ask the controller to move forward/back without depending on its
  concrete class. `StepView` defines an `onEnter()` lifecycle hook that
  every step panel implements so the controller can refresh data right
  before a panel becomes visible.
- **Utility class.** `ScoreUtils` holds the clamp + round-to-half logic in
  one place so both metric subclasses use exactly the same numerical
  behaviour, and the rule is easy to test or change in isolation.

### 2.5 Score Computation

For a metric with raw value `v`, lower bound `min`, upper bound `max`:

```
Higher is better  →  score = 1 + (v − min) / (max − min) × 4
Lower  is better  →  score = 5 − (v − min) / (max − min) × 4
```

The result is then clamped to `[1.0, 5.0]` and rounded to the nearest `0.5`
inside `ScoreUtils`. The dimension-level aggregate is the coefficient-weighted
average of its metric scores:

```
dimensionScore = Σ(metricScore × metricCoefficient) / Σ(metricCoefficient)
```

### 2.6 Collections Usage

- `List<Metric>` inside `Dimension`, `List<Dimension>` inside `Scenario`,
  `List<StepView>` inside `WizardManager` — all backed by `ArrayList`.
- `Map<Mode, List<Scenario>>` inside `ScenarioCatalog` — backed by
  `HashMap`/`EnumMap` so lookups by mode are O(1).

### 2.7 Wizard Flow

`AppFrame` builds a `CardLayout`-based container, registers one card per
step panel, and hands control to `WizardManager`. Every time the user
presses *Next*, the manager validates the current step against the
`MeasurementSession` (e.g. `isProfileFilled()` for Step 1,
`isScopeChosen()` for Step 2), advances the card, and notifies the
incoming panel through `StepView.onEnter()` so it can refresh itself with
the latest selection.
