# Frontend State Management Domain

## Overview
Open WebUI uses Svelte's built-in store system for global state management. All stores are centralized in a single file for easy discovery and management.

## Location
- **Primary**: `src/lib/stores/index.ts`

## Core Patterns

### 1. Store Definitions

All global state is defined using Svelte's `writable` store:

```typescript
// From src/lib/stores/index.ts
import { type Writable, writable } from 'svelte/store';

// Backend/Config stores
export const WEBUI_NAME = writable(APP_NAME);
export const WEBUI_VERSION = writable(null);
export const config: Writable<Config | undefined> = writable(undefined);
export const user: Writable<SessionUser | undefined> = writable(undefined);

// UI State stores
export const mobile = writable(false);
export const theme = writable('system');
export const showSidebar = writable(false);
export const showSettings = writable(false);
export const showControls = writable(false);

// Domain Entity stores
export const chatId = writable('');
export const chats = writable(null);
export const models: Writable<Model[]> = writable([]);
export const prompts: Writable<null | Prompt[]> = writable(null);
export const tools = writable(null);
export const functions = writable(null);
```

### 2. Store Access in Components

Stores are accessed using the `$` prefix syntax in Svelte components:

```svelte
<!-- From src/lib/components/chat/Chat.svelte -->
<script lang="ts">
	import {
		chatId,
		chats,
		config,
		models,
		settings,
		showSidebar,
		user
	} from '$lib/stores';

	// Access store value directly with $
	$: if ($chatId) {
		loadChatData($chatId);
	}

	// Update store value
	function toggleSidebar() {
		$showSidebar = !$showSidebar;
	}
</script>

{#if $user}
	<div>Welcome, {$user.name}</div>
{/if}
```

### 3. Programmatic Store Updates

Outside of Svelte components, use the `.set()`, `.update()` methods:

```typescript
import { chatId, chats } from '$lib/stores';
import { get } from 'svelte/store';

// Get current value
const currentChatId = get(chatId);

// Set new value
chatId.set('new-chat-id');

// Update based on current value
chats.update(currentChats => {
	return [...currentChats, newChat];
});
```

## Store Categories

### Backend/Configuration Stores
- `WEBUI_NAME` - Application name
- `WEBUI_VERSION` - Application version
- `config` - Backend configuration object
- `user` - Current authenticated user

### UI State Stores
All UI state stores follow the `show*` naming pattern:
- `showSidebar` - Sidebar visibility
- `showSettings` - Settings modal visibility
- `showControls` - Chat controls visibility
- `showArtifacts` - Artifacts panel visibility
- `showCallOverlay` - Video call overlay visibility

### Domain Entity Stores
Entity stores are typically plural and hold collections:
- `chats` - List of user chats
- `models` - Available AI models
- `prompts` - Prompt templates
- `tools` - Available tools
- `functions` - Custom functions
- `knowledge` - Knowledge bases

### Current Selection Stores
Stores that track current/active items:
- `chatId` - Current chat ID
- `chatTitle` - Current chat title
- `selectedFolder` - Currently selected folder

### Real-time Stores
- `socket` - Socket.IO connection
- `activeUserIds` - Currently online users
- `audioQueue` - Audio playback queue

## Architectural Constraints

### ✅ DO
- Define all global stores in `src/lib/stores/index.ts`
- Use `writable()` for mutable state
- Use type annotations for store values
- Access stores with `$storeName` in components
- Use descriptive names (showSidebar, not isOpen)

### ❌ DON'T
- Create custom store implementations
- Create multiple store files
- Use stores for component-local state
- Manually subscribe/unsubscribe in components (use $ syntax)
- Export store instances from components

## Real-World Examples

### Example 1: Chat Management
```typescript
// From src/lib/components/chat/Chat.svelte
import { chatId, chats, user } from '$lib/stores';
import { getChatById, updateChatById } from '$lib/apis/chats';

let chatData = null;

// Reactive statement watches chatId
$: if ($chatId) {
	loadChat($chatId);
}

async function loadChat(id: string) {
	const token = localStorage.getItem('token');
	chatData = await getChatById(token, id);
}

async function saveChat() {
	const token = localStorage.getItem('token');
	await updateChatById(token, $chatId, chatData);

	// Update chats list in store
	chats.update(allChats => {
		const index = allChats.findIndex(c => c.id === $chatId);
		if (index >= 0) {
			allChats[index] = chatData;
		}
		return allChats;
	});
}
```

### Example 2: Theme Management
```typescript
// Theme store usage
import { theme } from '$lib/stores';
import { onMount } from 'svelte';

onMount(() => {
	// Load theme from localStorage
	const savedTheme = localStorage.getItem('theme') || 'system';
	theme.set(savedTheme);

	// Apply theme class to document
	document.documentElement.setAttribute('data-theme', savedTheme);
});

// Subscribe to theme changes
theme.subscribe(value => {
	if (value) {
		localStorage.setItem('theme', value);
		document.documentElement.setAttribute('data-theme', value);
	}
});
```

### Example 3: Modal Visibility
```svelte
<script>
	import { showSettings } from '$lib/stores';

	function openSettings() {
		$showSettings = true;
	}

	function closeSettings() {
		$showSettings = false;
	}
</script>

<button on:click={openSettings}>Open Settings</button>

{#if $showSettings}
	<SettingsModal on:close={closeSettings} />
{/if}
```

## Integration with Components

Stores integrate seamlessly with Svelte's reactivity:

```svelte
<script>
	import { chatId, chats, models } from '$lib/stores';

	// Derived value
	$: currentChat = $chats?.find(c => c.id === $chatId);

	// Computed property
	$: availableModels = $models.filter(m => m.is_active);

	// Watch multiple stores
	$: if ($chatId && $models) {
		updateChatModels($chatId, $models);
	}
</script>

<div>
	<h2>{currentChat?.title || 'New Chat'}</h2>
	<p>Available Models: {availableModels.length}</p>
</div>
```

## Best Practices

1. **Single Source of Truth**: All global state in one store file
2. **Type Safety**: Use TypeScript types for store values
3. **Reactive by Default**: Use `$:` for derived values
4. **Local State for UI**: Use local variables for component-specific UI state
5. **Clear Naming**: Use descriptive names that indicate purpose
6. **Minimal Stores**: Don't create stores for everything - use props and context for component trees

## Common Patterns

### Loading States
```typescript
export const isLoading = writable(false);
export const loadingMessage = writable('');

// Usage
isLoading.set(true);
loadingMessage.set('Loading chats...');
// ... perform operation
isLoading.set(false);
```

### Pagination States
```typescript
export const currentChatPage = writable(1);
export const scrollPaginationEnabled = writable(false);
```

### Temporary States
```typescript
export const temporaryChatEnabled = writable(false);
```

## Testing Stores

```typescript
import { get } from 'svelte/store';
import { chatId, chats } from '$lib/stores';

describe('Chat Stores', () => {
	it('should update chatId', () => {
		chatId.set('test-123');
		expect(get(chatId)).toBe('test-123');
	});

	it('should add chat to chats list', () => {
		chats.set([]);
		chats.update(list => [...list, { id: '1', title: 'Test' }]);
		expect(get(chats)).toHaveLength(1);
	});
});
```
