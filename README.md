# Employee Management System — Project Deliverables

This repository contains the complete deliverables for the **Employee Management System** Java desktop application, including source code, GUI form definitions, serialized data stores, static assets, and build configuration files.

---

## 1. Source Code (`src/`)

All Java source packages and UI definitions required to compile and run the application:

* **Entry Point (`src/main/`)**
  * `main.java` — Launches the application workflow.
* **Domain Models (`src/model/`)**
  * `Employee.java` — Base abstract/parent employee entity.
  * `FullTimeEmployee.java` — Full-time employee specialization.
  * `PartTimeEmployee.java` — Part-time employee specialization.
  * `EmployeeType.java` — Enumeration of supported employment types.
  * `Department.java` — Department entity model.
* **Business Logic & Services (`src/Service/`)**
  * `AuthService.java` — User authentication handling.
  * `EmployeeManager.java` — Core employee CRUD and lookup operations.
  * `DepartmentManager.java` — Department creation and management logic.
* **Validation (`src/Validation/`)**
  * `Validator.java` — Input and data integrity validation rules.
* **Persistence Layer (`src/files/`)**
  * `FileHandler.java` — Binary object serialization and deserialization (`save` / `load`).
* **Graphical User Interface (`src/gui/`)**
  * `AppTheme.java` — Centralized Swing styling, colors, and UI constants.
  * `LoginFrame.java` — Authentication window.
  * `MainFrame.java` & `DashboardFrame.java` — Primary navigation and dashboard containers.
  * `AddEmployeePanel.java` — Form view for adding new employees.
  * `ViewEmployee.java` & `ViewEmployee.form` — Tabular/detailed employee viewer and NetBeans form layout.
  * `SearchPanel.java` & `SearchPanel.form` — Employee search interface and NetBeans form layout.
  * `UpdatePanel.java` & `UpdatePanel.form` — Employee record modification interface and NetBeans form layout.
  * `DepartmentPanel.java` — Department management interface.
  * `PlaceholderPanel.java` — Default view container.
* **UI Assets (`src/images/`)**
  * `search.png` — Search action icon.
  * `user-profilee.jpg` — User profile avatar asset.

---

## 2. Data Storage (`data/`)

Pre-configured serialized binary storage files used for local persistence:

* `data/employees.ser` — Serialized `ArrayList` of employee records.
* `data/departments.ser` — Serialized `ArrayList` of department records.

---

## 3. Build & Project Configuration

Files required to reproduce the build and package the executable JAR:

* `build.xml` — Apache Ant build script.
* `manifest.mf` — JAR manifest configuration.
* `nbproject/` — Apache NetBeans project metadata (`project.xml`, `project.properties`, `build-impl.xml`, `genfiles.properties`).
* `.gitignore` — Version control exclusion rules.