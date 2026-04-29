# Database Design

## 1. Overview
This document describes the database structure used in the CBRIN Smart Event Space Platform.

The system uses SQLite as the database and SQLAlchemy as the ORM layer.

The database supports two main system modes:
- Presentation mode
- Billboard mode

---

## 2. Tables

### 2.1 content_items
Stores billboard display content.

Fields:
- id: Primary key
- title: Content title
- type: Content type (announcement / event / sponsor)
- description: Text description
- media_url: Path to media file
- is_active: Whether content is active
- display_order: Order of display
- start_time: Start time (optional)
- end_time: End time (optional)
- created_at: Creation time
- updated_at: Last update time

---

### 2.2 uploaded_files
Stores uploaded files for presentation.

Fields:
- id: Primary key
- filename: File name
- file_type: File type (pdf / ppt / video)
- file_path: Storage path
- uploaded_by: User identifier
- uploaded_at: Upload timestamp
- expires_at: Expiration time
- status: File status

---

### 2.3 display_sessions
Stores presentation sessions.

Fields:
- id: Primary key
- session_type: Type (wireless / upload / hdmi)
- started_at: Start time
- ended_at: End time
- device_type: Device used
- status: Session status
- uploaded_file_id: Related file
- notes: Additional info

---

### 2.4 screen_state
Stores current system state.

Fields:
- id: Primary key
- mode: billboard / presentation
- current_content_id: Current display content
- current_session_id: Active session
- last_changed_at: Last update time

---

### 2.5 booking_events
Stores booking information from external systems.

Fields:
- id: Primary key
- external_event_id: ID from booking system
- title: Event name
- start_time: Start time
- end_time: End time
- organiser: Organiser name
- location: Room location
- source: Data source
- synced_at: Last sync time

---
```mermaid
erDiagram
    CONTENT_ITEMS {
        int id PK
        string title
        string type
        text description
        string media_url
        boolean is_active
        int display_order
        datetime start_time
        datetime end_time
        datetime created_at
        datetime updated_at
    }

    UPLOADED_FILES {
        int id PK
        string filename
        string file_type
        string file_path
        string uploaded_by
        datetime uploaded_at
        datetime expires_at
        string status
    }

    DISPLAY_SESSIONS {
        int id PK
        string session_type
        datetime started_at
        datetime ended_at
        string device_type
        string status
        int uploaded_file_id FK
        text notes
    }

    SCREEN_STATE {
        int id PK
        string mode
        int current_content_id FK
        int current_session_id FK
        datetime last_changed_at
    }

    BOOKING_EVENTS {
        int id PK
        string external_event_id
        string title
        datetime start_time
        datetime end_time
        string organiser
        string location
        string source
        datetime synced_at
    }

    UPLOADED_FILES ||--o{ DISPLAY_SESSIONS : "used in"
    CONTENT_ITEMS ||--o{ SCREEN_STATE : "currently displays"
    DISPLAY_SESSIONS ||--o{ SCREEN_STATE : "current active session"
---

## 3. Relationships

- display_sessions → uploaded_files (foreign key)
- screen_state → content_items
- screen_state → display_sessions

---

## 4. Data Flow

- Content is stored in content_items and displayed in billboard mode
- Uploaded files are stored in uploaded_files
- A presentation creates a display_session
- screen_state controls what is currently shown
- booking_events are synced from external APIs

---

## 5. Setup Instructions

1. Create virtual environment

```bash
python -m venv venv
source venv/bin/activate