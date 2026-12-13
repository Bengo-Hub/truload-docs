# Auth and Access

## Login procedure

1. Open the official frontend URL in your browser.
2. Confirm that the page title and branding match the expected environment.
3. Enter your assigned email and password.
4. Click `Login`.
5. Wait for redirect to the dashboard.
6. Verify your name, role, and station context.

![Login page](../media/auth/login_page.png)

## Mandatory post-login checks

1. Confirm the correct organization context (`orgSlug`) in the URL.
2. Confirm station context is set to your active duty station.
3. Confirm visible modules match your role scope:
   - Weighing
   - Case Register / Case Management
   - Prosecution
   - Financial (Invoices/Receipts)
   - Reporting
4. Open one module and verify `Create` actions are available where expected.

## Role and permission behavior

- Navigation items are shown or hidden based on JWT claims and backend RBAC policies.
- Action buttons (create, update, approve, close) are disabled/hidden for insufficient permissions.
- Cross-tenant data access is blocked by organization/station scoping.
- Platform-level setup pages are restricted to authorized admin roles.

## Working at more than one station

A user can work at more than one station without switching accounts.

- **Primary station.** Every user has one primary station, set on the user record.
- **Additional stations.** An administrator can give a user extra stations under User Management (Additional stations). The user can then work at any of them.
- **HQ users.** A user whose primary station is the HQ station, a Superuser or a System Admin can work at any station of the organisation.

Use the station switcher in the top bar to pick the station you are working at. Weighing, tickets and the other station screens then follow that station, and new weighings are recorded there. Your primary station and your HQ access do not change when you switch. HQ users pick a station before weighing, since "all stations" is for reports only.

The switcher opens a list you can search by station name, code, type or location. Your primary station sits at the top, followed by the other stations you can work at. On a phone it opens from the bottom of the screen.

The station you pick on the sign-in page becomes your working station for that session. It does not change your primary station. To move to another station during a shift, use the switcher; signing in again is not needed.

## Password and session handling

1. Use strong passwords and avoid shared credentials.
2. If login fails repeatedly, stop retrying and request support to avoid lockout.
3. Always log out at end of shift on shared workstations.
4. Re-login when role/station assignments were recently changed.

## Audit log retention

Audit entries stay in the system for the organisation's retention period, set under Setup, Security, Audit (default 365 days; 0 keeps them forever). Each night, entries older than that are saved as a compressed CSV archive in private storage, administrators with audit log access get an email with a link, and the entries are then removed. Archives are listed on the same page for download. Database backups are separate and are kept for the backup retention period.

## API access

Integrators obtain a token against the same `auth/login` endpoint the
frontend uses. Try it live in
[Swagger (test)](https://kuraweighapitest.masterspace.co.ke/v1/docs/index.html),
then send `Authorization: Bearer <token>` on protected endpoints. See
[Swagger UI](../technical/api/swagger.md) for the full endpoint explorer.

## Common access issues and immediate actions

| Issue | Likely cause | Immediate action |
|---|---|---|
| Invalid credentials | Wrong email/password | Re-enter carefully, then request reset if needed |
| Account locked | Too many failed attempts | Contact admin to unlock account |
| Missing modules | Wrong role assignment | Ask admin to verify RBAC role mapping |
| Action buttons missing | Permission gap | Confirm exact permission required with admin |
