# CityFix API — Payloads

**Source:** `CityFix-Backend/Payloads.md`

Laravel backend for a citizen report management system (baches, issues, assignments).

## Auth
| Action | Method | Endpoint |
|--------|--------|----------|
| Register | POST | `/api/auth/register` |
| Login | POST | `/api/auth/login` |
| Forgot password | POST | `/api/auth/forgot-password` |
| Reset password | POST | `/api/auth/reset-password` |

**Register payload:**
```json
{ "first_name": "Juan", "last_name": "Pérez", "email": "juan@example.com", "password": "password123", "invitation_code": "WORKER-1234" }
```
`invitation_code` optional — if valid worker code, auto-assigns worker role; otherwise citizen.

**Forgot/Reset flow:** Sends email with 30min token link → `POST /api/auth/reset-password` with `{ email, token, password, password_confirmation }`.

## Issues (Reports)
| Action | Method | Endpoint |
|--------|--------|----------|
| Create | POST | `/api/issues` (`multipart/form-data`) |
| Feed | GET | `/api/issues/feed?per_page=15` |
| Update status | PATCH | `/api/issues/{id}/status` |

**Create payload:**
```json
{ "category_id": 3, "title": "Bache...", "description": "...", "location": "Av. Principal", "latitude": 19.432, "longitude": -99.133, "image": "File" }
```
`user_id` and `status_id = 1` are auto-injected server-side.

**Feed returns:** paginated array with `images`, `user`, `category`, `upvotes_count`, `comments_count`.

## Assignments
| Action | Method | Endpoint |
|--------|--------|----------|
| Assign | POST | `/api/assignments` |
| My tasks | GET | `/api/my-assignments` (Bearer) |
| Status history | POST | `/api/issue-histories` |

**Assign payload:**
```json
{ "issue_id": 15, "worker_id": 8, "status_id": 1, "notes": "...", "assigned_at": "2026-04-08 09:00:00" }
```

`GET /api/my-assignments` returns only assignments where `worker_id == authenticated user`.

## Status Update (with history)
`PATCH /api/issues/{id}/status` with `{ "status_id": 2 }` — single transaction updates report status + inserts into `issue_history`. `changed_by` taken from auth token.

## Upvotes (Toggle)
`POST /api/issues/{issue_id}/toggle-upvote` — no body, just Bearer token. Toggles vote.

## Notifications
| Action | Method | Endpoint |
|--------|--------|----------|
| Create | POST | `/api/notifications` |

## Roles, Permissions, Invitation Codes
CRUD endpoints at `/api/roles`, `/api/permissions`, `/api/invitation-codes`.

**Invitation code:** `{ "code": "WORKER-2024-PRO", "role_id": 2, "is_active": true, "expires_at": "...", "max_uses": 10 }`. Code optional — system generates random 8-char if omitted.

## Related
- [[CityFix - Workers Module]]
- [[CityFix - Notifications]]
