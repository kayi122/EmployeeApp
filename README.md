# Employee Management App - INSY8414 Assignment #3

## Overview
A multi-Activity Android application for managing employees, built with Java in Android Studio. The app demonstrates ListViews, Explicit/Implicit Intents, data passing between Activities, and a Background Service.

---

## Activities

### 1. `EmployeeRegistrationActivity` (Main/Launcher)
- Entry point of the app.
- Form to register a new employee (ID, Name, Gender, Email, Phone, Department).
- Buttons to navigate to **Employee List** and **Departments**.
- Also **starts the BackgroundMusicService** on launch.

### 2. `EmployeeListActivity`
- Displays all registered employees in a `ListView` using a custom `EmployeeListAdapter`.
- Each list item shows: **Employee ID**, **Name**, and **Department badge**.
- Clicking an item opens `EmployeeDetailActivity` via an **Explicit Intent**, passing the full `Employee` object.

### 3. `EmployeeDetailActivity`
- Displays all details of a selected employee.
- **Phone** field: Clickable `TextView` — launches the phone dialer via an **Implicit Intent** (`ACTION_DIAL`).
- **Email** field: Clickable `TextView` — launches the email app pre-filled with the employee's email via an **Implicit Intent** (`ACTION_SENDTO`).

### 4. `DepartmentActivity`
- Shows all departments in a `ListView`.
- Clicking a department navigates to `EmployeeInDepartmentDetailActivity` via an **Explicit Intent**, passing the department name.

### 5. `EmployeeInDepartmentDetailActivity`
- Displays all employees belonging to a specific department.
- Clicking an employee navigates to `EmployeeDetailActivity`.

---

## Intents Used

| Type | From → To | Data Passed |
|------|-----------|-------------|
| Explicit | `EmployeeListActivity` → `EmployeeDetailActivity` | `Employee` object (Serializable) |
| Explicit | `DepartmentActivity` → `EmployeeInDepartmentDetailActivity` | Department name (String) |
| Explicit | `EmployeeInDepartmentDetailActivity` → `EmployeeDetailActivity` | `Employee` object |
| Explicit | `EmployeeRegistrationActivity` → `EmployeeListActivity` | None |
| Explicit | `EmployeeRegistrationActivity` → `DepartmentActivity` | None |
| Implicit | `EmployeeDetailActivity` → Dialer | `tel:phoneNumber` |
| Implicit | `EmployeeDetailActivity` → Email App | `mailto:email` |

---

## Data Flow Between Activities

```
EmployeeRegistrationActivity
        |
        |-- (registers Employee) --> EmployeeDataManager (Singleton)
        |
        |-- btnViewList --> EmployeeListActivity
        |                         |
        |                         |-- (item click) --> EmployeeDetailActivity
        |                                                   |-- Phone click --> Dialer
        |                                                   |-- Email click --> Email App
        |
        |-- btnViewDepartments --> DepartmentActivity
                                         |
                                         |-- (dept click) --> EmployeeInDepartmentDetailActivity
                                                                    |
                                                                    |-- (item click) --> EmployeeDetailActivity
```

**Key:** The `Employee` class implements `Serializable`, allowing it to be passed via `Intent.putExtra()` and retrieved with `getIntent().getSerializableExtra()`.

The `EmployeeDataManager` singleton stores and provides employee data across all activities without passing the full list through intents.

---

## Background Service

**`BackgroundMusicService`** — A foreground service that:
- Runs persistently in the background while navigating between screens.
- Displays a persistent notification: *"App is running in background"*.
- Started in `EmployeeRegistrationActivity.onCreate()` using `startForegroundService()`.
- Uses `START_STICKY` to restart automatically if killed by the system.
- Demonstrates that background tasks continue uninterrupted during multi-Activity navigation.

---

## Project Structure

```
app/src/main/
├── java/com/example/employeeapp/
│   ├── Employee.java                          # Data model (Serializable)
│   ├── EmployeeDataManager.java               # Singleton data store
│   ├── EmployeeRegistrationActivity.java      # Registration form + nav hub
│   ├── EmployeeListActivity.java              # ListView of all employees
│   ├── EmployeeListAdapter.java               # Custom ArrayAdapter
│   ├── EmployeeDetailActivity.java            # Employee details + call/email
│   ├── DepartmentActivity.java                # Department list
│   ├── EmployeeInDepartmentDetailActivity.java # Employees by department
│   └── BackgroundMusicService.java            # Foreground background service
├── res/layout/
│   ├── activity_employee_registration.xml
│   ├── activity_employee_list.xml
│   ├── activity_employee_detail.xml
│   ├── activity_department.xml
│   ├── activity_employee_in_department_detail.xml
│   └── list_item_employee.xml
└── AndroidManifest.xml
```

---

## Permissions Required
- `CALL_PHONE` — for dialer intent
- `FOREGROUND_SERVICE` — for background service
- `POST_NOTIFICATIONS` — for service notification (Android 13+)
"# EmployeeApp" 
