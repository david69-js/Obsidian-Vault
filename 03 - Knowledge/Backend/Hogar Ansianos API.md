# Hogar de Ansianos API

**Source:** `Hogar-de-Ansianos-Backend/API_PAYLOADS_README.md`

Laravel backend for elderly home management (Sor Herminia).

## Auth
```
POST /api/login          → { email, password } → returns Bearer token
POST /api/logout         → No body
GET  /api/me             → Current user info + roles + permissions
```

## Main CRUDs

### Users (`/api/users`)
Medical staff, nurses, admins.
```json
{ "first_name": "Juan", "last_name": "Pérez", "dpi": "1234567890101", "phone": "55554444", "email": "juan@ejemplo.com", "password": "password123", "role": "Doctor", "position": "Médico Especialista", "hire_date": "2026-04-01", "address": "...", "profile_image": "url", "status": "active" }
```

### Residents (`/api/residents`)
Elderly patients.
```json
{ "first_name": "Alberto", "last_name": "González", "dpi": "9876543210101", "birth_date": "1945-05-12", "gender": "Masculino", "room_number": "A-12", "admission_date": "2025-10-01", "blood_type": "O+", "emergency_contact": "...", "notes": "Alérgico al maní.", "status": "active" }
```

### Vital Signs (`/api/resident-vitals`)
Daily vitals recording.
```json
{ "resident_id": 1, "weight": 72.5, "blood_pressure": "120/80", "heart_rate": 75, "temperature": 36.8, "oxygen_saturation": 98, "recorded_by": 2, "recorded_at": "2026-04-07 10:30:00" }
```

### Diseases (`/api/diseases`) — ICD-10 catalog
```json
{ "name": "Hipertensión Arterial", "description": "...", "icd_10_code": "I10" }
```

### Diagnoses (`/api/disease-resident-assignments`)
```json
{ "resident_id": 1, "disease_id": 2, "diagnosed_at": "2026-04-01", "notes": "..." }
```

## Pharmacy & Prescriptions

### Medications (`/api/medications`)
```json
{ "name": "Ibuprofeno 400mg", "description": "Antiinflamatorio.", "side_effects": "Náuseas.", "contraindications": "Alergias a AINEs." }
```

### Prescriptions (`/api/prescriptions`)
```json
{ "resident_id": 1, "medication_id": 5, "prescribed_by": 2, "dosage": "1 pastilla", "frequency": "Cada 8 horas", "start_date": "2026-04-07", "end_date": "2026-04-14", "instructions": "Con comidas.", "status": "active" }
```

### Medication Schedules (`/api/medication-schedules`)
```json
{ "prescription_id": 10, "scheduled_time": "14:00:00" }
```

### Administration Logs (`/api/medication-logs`)
Tracks when nurses administer (or skip) medication — includes `delay_minutes`, `error_type`, `reason_for_omission`.

## Other
- **Resident Reports** (`/api/resident-reports`) — daily routine/incident reports
- **Notifications** (`/api/notifications`) — scheduled messages
- **Audit Logs** (`/api/audit-logs`) — auto-filled by backend events
