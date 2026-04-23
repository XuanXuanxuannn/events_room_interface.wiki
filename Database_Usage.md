# Database Usage Guide

## Overview
This document explains how to use the database layer in the project.

All database operations should be performed through db_utils.py.

---

## 1. Key Functions

### get_active_content_items()
Returns all active billboard content.

### get_current_screen_state()
Returns current display mode.

### create_uploaded_file(...)
Creates a file record.

### create_display_session(...)
Creates a presentation session.

### end_display_session(session_id)
Ends a session and switches to billboard mode.

### get_current_or_next_booking()
Returns current and next booking events.

---

## 2. Usage Example

```python
from db_utils import get_active_content_items

items = get_active_content_items()