# EZShop

We built a point-of-sale system in a team of four. It tracks stock, sales, returns and customer loyalty points in SQLite.

## Following a sale through the system

The [requirements](Deliverables/RequirementsDocument.md) describe what the cashier can do. The [design document](Deliverables/DesignDocument.md) maps those operations to Java interfaces and sequence diagrams. The [implementation](main/java/it/polito/ezshop/data/EZShop.java) and [integration test report](Deliverables/IntegrationAPITestReport.md) show how we handled those operations in code.

## Build and test

Use JDK 8 and Maven. Keep the bundled GUI jar in `lib/`. Run the following from the repository root in a disposable checkout, since tests may change the local database.

```sh
mvn clean test
```

Check the test count in the Maven output against the [test sources](test/java/it/polito/ezshop/). Some filenames fall outside Maven's default test patterns.

## Project documents

| Document | Description |
|----------|-------------|
| [Requirements](Deliverables/RequirementsDocument.md) | Stakeholders, context diagram, use cases, scenarios, glossary |
| [Design](Deliverables/DesignDocument.md) | Architecture, class diagrams, sequence diagrams, design patterns |
| [Design Assessment](Deliverables/DesignAssessmentDocument.md) | Structural analysis, complexity metrics, dependency evaluation |
| [GUI Prototype](Deliverables/GUIPrototype.md) | Wireframes and navigation map |
| [Estimation](Deliverables/Estimation.md) | Effort estimation with COCOMO and function points |
| [Unit Test Report](Deliverables/UnitTestReport.md) | Black-box and white-box test cases, coverage analysis |
| [Integration & API Test Report](Deliverables/IntegrationAPITestReport.md) | Integration strategy, API test cases |
| [Dashboard](Deliverables/DashBoard.md) | Project metrics and quality indicators |
| [TimeSheet](Deliverables/TimeSheet.md) | Hours tracking across project phases |
