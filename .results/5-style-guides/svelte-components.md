# Svelte Components Style Guide

## Project-Specific Conventions

This document captures the unique patterns and conventions used specifically in Open WebUI's Svelte components.

## File Structure

### Standard Component Template

```svelte
<script lang="ts">
	// 1. Svelte imports (lifecycle, stores)
	import { onMount, onDestroy, tick, getContext } from 'svelte';
	import { get, type Writable } from 'svelte/store';

	// 2. SvelteKit imports
	import { goto } from '$app/navigation';
	import { page } from '$app/stores';

	// 3. Global stores (from $lib/stores)
	import {
		chatId,
		user,
		config,
		showSidebar,
		models
	} from '$lib/stores';

	// 4. API clients
	import { getChatById, updateChatById } from '$lib/apis/chats';
	import { getModels } from '$lib/apis/models';

	// 5. Utilities
	import { copyToClipboard, formatDate } from '$lib/utils';

	// 6. Types
	import type { Chat, Model } from '$lib/types';

	// 7. Child components
	import Button from '../common/Button.svelte';
	import Modal from '../common/Modal.svelte';

	// 8. Third-party libraries
	import { toast } from 'svelte-sonner';
	import { v4 as uuidv4 } from 'uuid';

	// Props (export let)
	export let prop1: string;
	export let prop2 = 'default value';

	// Local state variables
	let localState = '';
	let isLoading = false;

	// Reactive declarations
	$: derivedValue = prop1.toUpperCase();
	$: if ($chatId) {
		loadChat($chatId);
	}

	// Functions
	async function loadChat(id: string) {
		// implementation
	}

	// Lifecycle
	onMount(() => {
		// initialization
	});

	onDestroy(() => {
		// cleanup
	});
</script>

<!-- Template -->
<div class="container">
	<!-- content -->
</div>

<!-- Styles -->
<style>
	.container {
		/* styles */
	}
</style>
```

## Import Organization

### Order of Imports (Strictly Followed)
1. Svelte core (`svelte`, `svelte/store`, `svelte/motion`, `svelte/transition`)
2. SvelteKit (`$app/navigation`, `$app/stores`)
3. Project stores (`$lib/stores`)
4. API clients (`$lib/apis/*`)
5. Utilities (`$lib/utils`)
6. Types (`$lib/types` or `type` imports)
7. Components (child components)
8. Third-party libraries
9. Assets (CSS, JSON)

### Example from Real Code
```svelte
<script lang="ts">
	import { toast } from 'svelte-sonner';
	import { PaneGroup, Pane, PaneResizer } from 'paneforge';

	import { getContext, onDestroy, onMount, tick } from 'svelte';
	import { fade } from 'svelte/transition';
	const i18n: Writable<i18nType> = getContext('i18n');

	import { goto } from '$app/navigation';
	import { page } from '$app/stores';

	import {
		chatId,
		chats,
		config,
		models,
		settings,
		showSidebar,
		user
	} from '$lib/stores';

	import {
		getChatById,
		updateChatById
	} from '$lib/apis/chats';
</script>
```

## Store Access Patterns

### Always Use $ Prefix
```svelte
<!-- ❌ DON'T -->
<script>
	import { chatId } from '$lib/stores';
	import { get } from 'svelte/store';

	let id = get(chatId); // Manual get
</script>

<!-- ✅ DO -->
<script>
	import { chatId } from '$lib/stores';

	$: console.log($chatId); // Auto-reactive
</script>

{#if $user}
	<p>Welcome {$user.name}</p>
{/if}
```

### Store Updates
```svelte
<script>
	import { showSidebar } from '$lib/stores';

	// ✅ Direct assignment
	function toggle() {
		$showSidebar = !$showSidebar;
	}

	// ✅ Update method for complex state
	chats.update(list => [...list, newChat]);
</script>
```

## Reactive Declarations

### Watch Store Changes
```svelte
<script>
	import { chatId } from '$lib/stores';

	// ✅ React to chatId changes
	$: if ($chatId) {
		loadChat($chatId);
	}

	// ✅ Multiple dependencies
	$: if ($chatId && $user) {
		loadChatForUser($chatId, $user.id);
	}
</script>
```

### Derived Values
```svelte
<script>
	$: currentChat = $chats?.find(c => c.id === $chatId);
	$: availableModels = $models.filter(m => m.is_active);
	$: hasMessages = currentChat?.messages?.length > 0;
</script>
```

## Event Handling

### Standard Pattern
```svelte
<script>
	import { createEventDispatcher } from 'svelte';

	const dispatch = createEventDispatcher();

	function handleClick() {
		dispatch('custom-event', { data: 'value' });
	}
</script>

<button on:click={handleClick}>Click</button>
<button on:click={() => $showModal = true}>Inline</button>
```

### Event Modifiers
```svelte
<!-- Prevent default and stop propagation -->
<form on:submit|preventDefault={handleSubmit}>
	<input on:keydown|stopPropagation={handleKey} />
</form>
```

## Conditional Rendering

### Project Pattern
```svelte
{#if $isLoading}
	<Spinner />
{:else if error}
	<ErrorMessage {error} />
{:else if $user}
	<Content />
{:else}
	<LoginPrompt />
{/if}
```

### Lists with Keys
```svelte
{#each messages as message (message.id)}
	<Message {message} />
{:else}
	<EmptyState />
{/each}
```

## Prop Patterns

### Type Annotations
```svelte
<script lang="ts">
	import type { Chat } from '$lib/types';

	export let chat: Chat;
	export let isActive: boolean = false;
	export let onUpdate: (chat: Chat) => void = () => {};
	export let options: {
		showActions?: boolean;
		maxLength?: number;
	} = {};
</script>
```

### Prop Spreading
```svelte
<script>
	export let ...restProps;
</script>

<div {...restProps} class="custom">
	<!-- content -->
</div>
```

## Class Binding

### Project Pattern
```svelte
<script>
	let isActive = false;
	let variant = 'primary';
</script>

<!-- ✅ Conditional classes -->
<div
	class="message"
	class:active={isActive}
	class:user={message.role === 'user'}
	class:assistant={message.role === 'assistant'}
>
	Content
</div>

<!-- ✅ Dynamic class names -->
<button class="btn btn-{variant}">
	Click me
</button>
```

## Tailwind CSS Conventions

### Used Throughout Project
```svelte
<div class="flex items-center justify-between gap-2 p-4">
	<span class="text-sm font-medium text-gray-700 dark:text-gray-300">
		Label
	</span>
	<button class="rounded-lg bg-blue-500 px-4 py-2 text-white hover:bg-blue-600">
		Action
	</button>
</div>
```

### Responsive Classes
```svelte
<div class="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3">
	<!-- cards -->
</div>
```

## Async/Await Patterns

### Loading States
```svelte
<script>
	let isLoading = false;
	let data = null;
	let error = null;

	async function loadData() {
		isLoading = true;
		error = null;

		try {
			const token = localStorage.getItem('token');
			data = await fetchData(token);
		} catch (e) {
			error = e.message;
			toast.error('Failed to load data');
		} finally {
			isLoading = false;
		}
	}
</script>
```

### Await Blocks
```svelte
{#await promise}
	<Spinner />
{:then data}
	<DataDisplay {data} />
{:catch error}
	<ErrorMessage {error} />
{/await}
```

## Context API Usage

### Getting Context (Common Pattern)
```svelte
<script lang="ts">
	import { getContext } from 'svelte';
	import type { Writable } from 'svelte/store';
	import type { i18n as i18nType } from 'i18next';

	const i18n: Writable<i18nType> = getContext('i18n');
</script>

<h1>{$i18n.t('welcome.title')}</h1>
```

## Transitions and Animations

### Project Patterns
```svelte
<script>
	import { fade, fly, slide } from 'svelte/transition';
</script>

{#if show}
	<div transition:fade={{ duration: 200 }}>
		Content
	</div>
{/if}

{#if showModal}
	<div
		class="backdrop"
		transition:fade={{ duration: 200 }}
	>
		<div
			class="modal"
			transition:fly={{ y: 50, duration: 300 }}
		>
			Modal content
		</div>
	</div>
{/if}
```

## Error Handling

### Standard Pattern
```svelte
<script>
	import { toast } from 'svelte-sonner';

	async function handleAction() {
		try {
			await performAction();
			toast.success('Action completed');
		} catch (error) {
			console.error(error);
			toast.error(error.message || 'Action failed');
		}
	}
</script>
```

## Accessibility

### Project Conventions
```svelte
<button
	aria-label="Close modal"
	on:click={close}
>
	<CloseIcon />
</button>

<input
	type="text"
	aria-describedby="error-message"
	aria-invalid={!!error}
/>
{#if error}
	<span id="error-message" role="alert">
		{error}
	</span>
{/if}
```

## Component Slots

### Named Slots Pattern
```svelte
<!-- Modal.svelte -->
<div class="modal">
	<header>
		<slot name="header" />
	</header>
	<main>
		<slot />
	</main>
	<footer>
		<slot name="footer">
			<button on:click={close}>Close</button>
		</slot>
	</footer>
</div>
```

## Naming Conventions

- **Components**: PascalCase (e.g., `ChatMessage.svelte`)
- **Props**: camelCase (e.g., `isActive`, `onUpdate`)
- **Functions**: camelCase (e.g., `handleSubmit`, `loadData`)
- **Local variables**: camelCase
- **Constants**: SCREAMING_SNAKE_CASE (rare in components)
- **CSS classes**: kebab-case or Tailwind utilities
