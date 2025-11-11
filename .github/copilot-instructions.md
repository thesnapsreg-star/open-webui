# Open WebUI - GitHub Copilot Instructions

## Overview

This file provides AI coding assistants with comprehensive guidance for generating code that aligns with Open WebUI's architecture, conventions, and patterns. All patterns documented here are derived from actual observations of the codebase, not theoretical best practices.

**Purpose**: Help AI assistants generate features that integrate seamlessly with Open WebUI's existing architecture.

**Key Principles**:
- Follow observed patterns from the codebase
- Maintain consistency with existing file organization
- Respect architectural constraints and conventions
- Use the tech stack as implemented in the project

## Technology Stack Summary

### Frontend
- **Framework**: SvelteKit 2.5+ with Svelte 5.0
- **Language**: TypeScript
- **Styling**: TailwindCSS 4.0
- **State**: Svelte stores (centralized in `src/lib/stores/index.ts`)
- **API Client**: Native fetch API
- **Rich Text**: TipTap 3.0 (ProseMirror-based)
- **Code Editor**: CodeMirror 6
- **Real-time**: Socket.IO client
- **Build**: Vite 5.4+

### Backend
- **Framework**: FastAPI 0.118
- **Language**: Python 3.11+
- **ORM**: SQLAlchemy 2.0 (primary), Peewee 3.18 (legacy migrations)
- **Validation**: Pydantic 2.11
- **Database**: PostgreSQL, MySQL, or SQLite
- **Real-time**: Socket.IO (Python)
- **Auth**: JWT with PyJWT, OAuth via authlib
- **Vector DBs**: Abstract interface supporting ChromaDB, Qdrant, Milvus, Pgvector, etc.
- **LLM Integration**: OpenAI, Anthropic, Google GenAI SDKs + LangChain

## File Category Reference

### Svelte Components (`src/lib/components/`)

**What They Are**: Reusable UI components built with Svelte 5.0

**Categories**:
- `admin/` - Admin panel components (Settings, Users, Functions)
- `chat/` - Chat interface (Chat, Messages, MessageInput, ModelSelector)
- `channel/` - Team collaboration channels
- `workspace/` - Tools, Models, Prompts, Knowledge management
- `notes/` - Collaborative note-taking with CRDT
- `common/` - Reusable UI primitives (Modal, Button, Dropdown, Spinner)
- `layout/` - Layout components (Sidebar, Navbar)
- `icons/` - SVG icon components

**Representative Examples**:
```
src/lib/components/chat/Chat.svelte           # Main chat interface
src/lib/components/common/Modal.svelte        # Reusable modal
src/lib/components/admin/Settings.svelte      # Admin settings panel
```

**Conventions**:
- Import stores from `$lib/stores`
- Use `$storeName` syntax for reactivity
- Props via `export let propName: Type`
- Events via `createEventDispatcher()`
- Context via `getContext('key')`
- Lifecycle: `onMount()`, `onDestroy()`
- TailwindCSS for styling
- TypeScript for type safety

### API Clients (`src/lib/apis/`)

**What They Are**: TypeScript modules that communicate with backend

**Structure**: Each domain has an `index.ts` exporting async functions

**Representative Examples**:
```typescript
// src/lib/apis/chats/index.ts
export const createNewChat = async (token: string, chat: object, folderId: string | null) => {
	const res = await fetch(`${WEBUI_API_BASE_URL}/chats/new`, {
		method: 'POST',
		headers: {
			'Authorization': `Bearer ${token}`,
			'Content-Type': 'application/json'
		},
		body: JSON.stringify({ chat, folder_id: folderId })
	});
	if (!res.ok) throw await res.json();
	return res.json();
};
```

**Conventions**:
- Always use native `fetch` API
- Pass JWT token explicitly to each function
- Base URL from `$lib/constants`
- Error handling: throw parsed JSON on !res.ok
- Async/await pattern throughout

### Svelte Stores (`src/lib/stores/index.ts`)

**What They Are**: Global reactive state management

**All stores defined in single file**:
```typescript
export const user: Writable<SessionUser | undefined> = writable(undefined);
export const config: Writable<Config | undefined> = writable(undefined);
export const chatId = writable('');
export const chats = writable(null);
export const models: Writable<Model[]> = writable([]);
export const showSidebar = writable(false);
export const showSettings = writable(false);
```

**Conventions**:
- UI state: `show*` prefix (showSidebar, showModal)
- Entities: plural (chats, models, prompts)
- Current selection: singular (chatId, selectedFolder)
- Access in components via `$storeName`
- Update via `$store = value` or `store.update(fn)`

### SvelteKit Routes (`src/routes/`)

**What They Are**: File-based routing with special files

**Structure**:
- `+page.svelte` - Page component
- `+layout.svelte` - Layout wrapper
- `+page.ts` / `+page.js` - Page load function
- `+server.ts` - Server-only endpoint
- `(group)/` - Route groups (don't affect URL)
- `[param]/` - Dynamic routes

**Example**:
```
src/routes/
├── (app)/
│   ├── +layout.svelte
│   ├── chat/
│   │   └── [id]/
│   │       └── +page.svelte
│   └── workspace/
│       └── +page.svelte
└── auth/
    └── +page.svelte
```

### Backend API Routers (`backend/open_webui/routers/`)

**What They Are**: FastAPI route handlers with dependency injection

**Representative Example**:
```python
from fastapi import APIRouter, Depends, HTTPException, status
from open_webui.models.chats import ChatForm, ChatResponse, Chats
from open_webui.utils.auth import get_verified_user, get_admin_user

router = APIRouter()

@router.get("/", response_model=list[ChatTitleIdResponse])
def get_chats(user=Depends(get_verified_user)):
    return Chats.get_by_user_id(user.id)

@router.post("/new", response_model=ChatResponse)
async def create_chat(
    form_data: ChatForm,
    user=Depends(get_verified_user)
):
    chat = Chats.insert_new_chat(user.id, form_data.chat)
    return ChatResponse(**chat.model_dump())
```

**Conventions**:
- Authentication via `Depends(get_verified_user)` or `Depends(get_admin_user)`
- Permission checks via `has_permission()`
- Request models via Pydantic
- Always specify `response_model`
- Error handling with `HTTPException`

### Backend Database Models (`backend/open_webui/models/`)

**What They Are**: SQLAlchemy ORM models + Pydantic schemas + operation methods

**Structure**:
```python
# SQLAlchemy ORM Model
class Chat(Base):
    __tablename__ = "chat"
    id = Column(String, primary_key=True)
    user_id = Column(String)
    chat = Column(JSON)
    created_at = Column(BigInteger)

# Pydantic Model
class ChatModel(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: str
    user_id: str
    chat: dict
    created_at: int

# Operations Class
class Chats:
    @staticmethod
    def insert_new_chat(user_id: str, chat: dict) -> ChatModel:
        with get_db() as db:
            # ... database operations
            return ChatModel.model_validate(chat_obj)
```

**Conventions**:
- Always use `with get_db() as db:` context manager
- Timestamps as `BigInteger` (epoch milliseconds)
- JSON columns for flexible data
- Static methods for all operations
- Return Pydantic models, not ORM objects

### Utilities

**Frontend** (`src/lib/utils/`):
- Pure functions for data transformation
- Exported as named functions
- TypeScript type annotations

**Backend** (`backend/open_webui/utils/`):
- `auth.py` - Authentication helpers
- `access_control.py` - Permission checking
- `chat.py` - Chat-specific utilities
- `files.py` - File handling
- `tools.py` - Tool/function utilities

## Feature Scaffold Guide

### Adding a New Chat Feature

When building a new chat-related feature, create these files in order:

**1. Backend Database Model** (`backend/open_webui/models/chat_feature.py`)
```python
from sqlalchemy import Column, String, JSON, BigInteger
from open_webui.internal.db import Base, get_db
from pydantic import BaseModel, ConfigDict

class ChatFeature(Base):
    __tablename__ = "chat_feature"
    id = Column(String, primary_key=True)
    chat_id = Column(String)
    data = Column(JSON)
    created_at = Column(BigInteger)

class ChatFeatureModel(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: str
    chat_id: str
    data: dict
    created_at: int

class ChatFeatures:
    @staticmethod
    def insert(chat_id: str, data: dict) -> ChatFeatureModel:
        with get_db() as db:
            # implementation
            pass
```

**2. Backend API Router** (`backend/open_webui/routers/chat_features.py`)
```python
from fastapi import APIRouter, Depends
from open_webui.utils.auth import get_verified_user
from open_webui.models.chat_feature import ChatFeatures, ChatFeatureModel

router = APIRouter()

@router.get("/{chat_id}", response_model=list[ChatFeatureModel])
def get_features(chat_id: str, user=Depends(get_verified_user)):
    return ChatFeatures.get_by_chat_id(chat_id)

@router.post("/", response_model=ChatFeatureModel)
async def create_feature(
    form_data: ChatFeatureForm,
    user=Depends(get_verified_user)
):
    return ChatFeatures.insert(form_data.chat_id, form_data.data)
```

**3. Register Router** (`backend/open_webui/main.py`)
```python
from open_webui.routers import chat_features

app.include_router(
    chat_features.router,
    prefix="/api/v1/chat-features",
    tags=["chat-features"]
)
```

**4. Frontend API Client** (`src/lib/apis/chat-features/index.ts`)
```typescript
import { WEBUI_API_BASE_URL } from '$lib/constants';

export const getChatFeatures = async (token: string, chatId: string) => {
	const res = await fetch(`${WEBUI_API_BASE_URL}/chat-features/${chatId}`, {
		headers: { 'Authorization': `Bearer ${token}` }
	});
	if (!res.ok) throw await res.json();
	return res.json();
};

export const createChatFeature = async (token: string, data: object) => {
	const res = await fetch(`${WEBUI_API_BASE_URL}/chat-features/`, {
		method: 'POST',
		headers: {
			'Authorization': `Bearer ${token}`,
			'Content-Type': 'application/json'
		},
		body: JSON.stringify(data)
	});
	if (!res.ok) throw await res.json();
	return res.json();
};
```

**5. Svelte Component** (`src/lib/components/chat/ChatFeature.svelte`)
```svelte
<script lang="ts">
	import { onMount } from 'svelte';
	import { chatId, user } from '$lib/stores';
	import { getChatFeatures, createChatFeature } from '$lib/apis/chat-features';
	import { toast } from 'svelte-sonner';

	let features = [];
	let isLoading = false;

	$: if ($chatId) {
		loadFeatures($chatId);
	}

	async function loadFeatures(id: string) {
		isLoading = true;
		try {
			const token = localStorage.getItem('token');
			features = await getChatFeatures(token, id);
		} catch (error) {
			toast.error('Failed to load features');
		} finally {
			isLoading = false;
		}
	}

	async function handleCreate() {
		try {
			const token = localStorage.getItem('token');
			await createChatFeature(token, { chat_id: $chatId, data: {} });
			await loadFeatures($chatId);
			toast.success('Feature created');
		} catch (error) {
			toast.error('Failed to create feature');
		}
	}
</script>

<div class="feature-container">
	{#if isLoading}
		<Spinner />
	{:else}
		{#each features as feature (feature.id)}
			<div class="feature-item">{feature.data}</div>
		{/each}
	{/if}

	<button on:click={handleCreate}>Create</button>
</div>
```

**6. Integrate Component** into parent chat component

### Adding a New Admin Setting

**1. Add to backend config** (`backend/open_webui/config.py`)
**2. Create admin component** (`src/lib/components/admin/Settings/FeatureName.svelte`)
**3. Import in Settings** (`src/lib/components/admin/Settings.svelte`)
**4. Add API endpoint** if needed

### Adding a New Vector Database Adapter

**1. Create adapter** (`backend/open_webui/retrieval/vector/dbs/new_db.py`)
```python
from open_webui.retrieval.vector.main import VectorDBBase
from typing import List, Optional

class NewVectorDB(VectorDBBase):
    def __init__(self, url: str):
        # initialization

    def has_collection(self, collection_name: str) -> bool:
        # implementation

    def insert(self, collection_name: str, items: List[VectorItem]) -> None:
        # implementation

    # ... implement all abstract methods
```

**2. Register in factory** (`backend/open_webui/retrieval/vector/factory.py`)

## Integration Rules

### Frontend Integration

**State Management**:
- All global state MUST be in `src/lib/stores/index.ts`
- UI state MUST use `show*` prefix
- Access stores in components via `$storeName` syntax
- Never manually subscribe/unsubscribe

**Component Structure**:
- Organize by domain (`chat/`, `admin/`, `workspace/`, etc.)
- Place reusable components in `common/`
- Use TypeScript for all new components
- Import order: Svelte → SvelteKit → Stores → APIs → Utils → Types → Components → External

**API Calls**:
- All API calls MUST go through API client functions in `src/lib/apis/`
- Always pass JWT token explicitly
- Use native fetch API
- Handle errors with try/catch and toast notifications

**Routing**:
- Follow SvelteKit file-based routing
- Use `+page.svelte` for pages
- Use `+layout.svelte` for shared layouts
- Dynamic routes via `[param]` folders

### Backend Integration

**Authentication**:
- ALL protected endpoints MUST use `Depends(get_verified_user)` or `Depends(get_admin_user)`
- Permission checks via `has_permission()` utility
- JWT tokens in Authorization header

**Database Operations**:
- ALWAYS use `with get_db() as db:` context manager
- Operations in static methods of domain classes
- Return Pydantic models, not ORM objects
- Timestamps as BigInteger (epoch milliseconds)

**API Endpoints**:
- ALWAYS specify `response_model`
- Use Pydantic models for request/response validation
- Follow REST conventions (GET, POST, PUT, DELETE)
- Error handling with HTTPException

**Vector Database**:
- All vector DB implementations MUST inherit from `VectorDBBase`
- Implement all abstract methods
- Register in factory pattern

### Cross-Cutting Rules

**Error Handling**:
- Frontend: try/catch with toast notifications
- Backend: HTTPException with appropriate status codes
- Log all errors at appropriate levels

**Real-time Communication**:
- Use Socket.IO for bidirectional communication
- Socket stored in Svelte store
- Events authenticated on backend

**File Organization**:
- Frontend aliases via `$lib/*`
- Backend imports via `open_webui.*`
- Keep related files together by domain

## Example Prompt Usage

### Example 1: Add New Chat Feature

**User Prompt**: "Add a feature to bookmark specific messages within a chat"

**Expected AI Behavior**:
1. Create `backend/open_webui/models/bookmarks.py` with:
   - `Bookmark` SQLAlchemy model
   - `BookmarkModel` Pydantic model
   - `Bookmarks` operations class
2. Create `backend/open_webui/routers/bookmarks.py` with endpoints
3. Register router in `main.py`
4. Create `src/lib/apis/bookmarks/index.ts` with API functions
5. Create `src/lib/components/chat/MessageBookmark.svelte` component
6. Integrate into `src/lib/components/chat/Messages/Message.svelte`

**Generated Files**:
- `backend/open_webui/models/bookmarks.py`
- `backend/open_webui/routers/bookmarks.py`
- `src/lib/apis/bookmarks/index.ts`
- `src/lib/components/chat/MessageBookmark.svelte`

### Example 2: Add New Admin Setting

**User Prompt**: "Add an admin setting to control maximum message length"

**Expected AI Behavior**:
1. Add `MAX_MESSAGE_LENGTH` to `backend/open_webui/config.py`
2. Create config API endpoint if needed
3. Create `src/lib/components/admin/Settings/MessageLimits.svelte`
4. Import component in `src/lib/components/admin/Settings.svelte`
5. Add validation in message input component

**Generated Files**:
- `src/lib/components/admin/Settings/MessageLimits.svelte`
- Modified: `backend/open_webui/config.py`
- Modified: `src/lib/components/admin/Settings.svelte`

### Example 3: Add New Vector Database Support

**User Prompt**: "Add support for Weaviate vector database"

**Expected AI Behavior**:
1. Create `backend/open_webui/retrieval/vector/dbs/weaviate.py`
2. Implement `WeaviateVectorDB` class inheriting from `VectorDBBase`
3. Implement all required methods (has_collection, insert, search, etc.)
4. Register in vector DB factory
5. Add configuration options

**Generated Files**:
- `backend/open_webui/retrieval/vector/dbs/weaviate.py`
- Modified: `backend/open_webui/retrieval/vector/factory.py`

---

## Quick Reference

### Frontend Patterns
- **Stores**: `$lib/stores/index.ts` - access via `$storeName`
- **Components**: Organize by domain, use TypeScript
- **API Calls**: Via `$lib/apis/*` with explicit token passing
- **Styling**: TailwindCSS utilities
- **State**: Reactive declarations with `$:`

### Backend Patterns
- **Auth**: `Depends(get_verified_user)` or `Depends(get_admin_user)`
- **Database**: `with get_db() as db:`
- **Models**: SQLAlchemy + Pydantic + Operations class
- **Routes**: `response_model` always specified
- **Errors**: `HTTPException` with status codes

### File Naming
- **Frontend Components**: PascalCase (`ChatMessage.svelte`)
- **Frontend Files**: kebab-case or camelCase
- **Backend Files**: snake_case (`chat_router.py`)
- **Backend Classes**: PascalCase (`ChatModel`)

### Import Paths
- **Frontend**: `$lib/stores`, `$lib/apis`, `$lib/utils`, `$lib/components`
- **Backend**: `open_webui.models`, `open_webui.routers`, `open_webui.utils`
