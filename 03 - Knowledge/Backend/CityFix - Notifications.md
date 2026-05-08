# CityFix — Notifications Module

**Source:** `CityFix-Backend/FRONTEND_GUIDE_MODULO_4.md`

## FCM Push Token Registration
```
POST /api/users/fcm-token
Body: { "fcm_token": "TOKEN_DE_FIREBASE_AQUI" }
```

## List Notifications
```
GET /api/notifications
```
Returns ordered by most recent.

## Mark as Read
```
PATCH /api/notifications/{id}/read
```

## Campaign (Admin only)
```
POST /api/notifications/campaign
Body: { "title": "...", "message": "..." }
```
Sends to all users.

## Auto-generated Events (Backend)
| Event | Who gets notified |
|-------|------------------|
| New report created | All admins |
| Status changed | Citizen who created the report |
| New comment | Report owner + all previous commenters |

> Firebase credentials must be configured in server `.env`.

## Related
- [[CityFix API - Payloads]]
- [[CityFix - Workers Module]]
