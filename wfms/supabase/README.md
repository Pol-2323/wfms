# WFMS Supabase setup

This folder contains the final schema and setup scripts for WFMS. The schema
stores attendance punches, schedules, and leave requests in Supabase. Manual
attendance status overrides and other prototype-only data remain browser-local.

## Create a fresh project

1. Create a Supabase project in an account you can access and open its SQL
   Editor.
2. Run `schema.sql`. It creates the final roles (`Super Admin`, `Admin`,
   `Staff`, and `Employee`), profile and assignment tables, server-timestamped
   clock functions, shared schedules and leave tables, and RLS policies.
3. Under **Authentication → Users**, create four Auth users with unique,
   accessible email addresses. Set their passwords in Supabase and ensure each
   account is confirmed before testing sign-in. Do not put passwords in SQL or
   source files.
4. Copy each new Auth user's UID. Make a copy of
   `link-fresh-auth-users.template.sql`, replace all four UUID placeholders with
   the new UIDs, then run the completed script. It creates the WFMS profile
   links and assigns `e1`–`e6` to `jbautista` as Staff.
5. In the project API settings, copy the Project URL and publishable key. Set
   those two values in `index.html`. Never use the secret/service-role key in
   browser code.
6. Deploy the updated `index.html` and sign in to check each role.

The fresh database starts without old punches, schedules, or leave requests.
Only Marisol (`e1`) has an Employee Auth profile in this setup; the other five
roster employees are assigned to Staff but do not have individual login
accounts yet.

## Existing-project migrations

The following files are historical migrations for an existing project; do not
run them on a fresh project whose `schema.sql` has already created the final
schema:

- `add-super-admin-role.sql`
- `replace-manager-with-staff.sql`
- `add-shared-schedules-and-leave.sql`
- `import-f01h-attendance.sql` adds the F01H attendance import function and raw punch table for an existing project.

`link-auth-users.sql` and `link-super-admin.sql` contain Auth UIDs from the old
project. Do not run them in a new project. Use the fresh-project template after
creating the new Auth users.

## Data and access notes

- Employees can clock in/out through the database RPCs; Supabase sets the
  punch timestamps and prevents duplicate daily punches.
- Admin and assigned Staff can import F01H's tab-separated `Attendance Logs.txt` from the Attendance page. For an existing project, run `import-f01h-attendance.sql` once in Supabase SQL Editor; fresh projects already get this from `schema.sql`.
- Map each device user ID to a WFMS employee before importing. F01H logs are deduplicated; earliest punch is time-in and latest punch is time-out. A single punch stays open until another punch is imported.
- Do not upload `001_UserInfo.dat`: it may contain biometric enrollment data and is not needed. The device export's names are not sent to Supabase.
- Super Admin and Admin can read the full roster and records. Staff access is
  limited to assigned employee profiles, punches, schedules, and leave.
- Employee access is limited to the employee's own records. Staff status
  overrides remain browser-local.
- The User Accounts page only changes prototype-local data. Manage real Auth
  users in Supabase.
