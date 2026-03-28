# API Documentation

This page documents the MedReminder data structure and localStorage keys.

## Data Storage

MedReminder uses browser localStorage for data persistence.

## LocalStorage Keys

### User Data
```
medreminder_user
```
Stores the current user object:
```json
{
  "id": "user_timestamp",
  "name": "User Name",
  "isGoogle": false,
  "isDemo": false
}
```

### Language Preference
```
medreminder_lang
```
Stores the language code (e.g., "en", "de", "hr")

### Patients List
```
medreminder_patients_{userId}
```
Stores array of patient objects:
```json
[
  {
    "id": "p_uniqueId",
    "name": "Patient Name",
    "room": "Room 101"
  }
]
```

### Patient Medicine Data
```
medreminder_data_{userId}_{patientId}
```
Stores patient's medicines and taken records:
```json
{
  "medicines": [
    {
      "id": "m_uniqueId",
      "name": "Medicine Name",
      "dosage": "500mg",
      "time": "08:00",
      "notes": "With breakfast",
      "stock": 30,
      "dailyDoses": 1
    }
  ],
  "takenToday": {
    "2024-01-15": ["m_1", "m_2"]
  }
}
```

### Organization Data
```
medreminder_org_{userId}
```
Stores user's organization membership:
```json
{
  "id": "org_timestamp",
  "name": "Organization Name",
  "code": "ABC12345",
  "members": [...],
  "backups": [...]
}
```

## Key Functions

### Initialization
```javascript
init() // Initialize the app
```

### User Management
```javascript
createUser() // Create new user
startDemoMode() // Start with demo data
switchUser() // Switch to different user
```

### Patient Management
```javascript
addPatient() // Add new patient
deletePatient(patientId) // Delete patient
selectPatient(patientId) // Select patient
```

### Medicine Management
```javascript
addMedicine() // Add new medicine
deleteMedicine(medicineId) // Delete medicine
markAsTaken(medicineId) // Mark as taken
markAsNotTaken(medicineId) // Undo mark
```

### Organization
```javascript
createOrganization() // Create organization
joinOrganization(code) // Join with code
leaveOrganization() // Leave current org
shareBackupToOrg() // Share to org
loadBackupFromOrg() // Load from org
```

### Translation
```javascript
t(key) // Get translation for key
setLanguage(langCode) // Change language
```

## Google Drive Integration

The app uses Google Drive API for backup functionality.

### Required Scopes
```
https://www.googleapis.com/auth/drive.file
```

### File Format
Backup files are stored as JSON with the filename format:
```
medreminder_backup_{timestamp}.json
```
