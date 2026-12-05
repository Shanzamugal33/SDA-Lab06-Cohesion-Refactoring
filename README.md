# SDA Lab 06 — Architectural Refactoring & Cohesion Analysis

**Case Study:** University Hostel & Mess Management System  
**Original class:** `HostelSuperSystem`

## 1. Student information
- Student Name: Shahnza Munir
- Roll Number: 2025-SE-02
- Course: BS Software Engineering — Software Design & Architecture Lab

## 2. Task 1 — Cohesion diagnosis
The original `HostelSuperSystem` has **Coincidental Cohesion**. Its eight operations perform unrelated responsibilities: room allocation, meal preparation, electricity billing, gym membership, Wi-Fi repair, salary calculation, fee receipts, and vegetable ordering. They are grouped only because they belong to the same hostel system, not because they contribute to one focused task. A change in one responsibility can force developers to inspect and retest unrelated code, making maintenance harder.

### High-cohesion groups
| Class | Attributes | Operations | Cohesion |
|---|---|---|---|
| StudentRoomAllocation | studentName, studentRollNo, roomNumber | assignRoomToStudent() | Functional |
| MessManagement | breakfastMenu, vegetableStockKg | cookDailyBreakfast(), orderVegetablesFromMarket() | Functional |
| FinanceAndBilling | electricityUnitsUsed, feeAmountPaid, wardenMonthlyPay | generateElectricityBill(), calculateWardenSalary(), printStudentFeeReceipt() | Functional |
| FacilityMaintenance | wifiRouterStatus | repairBrokenWiFiRouter(), issueGymMembershipCard() | Functional |

**Note:** `issueGymMembershipCard()` is placed in `FacilityMaintenance` because it concerns access to a hostel facility. `wardenMonthlyPay` and `calculateWardenSalary()` are placed in `FinanceAndBilling` because they concern financial calculations.

## 3. Task 2 — UML class diagrams
- `diagrams/01_before_class_diagram.png`: original single-class design.
- `diagrams/02_after_class_diagram.png`: refactored four-class design.

The associations in the after diagram are conceptual. The original problem statement does not specify implementation-level dependencies or multiplicities, so no unsupported database or code relationships are assumed.

## 4. Task 3 — Sequential cohesion
**Selected module:** `MessManagement`

Workflow:
1. `orderVegetablesFromMarket()` obtains the vegetables required by the mess.
2. The received vegetables are used to update `vegetableStockKg`.
3. `cookDailyBreakfast()` uses the breakfast menu and the updated stock to prepare breakfast.

**Data hand-off:** The received vegetables from Step 1 update `vegetableStockKg`. This updated stock is passed as the required input/context to Step 2 (cooking). The next activity depends on the result of the previous activity, demonstrating sequential cohesion.

See `diagrams/03_sequential_activity_diagram.png`.

## 5. Task 4 — Repository contents
Upload this README and all three PNG diagrams to a public GitHub repository named:

`SDA-Lab06-Cohesion-Refactoring`

## 6. Reflection
High cohesion makes software easier to understand, test, and maintain because each class has one clear responsibility. When a requirement changes, developers can usually modify the relevant class without disturbing unrelated features. Dividing a large class into focused modules also improves reuse and makes future extensions safer.
