# CityFix — Workers Module

**Source:** `CityFix-Backend/FRONTEND_GUIDE_MODULO_3.md`

Frontend integration guide for the worker task queue module.

## Endpoints

### My Assignments
```
GET /api/my-assignments
Auth: Bearer Token
```
Returns array of assignments with related issue data.

### Update Issue Status
```
PATCH /api/issues/{issue_id}/status
Body: { "status_id": 2 }
```

## Status Reference
| ID | Name | Description |
|----|------|-------------|
| 1 | Abierto | Reported by citizen |
| 2 | En Progreso | Worker assigned & working |
| 3 | Resuelto | Problem solved |
| 4 | Cerrado | Verified & closed |

## Suggested Frontend Flow
1. **Login** → obtain Sanctum token
2. **Dashboard** → `GET /api/my-assignments`
3. **Select task** → show status dropdown
4. **Change status** → `PATCH` with new status_id → refresh UI from response

## Headers required
```
Accept: application/json
Content-Type: application/json
```

## Related
- [[CityFix API - Payloads]]
- [[CityFix - Notifications]]
