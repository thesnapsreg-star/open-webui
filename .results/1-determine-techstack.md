# Tech Stack Analysis

## 1. Core Technology Analysis

### Programming Languages
- **TypeScript/JavaScript**: Primary frontend language (ES Module type)
- **Python 3.11+**: Backend language (required version: >=3.11, <3.13)
- **Svelte 5.0**: Component templating language

### Primary Framework
**SvelteKit 2.5+** - Full-stack meta-framework for building web applications
- Static adapter for generating static builds
- Server-side rendering (SSR) capabilities
- File-based routing
- Built-in API routes
- Version polling mechanism (git-based versioning)

### Secondary Frameworks

#### Frontend
- **Vite 5.4+**: Build tool and development server
- **TailwindCSS 4.0**: Utility-first CSS framework with PostCSS
- **TipTap 3.0**: Rich text editor framework built on ProseMirror
- **CodeMirror 6**: Code editor component with language support
- **Chart.js 4.5**: Data visualization
- **XYFlow/Svelte 0.1**: Flow diagram library
- **Mermaid 11.10**: Diagram and flowchart rendering

#### Backend
- **FastAPI 0.118**: Modern Python web framework for building APIs
- **Uvicorn 0.37**: ASGI server
- **Pydantic 2.11**: Data validation using Python type annotations
- **SQLAlchemy 2.0**: SQL toolkit and ORM
- **Peewee 3.18**: Alternative lightweight ORM
- **Alembic 1.14**: Database migration tool

### Tertiary Frameworks & Notable Libraries

#### AI/ML Stack
- **LangChain 0.3**: Framework for building LLM applications
- **Transformers**: Hugging Face transformers library
- **Sentence-Transformers 5.1**: Sentence embeddings
- **OpenAI/Anthropic/Google GenAI**: LLM provider SDKs
- **ChromaDB 1.0**: Vector database for embeddings
- **Accelerate**: PyTorch training acceleration
- **Tiktoken**: Tokenization for OpenAI models
- **MCP 1.14**: Model Context Protocol

#### Document Processing
- **PyPDF 6.0 / pdfjs-dist 5.4**: PDF processing
- **python-pptx 1.0**: PowerPoint processing
- **openpyxl 3.1 / pandas 2.2**: Excel processing
- **Markdown / Marked 9.1**: Markdown processing
- **Turndown 7.2**: HTML to Markdown conversion
- **Unstructured 0.18**: Document parsing

#### Real-time & Networking
- **Socket.IO (Python & JS)**: WebSocket communication for real-time features
- **httpx 0.28**: Async HTTP client with HTTP/2, SOCKS, Brotli support
- **aiohttp 3.12**: Async HTTP client/server

#### Authentication & Security
- **PyJWT 2.10**: JWT token handling
- **Authlib 1.6**: OAuth client library
- **Azure MSAL Browser 4.5**: Microsoft authentication
- **python-jose 3.5**: JOSE (JWE/JWS/JWT) implementation
- **bcrypt 5.0 / argon2-cffi 25.1**: Password hashing

#### Storage & Databases
- **Redis**: Caching and session storage (via starsessions)
- **pycrdt 0.12**: CRDT (Conflict-free Replicated Data Types) for collaboration
- **yjs 13.6 / y-prosemirror 1.3**: Real-time collaborative editing
- **IndexedDB (via idb 7.1)**: Client-side storage

#### Testing & Quality
- **Vitest 1.6**: Frontend unit testing
- **Cypress 13.15**: E2E testing (frontend)
- **Playwright 1.49**: E2E testing (backend)
- **ESLint 8.56 / Prettier 3.3**: Code linting and formatting
- **Black 25.9 / Pylint**: Python code formatting and linting

#### Internationalization
- **i18next 23.10**: Frontend i18n framework
- **i18next-browser-languagedetector 7.2**: Automatic language detection
- **i18next-parser 9.0**: Extract translation keys

#### Media & Graphics
- **Pillow 11.3**: Python image processing
- **opencv-python-headless 4.11**: Computer vision
- **MediaPipe 0.10**: ML solutions for media
- **html2canvas-pro 1.5**: Screenshot/canvas rendering
- **jsPDF 3.0**: PDF generation in browser

#### Code Execution & Sandboxing
- **Pyodide 0.28 / @pyscript/core 0.4**: Python in the browser (WebAssembly)
- **RestrictedPython 8.0**: Sandboxed Python execution

### State Management
- **Svelte Stores**: Built-in reactive state management
  - Writable stores for global state
  - Derived stores for computed values
  - Custom stores for complex state logic
- **Context API**: Component-level state sharing

### Supporting Technologies & Architectural Patterns

#### Frontend Utilities
- **DayJS 1.11**: Date manipulation
- **Fuse.js 7.0**: Fuzzy search
- **UUID 9.0**: Unique identifier generation
- **DOMPurify 3.2**: XSS sanitization
- **KaTeX 0.16**: LaTeX math rendering
- **Highlight.js 11.9**: Syntax highlighting
- **SortableJS 1.15**: Drag-and-drop lists
- **PanZoom 9.4**: Pan and zoom functionality
- **Focus-trap 7.6**: Accessibility keyboard navigation
- **Tippy.js 6.3**: Tooltips and popovers
- **Floating UI 1.7**: Positioning engine
- **bits-ui 0.21 / paneforge 0.0.6**: UI component primitives

#### Backend Utilities
- **APScheduler 3.10**: Background task scheduling
- **boto3 1.40 / azure-storage-blob 12.24**: Cloud storage (S3, Azure)
- **google-cloud-storage 2.19**: GCP storage
- **ldap3 2.9**: LDAP authentication
- **psutil**: System monitoring
- **loguru 0.7**: Logging
- **validators 0.35**: Data validation

#### Vector Databases & Search
- **Qdrant / Milvus / Pinecone / pgvector**: Multiple vector DB options
- **OpenSearch / Elasticsearch**: Search engines
- **rank-bm25 0.2**: BM25 ranking algorithm
- **ColBERT 0.2**: Late interaction retrieval model

#### Web Scraping & Search
- **ddgs 9.0**: DuckDuckGo search
- **youtube-transcript-api 1.2 / pytube 15.0**: YouTube data
- **Beautiful Soup (via unstructured)**: HTML parsing
- **firecrawl-py 4.5**: Web crawling

## 2. Domain Specificity Analysis

### Application Purpose
**Open WebUI** is a self-hosted, extensible AI chat platform designed to operate entirely offline while supporting various LLM (Large Language Model) providers. It serves as a unified interface for interacting with AI models with enterprise-grade features.

### Primary Problem Domain
- **AI Chat Interface**: User-friendly chat experience with multiple LLM providers (Ollama, OpenAI-compatible APIs, Google, Anthropic)
- **Knowledge Management**: RAG (Retrieval Augmented Generation) with document upload, processing, and vector search
- **Multi-tenancy**: User management, groups, permissions, RBAC (Role-Based Access Control)
- **Extensibility**: Plugin system via Pipelines, custom functions/tools, model management

### Mathematical/Business Logic Foundations

#### Vector Similarity Search
- Embedding generation using Sentence Transformers
- Cosine similarity for document retrieval
- Multiple vector database backends (ChromaDB, Qdrant, Milvus, etc.)
- Re-ranking with ColBERT or external rerankers

#### Token Management
- Token counting via Tiktoken
- Context window management for LLM requests
- Streaming token generation

#### Real-time Collaboration
- CRDT (Conflict-free Replicated Data Types) via pycrdt/yjs
- Operational transformation for collaborative text editing
- WebSocket-based synchronization

#### Authentication & Authorization
- JWT-based authentication
- OAuth 2.0 / OIDC support (Azure AD, Google, generic providers)
- SCIM 2.0 for enterprise user provisioning
- Role-based permissions with granular access control

### Supported User Workflows

#### Core User Journeys
1. **Chat with AI Models**
   - Select single or multiple models
   - Stream responses in real-time
   - Attach files/documents to messages
   - Use web search integration
   - Generate images via DALL-E/ComfyUI/AUTOMATIC1111
   - Voice/video call support

2. **Knowledge Base Management**
   - Upload documents (PDF, DOCX, PPTX, XLSX, etc.)
   - Process and embed documents
   - Query knowledge bases with RAG
   - Web scraping and URL ingestion
   - YouTube transcript integration

3. **Workspace Features**
   - Create and manage custom functions (Python)
   - Build custom tools with code editor
   - Manage prompts library
   - Model builder/customization
   - Playground for testing

4. **Administrative Tasks**
   - User and group management
   - Permission configuration
   - Model configuration and deployment
   - System settings (audio, images, documents, etc.)
   - Connection management (Ollama, OpenAI endpoints)
   - Evaluation and feedback system
   - Pipeline configuration

5. **Collaboration**
   - Channels for team communication
   - Shared chats with threading
   - Notes with collaborative editing
   - Real-time presence indicators

6. **Organization**
   - Folders for chat organization
   - Tags for categorization
   - Search across chats
   - Import/export functionality

### Essential Data Types and Structures

#### Core Domain Models

**User Domain**
- `User`: Authentication, profile, settings, roles, groups
- `Group`: User collections with shared permissions
- `OAuthSession`: OAuth token management

**Content Domain**
- `Chat`: Conversation container with metadata, sharing settings
- `Message`: Individual messages with content, attachments, references
- `Note`: Collaborative documents
- `Channel`: Team communication threads

**AI/LLM Domain**
- `Model`: LLM model configurations and metadata
- `Prompt`: Reusable prompt templates
- `Function`: Custom Python functions for LLM tools
- `Tool`: External tool integrations
- `Memory`: User/conversation memory storage

**Knowledge Domain**
- `Knowledge`: Knowledge base definitions
- `File`: Uploaded documents with processing status
- `Folder`: Organizational structure

**Evaluation Domain**
- `Feedback`: User feedback on model responses
- Arena evaluations for model comparison

**System Domain**
- `Config`: System-wide configuration
- `Tag`: Content categorization

#### Data Flow Patterns

**Message Processing Pipeline**
```
User Input → MessageInput Component → API Client → FastAPI Backend →
LLM Provider (Ollama/OpenAI/etc.) → Stream Response → WebSocket →
Frontend Display with Markdown/Code Highlighting
```

**RAG Pipeline**
```
Document Upload → File Processing (PyPDF/Unstructured) →
Text Chunking → Embedding Generation (Sentence Transformers) →
Vector Storage (ChromaDB/etc.) → Query → Vector Search →
Re-ranking (optional) → Context Assembly → LLM Augmentation
```

**Collaborative Editing**
```
User Edit → CRDT Operation → WebSocket Broadcast →
Merge with Remote Changes → Sync to Database →
Broadcast to Other Clients
```

## 3. Application Boundaries

### What Features/Functionality Are Clearly Within Scope

#### ✅ Core Features (Based on Existing Code)

**Chat & Messaging**
- Multi-model conversations (parallel model queries)
- Streaming responses with SSE (Server-Sent Events)
- Message threading and replies
- Chat history management
- Temporary/ephemeral chats
- Chat import/export
- Message regeneration and editing
- Artifacts/code execution results display

**AI Integration**
- Ollama model support
- OpenAI-compatible API integration
- Multiple LLM provider simultaneous use
- Model configuration and customization
- Function/tool calling
- Image generation (DALL-E, ComfyUI, AUTOMATIC1111)
- Audio transcription (Whisper)
- Speech synthesis (TTS)

**Knowledge & RAG**
- Document upload and processing (PDF, DOCX, PPTX, XLSX, etc.)
- Web page ingestion
- YouTube transcript extraction
- Vector database integration (ChromaDB, Qdrant, Milvus, etc.)
- Multiple embedding model support
- Web search integration (SearXNG, Google, Brave, DuckDuckGo, etc.)
- Document chunking strategies
- Re-ranking capabilities

**Workspace & Tools**
- Python function editor with code execution
- Custom tool creation
- Pyodide integration (Python in browser)
- Code sandbox with RestrictedPython
- Prompt library management
- Model builder/customization

**User Management**
- Authentication (local, OAuth, LDAP)
- User profiles and settings
- Group management
- Role-based access control (RBAC)
- SCIM 2.0 provisioning
- API key management

**Collaboration**
- Real-time channels
- Shared chats
- Collaborative notes (with CRDT)
- WebSocket-based presence
- User status indicators

**Organization**
- Folders and tags
- Search functionality
- Favorites/pinning
- Archives

**System Administration**
- Configuration management
- Connection management (Ollama, OpenAI endpoints)
- Pipeline configuration
- Database management
- Evaluation system
- Feedback collection
- Banner management

**Media & Visualization**
- Image display and generation
- PDF rendering
- Chart.js visualizations
- Vega/Vega-Lite charts
- Mermaid diagrams
- LaTeX math rendering
- Syntax highlighting
- Code block rendering

**Internationalization**
- Multi-language support via i18next
- Language detection
- RTL language support

**PWA Features**
- Offline capability (localhost)
- Mobile-responsive design
- Native app-like experience
- Desktop notifications

### What Functionality Is Incompatible with Current Design

#### ❌ Out of Scope / Architectural Constraints

**Data Storage Limitations**
- Real-time collaboration on chat messages (only notes support CRDT)
- Distributed multi-instance deployment without shared storage
- Blockchain or decentralized storage
- End-to-end encryption (server has access to all data)

**LLM Provider Constraints**
- Direct LLM model training or fine-tuning
- GPU-accelerated inference hosting (depends on external services)
- Built-in model quantization or optimization
- Native model compilation

**Architectural Patterns**
- Microservices architecture (monolithic Python backend)
- GraphQL API (REST-based)
- Server-side Svelte rendering (static adapter used)
- Native mobile apps (PWA only)
- Desktop Electron app (web-only)

**Real-time Features**
- WebRTC peer-to-peer (uses Socket.IO for server-mediated communication)
- Live video streaming (supports video calls but not streaming)
- Screen sharing (not implemented)

**Scale Limitations**
- Horizontal scaling without external session storage (uses file-based DB by default)
- Multi-region deployments
- Edge computing deployment

**Security Model**
- Zero-knowledge architecture (server-side processing required)
- Client-side encryption
- Federated identity without OAuth/LDAP

### Domain-Specific Libraries Suggesting Specialized Functionality

#### AI/ML Specialization
- **sentence-transformers**: Indicates focus on semantic search and embeddings
- **langchain/langchain-community**: Suggests LLM application patterns and integrations
- **transformers**: Indicates potential for local model inference
- **faster-whisper**: Specialized audio transcription
- **chromadb**: Purpose-built for vector similarity search

#### Document Intelligence
- **unstructured**: Advanced document parsing and structure extraction
- **pypdf/fpdf2**: PDF manipulation capabilities
- **python-pptx**: PowerPoint processing
- **azure-ai-documentintelligence**: OCR and document analysis
- **rapidocr-onnxruntime**: Optical character recognition
- **mineru/datalab-marker**: Specialized document loaders

#### Code Execution & Sandboxing
- **pyodide**: Python execution in browser (WebAssembly)
- **RestrictedPython**: Secure code evaluation
- **@pyscript/core**: Python in web environment

#### Collaborative Editing
- **yjs/pycrdt**: CRDT for conflict-free collaboration
- **prosemirror-collab**: Collaborative editing for ProseMirror
- **y-prosemirror**: Yjs binding for ProseMirror

#### Enterprise Features
- **ldap3**: LDAP directory integration
- **authlib**: OAuth/OIDC providers
- **azure-identity/azure-storage**: Azure ecosystem integration
- **google-auth-oauthlib/google-cloud-storage**: Google ecosystem
- **boto3**: AWS S3 integration

#### Evaluation & Testing
- **pytest/pytest-asyncio**: Backend testing
- **vitest**: Frontend unit testing
- **cypress/playwright**: End-to-end testing

#### Media Processing
- **pillow/opencv-python**: Image manipulation
- **mediapipe**: ML-powered media processing
- **pydub**: Audio processing
- **soundfile**: Audio I/O

These libraries indicate that Open WebUI is architected as an **enterprise-grade, self-hosted AI platform** with strong emphasis on:
1. Multi-provider LLM integration
2. Advanced RAG and knowledge management
3. Secure multi-tenancy
4. Real-time collaboration
5. Extensibility through plugins and custom functions
6. Document intelligence and processing
7. Evaluation and quality assurance

The tech stack supports both individual users and enterprise deployments, with clear boundaries around client-side-only features and full-stack AI application capabilities.
