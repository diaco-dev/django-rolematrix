# Django-RoleMetrix

> Enterprise-grade Dynamic Role & Permission Management for Django & Django REST Framework

Django-RoleMetrix is a flexible and scalable Role-Based Access Control (RBAC) framework designed for complex business applications such as Healthcare Systems, ERP Platforms, CRM Solutions, SaaS Products, and Multi-Tenant Architectures.

Unlike traditional permission systems, RoleMetrix provides dynamic control over:

* Sections (Modules)
* Actions (CRUD Operations)
* Field-Level Access
* Nested Serializer Visibility
* Frontend Permission Discovery
* API-Level Enforcement

All permissions are managed through the database, allowing administrators to configure access rules without changing application code.

---

## Why Django-RoleMetrix?

Most Django applications eventually outgrow Django's built-in permission system.

Common requirements include:

* Doctors can view medical records but not financial data
* Cashiers can access invoices but not medical history
* Managers can view reports but cannot edit records
* Users can only see specific fields within an object
* Frontend menus should automatically adapt to permissions

Django-RoleMetrix solves these challenges through a centralized permission architecture.

---

## Core Features

### Dynamic Role Management

Create and manage unlimited roles directly from the database.

Examples:

* Doctor
* Assistant Doctor
* Receptionist
* Cashier
* Manager
* Administrator

---

### Section-Based Access Control

Control access to entire application modules.

Examples:

```text
patient
finance
appointments
insurance
medical
inventory
reports
```

Permissions can be configured per role and per section.

---

### Action-Based Permissions

Granular CRUD control for every section.

Supported actions:

```text
view
create
update
delete
```

Example:

| Role    | Section | View | Create | Update | Delete |
| ------- | ------- | ---- | ------ | ------ | ------ |
| Doctor  | Patient | ✅    | ❌      | ✅      | ❌      |
| Cashier | Finance | ✅    | ✅      | ✅      | ❌      |

---

### Field-Level Security

Hide or expose specific fields based on role permissions.

Example:

```json
{
  "file_id": "P-1001",
  "medical_history": "...",
  "phone_number": "hidden",
  "balance": "hidden"
}
```

No serializer duplication required.

---

### Nested Serializer Control

Control visibility of entire nested sections.

Example:

```python
PatientDetailsSerializer
```

Contains:

```python
patient_finance
patient_contact
patient_medical
patient_appointments
```

A Doctor role may receive:

```json
{
  "patient_medical": [...],
  "patient_appointments": [...]
}
```

while:

```json
{
  "patient_finance": [...]
}
```

is automatically removed.

---

### Frontend Permission Discovery

RoleMetrix provides APIs allowing frontend applications to dynamically generate:

* Menus
* Buttons
* Forms
* Navigation
* Editable Fields

No hardcoded permissions are required in React, Vue, Angular, Flutter, or Mobile applications.

---

## Architecture

```text
Role
 │
 ├── Section Permission
 │      ├── View
 │      ├── Create
 │      ├── Update
 │      └── Delete
 │
 └── Field Access
        ├── Read
        └── Write
```

---

## Example

### Doctor Role

Allowed Sections:

```text
Patient
Medical History
Appointments
```

Blocked Sections:

```text
Finance
Accounting
```

Visible Fields:

```text
file_id
medical_history
surgery_history
```

Hidden Fields:

```text
phone_number
national_id
balance
payment_history
```

---

## API Endpoints

### Get Available Sections

```http
GET /iam/sections/
```

Response:

```json
[
  {
    "key": "patient",
    "name": "Patient"
  }
]
```

---

### Get Section Fields

```http
GET /iam/sections/{section_key}/fields/
```

Response:

```json
{
  "section": "patient",
  "fields": [
    "file_id",
    "medical_history",
    "patient_finance"
  ]
}
```

---

### Permission Designer

```http
GET /iam/role-designer/
```

Provides:

* Sections
* Actions
* Available Fields

For building dynamic permission management UIs.

---

### Create Role Configuration

```http
POST /iam/role-designer/create/
```

Example:

```json
{
  "name": "doctor",
  "sections": [
    {
      "key": "patient",
      "actions": ["view"],
      "read_fields": [
        "file_id",
        "medical_history"
      ]
    }
  ]
}
```

---

## Integration with Django REST Framework

Add permissions to a ViewSet:

```python
class PatientViewSet(
    AccessControlMixin,
    ModelViewSet
):
    section_key = "patient"
```

Add field-level control to serializers:

```python
class PatientSerializer(
    FieldLimitSerializer,
    serializers.ModelSerializer
):
    section_key = "patient"
```

That's all.

---

## Ideal Use Cases

* Healthcare Platforms
* Hospital Information Systems
* ERP Solutions
* CRM Platforms
* Fintech Applications
* SaaS Products
* Multi-Tenant Systems
* Enterprise Internal Tools

---

## Design Goals

* Database Driven
* API First
* Frontend Friendly
* Minimal Boilerplate
* Enterprise Ready
* High Performance
* Extensible Architecture
* Django & DRF Native

---

## Roadmap

* Attribute-Based Access Control (ABAC)
* Data Scope Permissions
* Multi-Tenant Isolation
* Audit Logs
* Role Templates
* Permission Versioning
* GraphQL Support
* Admin Dashboard

---

## License

MIT License

---

**Django-RoleMetrix** helps teams build permission systems that remain maintainable as applications grow from simple CRUD projects into large-scale enterprise platforms.
