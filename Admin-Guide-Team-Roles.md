## Overview

PayMyBizz has a role-based access control system with four roles. The first user to sign up automatically becomes the **owner**.

## Organization-Scoped Roles

Roles in PayMyBizz are **per-organization**. A user can be an Admin in one organization and a Viewer in another. When switching organizations via the org switcher, your permissions change accordingly.

This means:
- Team invitations are sent for a specific organization
- Accepting an invitation grants the specified role only in that organization
- Each organization has its own Owner (the user who created it via the setup wizard)

See [Organizations](/help/organizations) for more on multi-org management.

## Role Hierarchy

Roles are ranked from most to least privileged:

| Role | Level | Description |
|------|-------|-------------|
| **Owner** | Highest | Full access, can manage all settings and team members |
| **Admin** | High | Same as owner except cannot transfer ownership |
| **Accountant** | Medium | Can create and edit business data (invoices, clients, expenses) but cannot manage team or settings |
| **Viewer** | Low | Read-only access to all data |

## Permissions Matrix

| Action | Owner | Admin | Accountant | Viewer |
|--------|-------|-------|------------|--------|
| View dashboard and data | Yes | Yes | Yes | Yes |
| Create/edit invoices | Yes | Yes | Yes | No |
| Create/edit clients | Yes | Yes | Yes | No |
| Create/edit expenses | Yes | Yes | Yes | No |
| Log time entries | Yes | Yes | Yes | No |
| Manage projects | Yes | Yes | Yes | No |
| Send invoices | Yes | Yes | Yes | No |
| Manage settings | Yes | Yes | No | No |
| Manage team members | Yes | Yes | No | No |
| View activity log | Yes | Yes | No | No |
| Export/import data | Yes | Yes | No | No |

## Backend Guards

The backend enforces permissions using guard functions in `convex/authorization.ts`:

| Guard | Allowed Roles | Used For |
|-------|---------------|----------|
| `requireAdmin` | owner, admin | Settings, team management, data export/import |
| `requireEditor` | owner, admin, accountant | Creating/editing invoices, clients, expenses, time entries |
| `requireRole` | Custom list | Any action requiring specific roles |

Unauthenticated requests are always rejected. Authenticated users with no team member record and no existing team are treated as **owner** (first user / solo mode). Authenticated users with no team member record when a team exists are treated as **viewer**.

## First User Auto-Owner

When PayMyBizz starts with an empty database, the first user to sign up is automatically assigned the **owner** role. No manual configuration is needed.

## Inviting Team Members

1. Go to **Team**
2. Click **Invite Member**
3. Enter the email address and select a role
4. Click **Send Invitation**

![Team page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/team-page.png)

![Invite member dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/team-invite-dialog.png)

The invitee receives an email with an invitation link. Invitations:

- Expire after **7 days**
- Use a secure random token
- Can be revoked before acceptance
- Are one-time use

When the invitee clicks the link and signs up (or signs in), they are automatically assigned the specified role.

## Editing Team Members

Admins can update any team member's display name, email address, and role directly from the Team page:

1. Go to **Team**
2. Click the pencil icon next to the member you want to edit
3. Update their **Name**, **Email**, or **Role**
4. Click **Save**

![Edit member dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/team-edit-dialog.png)

> **Note:** The Owner role cannot be changed via the edit dialog. To transfer ownership, contact support.

Role changes take effect immediately — the member's permissions update on their next action.

## Role Resolution

The backend resolves a user's role through a multi-step lookup (`convex/authorization.ts`):

1. Extract the user ID from the authentication token
2. Look up the team member by `userId` index
3. If not found, fall back to lookup by `email` index
4. If found by email, auto-patch the `userId` field (mutation context only)
5. If no team members exist at all, return `owner` (solo mode)
6. If the user is authenticated but has no team member record, return `viewer`

## Client-Side Route Protection

Certain routes are restricted on the client side using `lib/useRole.ts`:

- `/team` — owner and admin only
- `/settings` — owner and admin only

These restrictions are enforced on both the frontend (route guards) and the backend (guard functions). The frontend guards prevent navigation; the backend guards prevent data access.

## Activity Log

All significant actions are recorded in the activity log, visible to **owner** and **admin** roles only. The log tracks:

- Team member additions and removals
- Role changes
- Data exports and imports
- Settings changes
