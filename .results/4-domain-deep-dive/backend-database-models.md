# Backend Database Models Domain

## Overview
Open WebUI uses SQLAlchemy ORM for database operations with Pydantic models for validation and serialization.

## Location
- **Primary**: `backend/open_webui/models/`
- **Base**: `backend/open_webui/internal/db.py`

## Core Pattern

### 1. Model Definition

```python
# From backend/open_webui/models/chats.py
import logging
import time
from typing import Optional
from pydantic import BaseModel, ConfigDict
from sqlalchemy import BigInteger, Boolean, Column, String, Text, JSON, Index

from open_webui.internal.db import Base, get_db

class Chat(Base):
    """SQLAlchemy ORM Model"""
    __tablename__ = "chat"

    id = Column(String, primary_key=True)
    user_id = Column(String)
    title = Column(Text)
    chat = Column(JSON)  # Stores messages and metadata

    created_at = Column(BigInteger)
    updated_at = Column(BigInteger)

    share_id = Column(Text, unique=True, nullable=True)
    archived = Column(Boolean, default=False)
    pinned = Column(Boolean, default=False, nullable=True)
    folder_id = Column(Text, nullable=True)

    meta = Column(JSON, server_default="{}")

    __table_args__ = (
        Index("folder_id_idx", "folder_id"),
        Index("user_id_pinned_idx", "user_id", "pinned"),
        Index("user_id_archived_idx", "user_id", "archived"),
        Index("updated_at_user_id_idx", "updated_at", "user_id"),
    )

class ChatModel(BaseModel):
    """Pydantic Model for validation/serialization"""
    model_config = ConfigDict(from_attributes=True)

    id: str
    user_id: str
    title: str
    chat: dict

    created_at: int  # timestamp in epoch
    updated_at: int  # timestamp in epoch

    share_id: Optional[str] = None
    archived: bool = False
    pinned: Optional[bool] = False
    folder_id: Optional[str] = None
    meta: dict = {}
```

### 2. Database Operations Class

```python
class Chats:
    """Static methods for database operations"""

    @staticmethod
    def insert_new_chat(user_id: str, chat: dict, folder_id: Optional[str] = None) -> ChatModel:
        """Create a new chat"""
        with get_db() as db:
            id = str(uuid.uuid4())
            timestamp = int(time.time())

            chat_obj = Chat(
                **{
                    "id": id,
                    "user_id": user_id,
                    "title": chat.get("title", "New Chat"),
                    "chat": chat,
                    "created_at": timestamp,
                    "updated_at": timestamp,
                    "folder_id": folder_id,
                }
            )

            db.add(chat_obj)
            db.commit()
            db.refresh(chat_obj)

            return ChatModel.model_validate(chat_obj)

    @staticmethod
    def get_chat_by_id(id: str) -> Optional[ChatModel]:
        """Get a chat by ID"""
        with get_db() as db:
            chat = db.query(Chat).filter(Chat.id == id).first()
            return ChatModel.model_validate(chat) if chat else None

    @staticmethod
    def get_chat_by_id_and_user_id(id: str, user_id: str) -> Optional[ChatModel]:
        """Get a chat by ID and verify ownership"""
        with get_db() as db:
            chat = (
                db.query(Chat)
                .filter(Chat.id == id, Chat.user_id == user_id)
                .first()
            )
            return ChatModel.model_validate(chat) if chat else None

    @staticmethod
    def get_chat_title_id_list_by_user_id(
        user_id: str,
        skip: int = 0,
        limit: int = 50,
        include_pinned: bool = False,
        include_folders: bool = False
    ) -> list[ChatTitleIdResponse]:
        """Get list of chats for a user with pagination"""
        with get_db() as db:
            query = (
                db.query(Chat)
                .filter(Chat.user_id == user_id)
                .filter(Chat.archived == False)
            )

            if not include_pinned:
                query = query.filter(Chat.pinned == False)

            if not include_folders:
                query = query.filter(Chat.folder_id == None)

            chats = (
                query.order_by(Chat.updated_at.desc())
                .offset(skip)
                .limit(limit)
                .all()
            )

            return [
                ChatTitleIdResponse(
                    id=chat.id,
                    title=chat.title,
                    updated_at=chat.updated_at,
                    pinned=chat.pinned or False
                )
                for chat in chats
            ]

    @staticmethod
    def update_chat_by_id(id: str, chat: dict) -> Optional[ChatModel]:
        """Update an existing chat"""
        with get_db() as db:
            chat_obj = db.query(Chat).filter(Chat.id == id).first()

            if chat_obj:
                chat_obj.chat = chat
                chat_obj.title = chat.get("title", chat_obj.title)
                chat_obj.updated_at = int(time.time())

                db.commit()
                db.refresh(chat_obj)

                return ChatModel.model_validate(chat_obj)
            return None

    @staticmethod
    def delete_chat_by_id(id: str) -> bool:
        """Delete a chat by ID"""
        with get_db() as db:
            result = db.query(Chat).filter(Chat.id == id).delete()
            db.commit()
            return result > 0

    @staticmethod
    def delete_chats_by_user_id(user_id: str) -> bool:
        """Delete all chats for a user"""
        with get_db() as db:
            result = db.query(Chat).filter(Chat.user_id == user_id).delete()
            db.commit()
            return result > 0
```

### 3. Database Context Manager

```python
# From backend/open_webui/internal/db.py
from contextlib import contextmanager
from sqlalchemy.orm import scoped_session, sessionmaker

Session = scoped_session(sessionmaker(bind=engine))

@contextmanager
def get_db():
    """Database session context manager"""
    db = Session()
    try:
        yield db
    except Exception:
        db.rollback()
        raise
    finally:
        db.close()

# Usage
with get_db() as db:
    user = db.query(User).filter(User.id == user_id).first()
    # ... operations
```

### 4. Relationships and Joins

```python
# From backend/open_webui/models/chats.py
from sqlalchemy import ForeignKey
from sqlalchemy.orm import relationship, joinedload

class Chat(Base):
    __tablename__ = "chat"

    id = Column(String, primary_key=True)
    user_id = Column(String, ForeignKey("user.id"))
    folder_id = Column(String, ForeignKey("folder.id"), nullable=True)

    # Relationships
    user = relationship("User", back_populates="chats")
    folder = relationship("Folder", back_populates="chats")
    tags = relationship("Tag", secondary="chat_tag", back_populates="chats")

# Query with joins
@staticmethod
def get_chat_with_user(chat_id: str):
    with get_db() as db:
        chat = (
            db.query(Chat)
            .options(joinedload(Chat.user))
            .filter(Chat.id == chat_id)
            .first()
        )
        return ChatModel.model_validate(chat) if chat else None
```

### 5. Complex Queries

```python
from sqlalchemy import func, or_, and_

@staticmethod
def search_chats(user_id: str, query: str, limit: int = 10):
    """Full-text search in chats"""
    with get_db() as db:
        chats = (
            db.query(Chat)
            .filter(
                and_(
                    Chat.user_id == user_id,
                    or_(
                        Chat.title.ilike(f"%{query}%"),
                        Chat.chat["messages"].astext.ilike(f"%{query}%")
                    )
                )
            )
            .order_by(Chat.updated_at.desc())
            .limit(limit)
            .all()
        )
        return [ChatModel.model_validate(chat) for chat in chats]

@staticmethod
def get_chat_statistics(user_id: str):
    """Aggregate statistics"""
    with get_db() as db:
        stats = (
            db.query(
                func.count(Chat.id).label("total_chats"),
                func.sum(func.json_array_length(Chat.chat["messages"])).label("total_messages"),
                func.max(Chat.updated_at).label("last_activity")
            )
            .filter(Chat.user_id == user_id)
            .first()
        )
        return {
            "total_chats": stats.total_chats or 0,
            "total_messages": stats.total_messages or 0,
            "last_activity": stats.last_activity
        }
```

## Best Practices

1. **Always use `get_db()` context manager** for database operations
2. **Define indexes** for frequently queried columns
3. **Use Pydantic models** for validation and serialization
4. **Timestamps as BigInteger** (epoch milliseconds)
5. **JSON columns** for flexible structured data
6. **Rollback on exceptions** (handled by context manager)
7. **Use `model_validate()`** to convert ORM to Pydantic
8. **Filter by user_id** to enforce ownership

## Common Patterns

### Pattern 1: Soft Delete
```python
archived = Column(Boolean, default=False)

@staticmethod
def archive_chat(chat_id: str):
    with get_db() as db:
        chat = db.query(Chat).filter(Chat.id == chat_id).first()
        if chat:
            chat.archived = True
            chat.updated_at = int(time.time())
            db.commit()
```

### Pattern 2: Upsert
```python
@staticmethod
def upsert_setting(user_id: str, key: str, value: dict):
    with get_db() as db:
        setting = db.query(Setting).filter(
            Setting.user_id == user_id,
            Setting.key == key
        ).first()

        if setting:
            setting.value = value
            setting.updated_at = int(time.time())
        else:
            setting = Setting(
                id=str(uuid.uuid4()),
                user_id=user_id,
                key=key,
                value=value,
                created_at=int(time.time()),
                updated_at=int(time.time())
            )
            db.add(setting)

        db.commit()
        return SettingModel.model_validate(setting)
```

### Pattern 3: Batch Operations
```python
@staticmethod
def bulk_update_folders(chat_ids: list[str], folder_id: str):
    with get_db() as db:
        db.query(Chat).filter(
            Chat.id.in_(chat_ids)
        ).update(
            {Chat.folder_id: folder_id},
            synchronize_session=False
        )
        db.commit()
```

## Testing

```python
import pytest
from open_webui.models.chats import Chats, ChatForm

def test_create_chat():
    chat_data = {"title": "Test", "messages": []}
    chat = Chats.insert_new_chat("user-123", chat_data)

    assert chat.id is not None
    assert chat.user_id == "user-123"
    assert chat.title == "Test"

def test_get_chat_by_id():
    chat = Chats.get_chat_by_id("existing-id")
    assert chat is not None
    assert chat.id == "existing-id"
```
