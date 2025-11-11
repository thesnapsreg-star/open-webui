# Backend API Routes Domain

## Overview
Open WebUI uses FastAPI for building RESTful API endpoints with dependency injection for authentication and authorization.

## Location
- **Primary**: `backend/open_webui/routers/`
- **Examples**: `chats.py`, `users.py`, `models.py`, `tools.py`

## Core Patterns

### 1. Router Setup

Each domain has its own router file:

```python
# From backend/open_webui/routers/chats.py
import logging
from typing import Optional
from fastapi import APIRouter, Depends, HTTPException, Request, status
from pydantic import BaseModel

from open_webui.models.chats import ChatForm, ChatResponse, Chats
from open_webui.utils.auth import get_admin_user, get_verified_user
from open_webui.utils.access_control import has_permission
from open_webui.config import ENABLE_ADMIN_CHAT_ACCESS
from open_webui.constants import ERROR_MESSAGES

log = logging.getLogger(__name__)
router = APIRouter()
```

### 2. Authentication with Dependency Injection

```python
# Public endpoint (no auth)
@router.get("/public")
def get_public_data():
    return {"status": "ok"}

# Requires any authenticated user
@router.get("/", response_model=list[ChatTitleIdResponse])
def get_session_user_chat_list(
    user=Depends(get_verified_user),
    page: Optional[int] = None
):
    return Chats.get_chat_title_id_list_by_user_id(user.id)

# Requires admin user
@router.post("/admin/config")
async def update_config(
    form_data: ConfigForm,
    user=Depends(get_admin_user)
):
    # Only admins can access
    pass
```

### 3. Permission Checks

```python
@router.delete("/{id}")
async def delete_chat_by_id(
    id: str,
    request: Request,
    user=Depends(get_verified_user)
):
    # Check if user has permission
    if user.role == "user" and not has_permission(
        user.id,
        "chat.delete",
        request.app.state.config.USER_PERMISSIONS
    ):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=ERROR_MESSAGES.UNAUTHORIZED
        )

    # User owns the chat or is admin
    chat = Chats.get_chat_by_id(id)
    if chat.user_id != user.id and user.role != "admin":
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail=ERROR_MESSAGES.ACCESS_PROHIBITED
        )

    result = Chats.delete_chat_by_id(id)
    return result
```

### 4. Request/Response Models

```python
# From backend/open_webui/models/chats.py
from pydantic import BaseModel
from typing import Optional

class ChatForm(BaseModel):
    chat: dict
    folder_id: Optional[str] = None

class ChatResponse(BaseModel):
    id: str
    user_id: str
    title: str
    chat: dict
    created_at: int
    updated_at: int
    share_id: Optional[str] = None
    archived: bool = False

# Usage in router
@router.post("/new", response_model=ChatResponse)
async def create_new_chat(
    form_data: ChatForm,
    user=Depends(get_verified_user)
):
    chat = Chats.insert_new_chat(
        user.id,
        form_data.chat,
        form_data.folder_id
    )
    return ChatResponse(**chat.model_dump())
```

### 5. Error Handling

```python
from fastapi import HTTPException, status
from open_webui.constants import ERROR_MESSAGES

@router.get("/{id}", response_model=ChatResponse)
async def get_chat_by_id(
    id: str,
    user=Depends(get_verified_user)
):
    try:
        chat = Chats.get_chat_by_id(id)

        if not chat:
            raise HTTPException(
                status_code=status.HTTP_404_NOT_FOUND,
                detail=ERROR_MESSAGES.NOT_FOUND
            )

        # Authorization check
        if chat.user_id != user.id and user.role != "admin":
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=ERROR_MESSAGES.ACCESS_PROHIBITED
            )

        return ChatResponse(**chat.model_dump())

    except HTTPException:
        raise
    except Exception as e:
        log.exception(e)
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=ERROR_MESSAGES.DEFAULT()
        )
```

### 6. Pagination

```python
@router.get("/list", response_model=list[ChatTitleIdResponse])
def get_session_user_chat_list(
    user=Depends(get_verified_user),
    page: Optional[int] = None,
    include_pinned: Optional[bool] = False
):
    if page is not None:
        limit = 60
        skip = (page - 1) * limit
        return Chats.get_chat_title_id_list_by_user_id(
            user.id,
            skip=skip,
            limit=limit,
            include_pinned=include_pinned
        )
    else:
        return Chats.get_chat_title_id_list_by_user_id(
            user.id,
            include_pinned=include_pinned
        )
```

## Router Integration

Routers are registered in the main application:

```python
# From backend/open_webui/main.py
from fastapi import FastAPI
from open_webui.routers import (
    chats,
    users,
    models,
    tools,
    # ... other routers
)

app = FastAPI()

app.include_router(chats.router, prefix="/api/v1/chats", tags=["chats"])
app.include_router(users.router, prefix="/api/v1/users", tags=["users"])
app.include_router(models.router, prefix="/api/v1/models", tags=["models"])
```

## Real-World Examples

### Example 1: CRUD Operations

```python
# CREATE
@router.post("/new", response_model=ChatResponse)
async def create_new_chat(
    form_data: ChatForm,
    user=Depends(get_verified_user)
):
    chat = Chats.insert_new_chat(user.id, form_data.chat)
    return ChatResponse(**chat.model_dump())

# READ
@router.get("/{id}", response_model=ChatResponse)
async def get_chat_by_id(
    id: str,
    user=Depends(get_verified_user)
):
    chat = Chats.get_chat_by_id_and_user_id(id, user.id)
    if not chat:
        raise HTTPException(status_code=404)
    return ChatResponse(**chat.model_dump())

# UPDATE
@router.post("/{id}", response_model=ChatResponse)
async def update_chat_by_id(
    id: str,
    form_data: ChatForm,
    user=Depends(get_verified_user)
):
    chat = Chats.update_chat_by_id(id, form_data.chat)
    return ChatResponse(**chat.model_dump())

# DELETE
@router.delete("/{id}")
async def delete_chat_by_id(
    id: str,
    user=Depends(get_verified_user)
):
    result = Chats.delete_chat_by_id_and_user_id(id, user.id)
    return {"success": result}
```

### Example 2: Bulk Operations

```python
@router.delete("/", response_model=bool)
async def delete_all_user_chats(
    request: Request,
    user=Depends(get_verified_user)
):
    # Permission check
    if user.role == "user" and not has_permission(
        user.id, "chat.delete", request.app.state.config.USER_PERMISSIONS
    ):
        raise HTTPException(status_code=401)

    result = Chats.delete_chats_by_user_id(user.id)
    return result

@router.post("/unarchive/all")
async def unarchive_all_chats(user=Depends(get_verified_user)):
    result = Chats.unarchive_all_chats_by_user_id(user.id)
    return result
```

### Example 3: File Upload

```python
from fastapi import File, UploadFile

@router.post("/upload")
async def upload_file(
    file: UploadFile = File(...),
    user=Depends(get_verified_user)
):
    # Validate file
    if not file.filename:
        raise HTTPException(status_code=400, detail="No file provided")

    # Process upload
    file_id = await process_upload(file, user.id)

    return {
        "id": file_id,
        "filename": file.filename,
        "size": file.size
    }
```

## Best Practices

1. **Always use dependency injection** for authentication
2. **Validate all inputs** with Pydantic models
3. **Return appropriate HTTP status codes**
4. **Log errors** with appropriate context
5. **Use response_model** for automatic serialization
6. **Check permissions** before operations
7. **Use constants** for error messages
8. **Handle exceptions** at router level

## Common Patterns

### Pattern 1: Admin-only endpoints
```python
@router.post("/admin/action")
async def admin_action(user=Depends(get_admin_user)):
    # Only admins reach here
    pass
```

### Pattern 2: Owner or admin access
```python
def check_access(resource_user_id: str, current_user):
    if current_user.id != resource_user_id and current_user.role != "admin":
        raise HTTPException(status_code=403)
```

### Pattern 3: Optional authentication
```python
from typing import Optional

async def get_current_user_optional(
    request: Request
) -> Optional[User]:
    try:
        return await get_current_user(request)
    except:
        return None

@router.get("/public-or-private")
async def endpoint(user=Depends(get_current_user_optional)):
    if user:
        return private_data(user)
    return public_data()
```

## Testing Routes

```python
from fastapi.testclient import TestClient
from open_webui.main import app

client = TestClient(app)

def test_create_chat():
    response = client.post(
        "/api/v1/chats/new",
        json={"chat": {"messages": []}},
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 200
    assert "id" in response.json()

def test_unauthorized_access():
    response = client.get("/api/v1/chats/")
    assert response.status_code == 401
```
