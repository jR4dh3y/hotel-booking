# Security Vulnerabilities and Bugs Found

This document lists the security vulnerabilities and bugs found in the hotel booking application.

## Critical Vulnerabilities

### 1. Plain Text Password Storage
- **File:** `backend/src/routes/auth.ts`
- **Description:** Passwords are stored in plain text in the database. This is a critical security risk. If the database is compromised, all user passwords will be exposed.
- **Recommendation:** Hash passwords using a strong, salted hashing algorithm like bcrypt before storing them in the database.

### 2. Missing Authorization for Admin Routes
- **Files:**
    - `backend/src/routes/auth.ts`
    - `backend/src/routes/bookings.ts`
- **Description:** Several routes that should be restricted to administrators are completely unprotected. This allows any user to perform administrative actions, such as viewing all users, creating new admin users, deleting users, and viewing system-wide statistics.
- **Affected Routes:**
    - `GET /admin/users`
    - `POST /admin/users`
    - `PUT /admin/users/:id`
    - `DELETE /admin/users/:id`
    - `GET /bookings/stats`
    - `GET /bookings/admin`
- **Recommendation:** Implement a middleware that checks if the user has the 'admin' role before allowing access to these routes.

### 3. Insecure Direct Object References (IDOR)
- **File:** `backend/src/routes/bookings.ts`
- **Description:** Users can view and delete bookings that do not belong to them by simply changing the ID in the URL.
- **Affected Routes:**
    - `GET /bookings/user/:id`: A user can view another user's bookings.
    - `DELETE /bookings/:id`: A user can delete another user's bookings.
- **Recommendation:** For the `GET` endpoint, ensure that the logged-in user can only view their own bookings. For the `DELETE` endpoint, ensure that a user can only delete their own bookings, or that only an admin can delete any booking.

## Bugs and Bad Practices

### 1. Request Hangs in `GET /room-types/:id`
- **File:** `backend/src/routes/room-types.ts`
- **Description:** The route handler for `GET /room-types/:id` constructs a `roomType` object but never sends it as a response. This causes the request to hang and eventually time out.
- **Recommendation:** Add `res.json(roomType);` to send the response.

### 2. Manual Transaction Handling in `DELETE /bookings/:id`
- **File:** `backend/src/routes/bookings.ts`
- **Description:** The code manually handles database transactions using `START TRANSACTION`, `COMMIT`, and `ROLLBACK`. The `db.sql` file already defines a `CancelBooking` stored procedure that encapsulates this logic. Using the stored procedure is safer and less error-prone.
- **Recommendation:** Use the `CancelBooking` stored procedure instead of manual transaction handling.
