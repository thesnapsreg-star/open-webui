# Backend Python Style Guide

## Project-Specific Conventions

This document captures unique patterns and conventions in Open WebUI's Python backend.

## Module Structure

### Standard Router File Template

```python
# 1. Standard library imports
import json
import logging
import time
from typing import Optional, List

# 2. Third-party imports
from fastapi import APIRouter, Depends, HTTPException, Request, status
from pydantic import BaseModel

# 3. Project imports - Models
from open_webui.models.chats import ChatForm, ChatResponse, Chats

# 4. Project imports - Utils
from open_webui.utils.auth import get_admin_user, get_verified_user
from open_webui.utils.access_control import has_permission

# 5. Project imports - Config/Constants
from open_webui.config import ENABLE_ADMIN_CHAT_ACCESS
from open_webui.constants import ERROR_MESSAGES
from open_webui.env import SRC_LOG_LEVELS

# Logger setup (every file)
log = logging.getLogger(__name__)
log.setLevel(SRC_LOG_LEVELS["MODELS"])  # or appropriate level key

# Router creation
router = APIRouter()
```

## Import Order (Strictly Followed)

1. Standard library (sorted alphabetically)
2. Third-party packages (sorted alphabetically)
3. Project models
4. Project utilities
5. Project config/constants
6. Blank line before code

## Authentication Patterns

### Dependency Injection (Always Used)

```python
# ✅ Verified user (any authenticated user)
@router.get("/")
async def get_items(user=Depends(get_verified_user)):
    return Items.get_by_user_id(user.id)

# ✅ Admin only
@router.post("/admin/config")
async def update_config(
    form_data: ConfigForm,
    user=Depends(get_admin_user)
):
    # Only admins reach here
    pass

# ✅ Optional authentication
from open_webui.utils.auth import get_current_user

async def get_current_user_optional(request: Request) -> Optional[User]:
    try:
        return await get_current_user(request)
    except:
        return None

@router.get("/public-or-private")
async def endpoint(user=Depends(get_current_user_optional)):
    if user:
        return private_data()
    return public_data()
```

## Permission Checking

### Standard Pattern (Used Throughout)

```python
from open_webui.utils.access_control import has_permission

@router.delete("/{id}")
async def delete_resource(
    id: str,
    request: Request,
    user=Depends(get_verified_user)
):
    # Permission check for non-admin users
    if user.role == "user" and not has_permission(
        user.id,
        "resource.delete",  # Format: resource.action
        request.app.state.config.USER_PERMISSIONS
    ):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=ERROR_MESSAGES.UNAUTHORIZED
        )

    # Ownership check
    resource = Resources.get_by_id(id)
    if resource.user_id != user.id and user.role != "admin":
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail=ERROR_MESSAGES.ACCESS_PROHIBITED
        )

    # Perform delete
    result = Resources.delete_by_id(id)
    return {"success": result}
```

## Error Handling

### Standard Pattern

```python
from open_webui.constants import ERROR_MESSAGES
from fastapi import HTTPException, status

@router.get("/{id}")
async def get_item(
    id: str,
    user=Depends(get_verified_user)
):
    try:
        item = Items.get_by_id(id)

        if not item:
            raise HTTPException(
                status_code=status.HTTP_404_NOT_FOUND,
                detail=ERROR_MESSAGES.NOT_FOUND
            )

        # Authorization
        if item.user_id != user.id and user.role != "admin":
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=ERROR_MESSAGES.ACCESS_PROHIBITED
            )

        return ItemResponse(**item.model_dump())

    except HTTPException:
        raise  # Re-raise HTTP exceptions
    except Exception as e:
        log.exception(e)  # Log with full traceback
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=ERROR_MESSAGES.DEFAULT()
        )
```

## Database Operations

### Model Class Pattern

```python
# From backend/open_webui/models/chats.py
import uuid
import time
from typing import Optional, List
from sqlalchemy import Column, String, Text, JSON, BigInteger, Boolean

from open_webui.internal.db import Base, get_db

class Chat(Base):
    """SQLAlchemy model"""
    __tablename__ = "chat"

    id = Column(String, primary_key=True)
    user_id = Column(String)
    title = Column(Text)
    chat = Column(JSON)
    created_at = Column(BigInteger)
    updated_at = Column(BigInteger)

class Chats:
    """Operations class with static methods"""

    @staticmethod
    def insert_new_chat(user_id: str, chat: dict) -> ChatModel:
        """Create new chat

        Args:
            user_id: ID of the chat owner
            chat: Chat data dictionary

        Returns:
            ChatModel instance
        """
        with get_db() as db:
            id = str(uuid.uuid4())
            timestamp = int(time.time())

            chat_obj = Chat(
                id=id,
                user_id=user_id,
                title=chat.get("title", "New Chat"),
                chat=chat,
                created_at=timestamp,
                updated_at=timestamp
            )

            db.add(chat_obj)
            db.commit()
            db.refresh(chat_obj)

            return ChatModel.model_validate(chat_obj)

    @staticmethod
    def get_by_id(id: str) -> Optional[ChatModel]:
        """Get chat by ID"""
        with get_db() as db:
            chat = db.query(Chat).filter(Chat.id == id).first()
            return ChatModel.model_validate(chat) if chat else None

    @staticmethod
    def delete_by_id(id: str) -> bool:
        """Delete chat by ID"""
        with get_db() as db:
            result = db.query(Chat).filter(Chat.id == id).delete()
            db.commit()
            return result > 0
```

### Always Use Context Manager

```python
# ✅ DO
from open_webui.internal.db import get_db

with get_db() as db:
    user = db.query(User).filter(User.id == user_id).first()
    # operations
    db.commit()

# ❌ DON'T - manual session management
db = Session()
try:
    user = db.query(User).filter(User.id == user_id).first()
    db.commit()
except:
    db.rollback()
finally:
    db.close()
```

## Pydantic Models

### Form and Response Models

```python
from pydantic import BaseModel, ConfigDict
from typing import Optional

# Form models (request validation)
class ChatForm(BaseModel):
    """Request body for creating/updating chat"""
    chat: dict
    folder_id: Optional[str] = None

class ChatUpdateForm(BaseModel):
    title: Optional[str] = None
    chat: Optional[dict] = None

# Response models
class ChatResponse(BaseModel):
    """API response model"""
    model_config = ConfigDict(from_attributes=True)

    id: str
    user_id: str
    title: str
    chat: dict
    created_at: int
    updated_at: int

class ChatTitleIdResponse(BaseModel):
    """Minimal chat info for lists"""
    id: str
    title: str
    updated_at: int
```

## Logging

### Standard Pattern

```python
import logging
from open_webui.env import SRC_LOG_LEVELS

log = logging.getLogger(__name__)
log.setLevel(SRC_LOG_LEVELS["MODELS"])

# Usage
log.debug("Debug message")
log.info("Info message")
log.warning("Warning message")
log.error("Error message")
log.exception(e)  # Logs with traceback
```

## Route Decorators

### Response Models

```python
# ✅ Always specify response_model
@router.get("/", response_model=list[ChatTitleIdResponse])
async def get_chats(user=Depends(get_verified_user)):
    return Chats.get_by_user_id(user.id)

# ✅ Simple return types
@router.delete("/{id}", response_model=bool)
async def delete_chat(id: str, user=Depends(get_verified_user)):
    return Chats.delete_by_id(id)

# ✅ Dict returns for complex responses
@router.get("/stats")
async def get_stats(user=Depends(get_verified_user)):
    return {
        "total": 10,
        "active": 5
    }
```

## Naming Conventions

### Variables and Functions

```python
# ✅ snake_case for everything
user_id = "123"
chat_list = []

def get_chat_by_id(id: str):
    pass

async def update_chat_metadata(chat_id: str, meta: dict):
    pass

# Classes: PascalCase
class ChatModel:
    pass

# Constants: SCREAMING_SNAKE_CASE
ERROR_MESSAGES = {}
DATABASE_URL = "..."
```

## Type Hints (Always Used)

```python
from typing import Optional, List, Dict, Any

def get_chat(id: str) -> Optional[ChatModel]:
    pass

async def get_chats(
    user_id: str,
    skip: int = 0,
    limit: int = 50
) -> List[ChatModel]:
    pass

def process_data(data: Dict[str, Any]) -> dict:
    pass
```

## Async/Await

### When to Use Async

```python
# ✅ Async for I/O operations
@router.post("/upload")
async def upload_file(
    file: UploadFile = File(...),
    user=Depends(get_verified_user)
):
    content = await file.read()
    # process file
    return {"success": True}

# ✅ Sync for database operations (SQLAlchemy not async)
@router.get("/")
def get_chats(user=Depends(get_verified_user)):
    return Chats.get_by_user_id(user.id)

# ✅ Async for external API calls
async def call_external_api():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com")
        return response.json()
```

## File Uploads

### Standard Pattern

```python
from fastapi import File, UploadFile

@router.post("/upload")
async def upload_file(
    file: UploadFile = File(...),
    user=Depends(get_verified_user)
):
    # Validate
    if not file.filename:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="No file provided"
        )

    # Process
    content = await file.read()
    file_id = str(uuid.uuid4())

    # Save
    Files.insert(
        id=file_id,
        user_id=user.id,
        filename=file.filename,
        content=content
    )

    return {
        "id": file_id,
        "filename": file.filename
    }
```

## Common Patterns

### Pagination

```python
@router.get("/list")
def get_list(
    user=Depends(get_verified_user),
    page: Optional[int] = None,
    limit: int = 50
):
    if page is not None:
        skip = (page - 1) * limit
        return Items.get_paginated(user.id, skip=skip, limit=limit)
    return Items.get_all(user.id)
```

### Bulk Operations

```python
@router.delete("/")
async def delete_all(
    request: Request,
    user=Depends(get_verified_user)
):
    # Permission check
    if user.role == "user" and not has_permission(
        user.id, "chat.delete", request.app.state.config.USER_PERMISSIONS
    ):
        raise HTTPException(status_code=401)

    result = Chats.delete_all_by_user_id(user.id)
    return {"success": result}
```

### WebSocket Event Emission

```python
from open_webui.socket.main import get_event_emitter

event_emitter = get_event_emitter()

@router.post("/message")
async def send_message(
    form_data: MessageForm,
    user=Depends(get_verified_user)
):
    # Save message
    message = Messages.insert(form_data.dict())

    # Emit to WebSocket
    await event_emitter(
        {
            "type": "message",
            "data": message.model_dump()
        }
    )

    return message
```

## Testing Patterns

```python
from fastapi.testclient import TestClient
from open_webui.main import app

client = TestClient(app)

def test_get_chats():
    response = client.get(
        "/api/v1/chats/",
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 200
    assert isinstance(response.json(), list)

def test_unauthorized():
    response = client.get("/api/v1/chats/")
    assert response.status_code == 401
```
