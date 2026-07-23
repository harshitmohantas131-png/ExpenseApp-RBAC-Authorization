# Changes.md

## 1. Role Gap Audit

The complete list of actions a regular user could perform before any fix was applied, with the HTTP method, endpoint, and the response:

| Action | HTTP Method | Endpoint | Response Status | Response Body |
| :--- | :--- | :--- | :--- | :--- |
| View ALL expenses | GET | `/api/expenses` | `200` | `[{"_id":"...","title":"Team Dinner - Project Kickoff","amount":245.5,"category":"meals","status":"pending","submittedBy":{"_id":"..."}}, ...]` |
| Approve an expense | PUT | `/api/expenses/:id/approve` | `200` | `{"_id":"...","title":"Admin Office Desk","amount":450,"category":"supplies","status":"approved","submittedBy":"..."}` |
| Reject an expense | PUT | `/api/expenses/:id/reject` | `200` | `{"_id":"...","title":"Admin Office Desk","amount":450,"category":"supplies","status":"rejected","submittedBy":"..."}` |
| Delete own expense | DELETE | `/api/expenses/:id` | `200` | `{"message":"Expense removed"}` |
| Delete other expense | DELETE | `/api/expenses/:id` | `200` | `{"message":"Expense removed"}` |
| View all users | GET | `/api/users` | `200` | `[{"_id":"...","name":"Admin User","email":"admin@expenseapp.io","role":"admin"},{"_id":"...","name":"Manager User","email":"manager@expenseapp.io","role":"manager"},{"_id":"...","name":"Regular User","email":"user@expenseapp.io","role":"user"}]` |
| Change user's role (promote self) | PUT | `/api/users/:id/role` | `200` | `{"_id":"...","name":"Regular User","email":"user@expenseapp.io","role":"admin"}` |
| Edit other user's expense | PUT | `/api/expenses/:id` | `200` | `null` (since the expense was deleted in the prior step, it returned `null` instead of blocking with `403` or `401`) |

---

## 2. Root Cause Analysis

### Gap 1: Role Missing from JWT Payload
- **File:** `controllers/authController.js` (Lines 11-17, 42-48)
- **What is missing:** The signed JWT payload lacked the `role` attribute.
- **Exploit:** Every stateless role-based authorization check at the middleware level would fail with `undefined`, making it impossible to perform role-based authorization based on the token itself.

### Gap 2: Missing Role Middleware / Route Protection Gaps
- **Files:** `routes/expenseRoutes.js` and `routes/userRoutes.js`
- **What is missing:** There was no role authorization middleware (`requireRole`). Route definitions only used `protect` (authentication), allowing any logged-in user to access sensitive administrative operations.
- **Exploit:** Regular users could view all expenses (`GET /api/expenses`), approve/reject expenses (`PUT /api/expenses/:id/approve` / `PUT /api/expenses/:id/reject`), delete expenses (`DELETE /api/expenses/:id`), view all users (`GET /api/users`), and change user roles (`PUT /api/users/:id/role`), including self-promotion.

### Gap 3: Missing Ownership Checks
- **File:** `controllers/expenseController.js` (inside `updateExpense` and `deleteExpense`)
- **What is missing:** A check comparing `expense.submittedBy` with the authenticated user ID (`req.user.userId`).
- **Exploit:** Any user could edit the details or delete the record of any other user's expense report simply by sending a `PUT` or `DELETE` request with the target expense's database ID.

---

## 3. Access Model

The target product access model and verification status:

| Action | Endpoint | Allowed Roles | Currently Restricted? (Before Fix) | Restricted To (After Fix) |
| :--- | :--- | :--- | :--- | :--- |
| Submit an expense | `POST /api/expenses` | `user`, `manager`, `admin` | No (Any logged in user) | `user`, `manager`, `admin` |
| View own expenses | `GET /api/expenses/mine` | `user`, `manager`, `admin` | No (Any logged in user) | `user`, `manager`, `admin` |
| View ALL expenses | `GET /api/expenses` | `manager`, `admin` | No (Any logged in user) | `manager`, `admin` |
| Approve an expense | `PUT /api/expenses/:id/approve` | `manager`, `admin` | No (Any logged in user) | `manager`, `admin` |
| Reject an expense | `PUT /api/expenses/:id/reject` | `manager`, `admin` | No (Any logged in user) | `manager`, `admin` |
| Delete an expense | `DELETE /api/expenses/:id` | `admin` only | No (Any logged in user) | `admin` only (with ownership check) |
| View all users | `GET /api/users` | `admin` only | No (Any logged in user) | `admin` only |
| Change user's role | `PUT /api/users/:id/role` | `admin` only | No (Any logged in user) | `admin` only |
| View own profile | `GET /api/users/me` | `user`, `manager`, `admin` | No (Any logged in user) | `user`, `manager`, `admin` |

---

## 4. What I Fixed

Below are the before/after route definitions showing the middleware chain:

### Users Route File (`routes/userRoutes.js`)

**Before:**
```javascript
router.get('/', protect, getAllUsers);
router.put('/:id/role', protect, updateUserRole);
router.get('/me', protect, getUserProfile);
```

**After:**
```javascript
router.get('/', protect, requireRole('admin'), getAllUsers);
router.put('/:id/role', protect, requireRole('admin'), updateUserRole);
router.get('/me', protect, requireRole('user', 'manager', 'admin'), getUserProfile);
```

### Expenses Route File (`routes/expenseRoutes.js`)

**Before:**
```javascript
router.get('/', protect, getAllExpenses);
router.get('/mine', protect, getMyExpenses);
router.post('/', protect, createExpense);
router.put('/:id', protect, updateExpense);
router.put('/:id/approve', protect, approveExpense);
router.put('/:id/reject', protect, rejectExpense);
router.delete('/:id', protect, deleteExpense);
```

**After:**
```javascript
router.get('/', protect, requireRole('manager', 'admin'), getAllExpenses);
router.get('/mine', protect, requireRole('user', 'manager', 'admin'), getMyExpenses);
router.post('/', protect, requireRole('user', 'manager', 'admin'), createExpense);
router.put('/:id', protect, requireRole('user', 'manager', 'admin'), updateExpense);
router.put('/:id/approve', protect, requireRole('manager', 'admin'), approveExpense);
router.put('/:id/reject', protect, requireRole('manager', 'admin'), rejectExpense);
router.delete('/:id', protect, requireRole('admin'), deleteExpense);
```

---

## 5. Verification Results

All 8 verification scenarios have been run and recorded:

| Scenario | Token Used (Role) | Expected Status | Actual Status | Screenshot Filename |
| :--- | :--- | :--- | :--- | :--- |
| Regular user tries `PUT /api/expenses/:id/approve` | `user` | `403` | `403` | `01-user-approve.png` |
| Regular user tries `DELETE /api/expenses/:id` (any expense) | `user` | `403` | `403` | `02-user-delete.png` |
| Regular user tries `PUT /api/users/:id/role` | `user` | `403` | `403` | `03-user-role.png` |
| Regular user tries to edit another user's expense | `user` | `403` | `403` | `04-user-edit.png` |
| Manager approves an expense | `manager` | `200` | `200` | `05-manager-approve.png` |
| Manager tries to change a user's role | `manager` | `403` | `403` | `06-manager-role.png` |
| Admin deletes an expense | `admin` | `200` | `200` | `07-admin-delete.png` |
| Admin changes a user's role | `admin` | `200` | `200` | `08-admin-role.png` |

// Created by Harshit Mohanta