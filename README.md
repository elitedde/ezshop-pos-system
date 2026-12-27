# EZShop — Point of Sale Management System

A complete Point of Sale (POS) application built as a team project following a full Software Development Lifecycle, from requirements elicitation through design, implementation, testing, and delivery.

**Team size:** 4 · **Language:** Java · **Build:** Maven · **Database:** SQLite

## Features

- **User management** — role-based access (admin, cashier, manager) with authentication
- **Inventory management** — product catalog with barcode support, stock tracking, supplier orders
- **Sales & returns** — transaction processing, receipt generation, return handling
- **Customer loyalty** — customer cards, purchase history
- **Accounting** — balance operations, revenue/expense tracking, financial reports
- **Credit card validation** — Luhn algorithm for payment processing

## SDLC Deliverables

The full set of software engineering documents is in [`Deliverables/`](Deliverables/):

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

## Project Structure

```
Software-Engineering-project/
├── Deliverables/              # All SDLC documents (requirements, design, testing, etc.)
│   └── res/gui/               # GUI prototype screenshots
├── main/java/it/polito/ezshop/
│   ├── EZShop.java            # Application entry point
│   ├── data/                  # Domain model and data layer
│   │   ├── EZShop.java        # Business logic (EZShopInterface impl)
│   │   ├── EZShopDb.java      # SQLite persistence layer
│   │   ├── *Impl.java         # Domain objects (User, Customer, Order, ...)
│   │   └── *.java             # Interfaces
│   └── exceptions/            # Custom exception hierarchy
├── test/java/it/polito/ezshop/
│   ├── EZTests/               # Unit tests (23 test classes)
│   ├── acceptanceTests/       # End-to-end acceptance tests
│   └── utilsTest/             # Utility function tests
├── lib/ezshop-gui.jar         # GUI frontend
├── pom.xml                    # Maven build configuration
└── ezshop.db                  # SQLite database
```

## Tech Stack

Java · Maven · JUnit · SQLite · Swing (GUI)
