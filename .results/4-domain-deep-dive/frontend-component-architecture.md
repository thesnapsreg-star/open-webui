# Frontend Component Architecture Domain

## Overview
Open WebUI organizes Svelte components in a hierarchical, domain-driven structure with clear separation of concerns.

## Location
- **Primary**: `src/lib/components/`
- **Subdomains**: `admin/`, `chat/`, `channel/`, `workspace/`, `notes/`, `playground/`, `common/`, `layout/`, `icons/`

## Directory Structure

```
src/lib/components/
├── admin/               # Admin panel components
│   ├── Settings.svelte
│   ├── Users.svelte
│   └── Functions.svelte
├── chat/                # Chat interface components
│   ├── Chat.svelte
│   ├── Messages.svelte
│   ├── MessageInput.svelte
│   └── ModelSelector.svelte
├── channel/             # Team channels components
├── workspace/           # Workspace (models, tools, prompts)
├── notes/               # Collaborative notes
├── playground/          # LLM playground
├── common/              # Reusable UI components
│   ├── Modal.svelte
│   ├── Button.svelte
│   ├── Dropdown.svelte
│   └── Spinner.svelte
├── layout/              # Layout components
│   ├── Sidebar.svelte
│   └── Navbar.svelte
└── icons/               # SVG icon components
    ├── Plus.svelte
    └── Settings.svelte
```

## Component Patterns

### 1. Component Definition

```svelte
<!-- src/lib/components/chat/Chat.svelte -->
<script lang="ts">
	// Imports
	import { onMount, onDestroy, tick } from 'svelte';
	import { goto } from '$app/navigation';
	import { page } from '$app/stores';
	import { chatId, user, models } from '$lib/stores';
	import { getChatById } from '$lib/apis/chats';

	// Props (exported variables)
	export let chatIdProp = '';
	export let showSidebar = true;

	// Local state
	let messages = [];
	let isLoading = false;

	// Reactive declarations
	$: if (chatIdProp) {
		loadChat(chatIdProp);
	}

	// Functions
	async function loadChat(id: string) {
		isLoading = true;
		messages = await getChatById($user.token, id);
		isLoading = false;
	}

	// Lifecycle
	onMount(() => {
		console.log('Component mounted');
	});

	onDestroy(() => {
		console.log('Component destroyed');
	});
</script>

<!-- Template -->
<div class="chat-container">
	{#if isLoading}
		<Spinner />
	{:else}
		<MessageList {messages} />
	{/if}
</div>

<!-- Styles (scoped by default) -->
<style>
	.chat-container {
		height: 100%;
		overflow-y: auto;
	}
</style>
```

### 2. Props and Events

```svelte
<!-- Parent.svelte -->
<script>
	import ChildComponent from './ChildComponent.svelte';

	let value = '';

	function handleChange(event) {
		value = event.detail;
	}
</script>

<ChildComponent
	initialValue={value}
	on:change={handleChange}
	on:submit={() => console.log('submitted')}
/>

<!-- ChildComponent.svelte -->
<script>
	import { createEventDispatcher } from 'svelte';

	export let initialValue = '';

	const dispatch = createEventDispatcher();

	function handleInput(e) {
		dispatch('change', e.target.value);
	}

	function handleSubmit() {
		dispatch('submit');
	}
</script>

<input
	type="text"
	value={initialValue}
	on:input={handleInput}
/>
<button on:click={handleSubmit}>Submit</button>
```

### 3. Context API for Deep Prop Passing

```svelte
<!-- From src/routes/+layout.svelte -->
<script>
	import { setContext } from 'svelte';
	import i18n from '$lib/i18n';

	// Set context at top level
	setContext('i18n', i18n);
</script>

<!-- Child component (any level deep) -->
<script>
	import { getContext } from 'svelte';
	import type { i18n as i18nType } from 'i18next';

	// Get context
	const i18n: Writable<i18nType> = getContext('i18n');
</script>

<h1>{$i18n.t('welcome.title')}</h1>
```

### 4. Slots for Composition

```svelte
<!-- Modal.svelte -->
<script>
	export let title = '';
	export let onClose = () => {};
</script>

<div class="modal">
	<header>
		<h2>{title}</h2>
		<button on:click={onClose}>×</button>
	</header>

	<div class="modal-body">
		<slot />  <!-- Default slot -->
	</div>

	<footer>
		<slot name="footer">  <!-- Named slot -->
			<button on:click={onClose}>Close</button>
		</slot>
	</footer>
</div>

<!-- Usage -->
<Modal title="Settings" onClose={closeModal}>
	<!-- Default slot content -->
	<p>Modal content here</p>

	<!-- Named slot content -->
	<div slot="footer">
		<button on:click={save}>Save</button>
		<button on:click={closeModal}>Cancel</button>
	</div>
</Modal>
```

### 5. Conditional Rendering

```svelte
<script>
	import { user, isLoading } from '$lib/stores';

	let error = null;
</script>

<!-- If/Else -->
{#if $isLoading}
	<Spinner />
{:else if error}
	<ErrorMessage {error} />
{:else if $user}
	<UserDashboard user={$user} />
{:else}
	<LoginForm />
{/if}

<!-- Each loop -->
{#each messages as message (message.id)}
	<MessageItem {message} />
{:else}
	<p>No messages</p>
{/each}

<!-- Await block -->
{#await fetchData()}
	<Spinner />
{:then data}
	<DataDisplay {data} />
{:catch error}
	<Error {error} />
{/await}
```

### 6. Component Bindings

```svelte
<script>
	let inputValue = '';
	let isChecked = false;
	let selectedOption = 'option1';
	let textareaValue = '';

	// Two-way binding with child component
	let childValue = '';
</script>

<!-- Input binding -->
<input type="text" bind:value={inputValue} />

<!-- Checkbox binding -->
<input type="checkbox" bind:checked={isChecked} />

<!-- Select binding -->
<select bind:value={selectedOption}>
	<option value="option1">Option 1</option>
	<option value="option2">Option 2</option>
</select>

<!-- Textarea binding -->
<textarea bind:value={textareaValue} />

<!-- Component binding -->
<ChildComponent bind:value={childValue} />
```

## Real-World Examples

### Example 1: Chat Message Component

```svelte
<!-- src/lib/components/chat/Messages/Message.svelte -->
<script lang="ts">
	import { marked } from 'marked';
	import { createEventDispatcher } from 'svelte';
	import { user } from '$lib/stores';
	import { copyToClipboard } from '$lib/utils';
	import type { Message } from '$lib/types';

	export let message: Message;
	export let isLast = false;

	const dispatch = createEventDispatcher();

	let isEditing = false;
	let editedContent = message.content;

	$: renderedContent = marked(message.content);
	$: isUser = message.role === 'user';
	$: canEdit = isUser && message.user_id === $user?.id;

	function handleCopy() {
		copyToClipboard(message.content);
		dispatch('copy', { id: message.id });
	}

	function handleEdit() {
		isEditing = true;
	}

	async function saveEdit() {
		dispatch('edit', {
			id: message.id,
			content: editedContent
		});
		isEditing = false;
	}

	function handleRegenerate() {
		dispatch('regenerate', { id: message.id });
	}
</script>

<div class="message" class:user={isUser} class:assistant={!isUser}>
	<div class="message-header">
		<span class="role">{message.role}</span>
		{#if canEdit}
			<button on:click={handleEdit}>Edit</button>
		{/if}
	</div>

	<div class="message-content">
		{#if isEditing}
			<textarea bind:value={editedContent} />
			<button on:click={saveEdit}>Save</button>
		{:else}
			{@html renderedContent}
		{/if}
	</div>

	<div class="message-actions">
		<button on:click={handleCopy}>Copy</button>
		{#if !isUser && isLast}
			<button on:click={handleRegenerate}>Regenerate</button>
		{/if}
	</div>
</div>

<style>
	.message {
		padding: 1rem;
		margin-bottom: 1rem;
		border-radius: 0.5rem;
	}

	.message.user {
		background-color: var(--color-user-message);
	}

	.message.assistant {
		background-color: var(--color-assistant-message);
	}
</style>
```

### Example 2: Reusable Modal Component

```svelte
<!-- src/lib/components/common/Modal.svelte -->
<script lang="ts">
	import { createEventDispatcher, onMount } from 'svelte';
	import { fade, fly } from 'svelte/transition';

	export let show = false;
	export let title = '';
	export let size: 'sm' | 'md' | 'lg' | 'xl' = 'md';

	const dispatch = createEventDispatcher();

	function close() {
		show = false;
		dispatch('close');
	}

	function handleKeydown(e: KeyboardEvent) {
		if (e.key === 'Escape') {
			close();
		}
	}

	function handleBackdropClick(e: MouseEvent) {
		if (e.target === e.currentTarget) {
			close();
		}
	}

	onMount(() => {
		document.addEventListener('keydown', handleKeydown);
		return () => {
			document.removeEventListener('keydown', handleKeydown);
		};
	});
</script>

{#if show}
	<div
		class="modal-backdrop"
		on:click={handleBackdropClick}
		transition:fade={{ duration: 200 }}
	>
		<div
			class="modal-content {size}"
			transition:fly={{ y: 50, duration: 300 }}
		>
			<header class="modal-header">
				<h2>{title}</h2>
				<button class="close-btn" on:click={close}>×</button>
			</header>

			<div class="modal-body">
				<slot />
			</div>

			{#if $$slots.footer}
				<footer class="modal-footer">
					<slot name="footer" />
				</footer>
			{/if}
		</div>
	</div>
{/if}

<style>
	.modal-backdrop {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.5);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 1000;
	}

	.modal-content {
		background: white;
		border-radius: 0.5rem;
		max-height: 90vh;
		overflow-y: auto;
	}

	.modal-content.sm { width: 400px; }
	.modal-content.md { width: 600px; }
	.modal-content.lg { width: 800px; }
	.modal-content.xl { width: 1000px; }
</style>
```

## Best Practices

1. **Single Responsibility**: Each component should have one clear purpose
2. **Prop Validation**: Use TypeScript types for props
3. **Event Naming**: Use consistent event names (submit, change, close)
4. **Composition over Inheritance**: Use slots and props for reusability
5. **Store Usage**: Access stores, don't pass as props
6. **Local State**: Keep UI-only state local to component
7. **Accessibility**: Include ARIA labels and keyboard navigation
8. **Error Boundaries**: Handle errors within components

## Common Patterns

### Pattern 1: Loading States
```svelte
<script>
	let isLoading = false;
	let data = null;

	async function loadData() {
		isLoading = true;
		try {
			data = await fetchData();
		} finally {
			isLoading = false;
		}
	}
</script>

{#if isLoading}
	<Spinner />
{:else if data}
	<DataDisplay {data} />
{/if}
```

### Pattern 2: Form Handling
```svelte
<script>
	let formData = {
		name: '',
		email: ''
	};
	let errors = {};

	function validate() {
		errors = {};
		if (!formData.name) errors.name = 'Required';
		if (!formData.email) errors.email = 'Required';
		return Object.keys(errors).length === 0;
	}

	async function handleSubmit() {
		if (!validate()) return;
		await submitForm(formData);
	}
</script>

<form on:submit|preventDefault={handleSubmit}>
	<input bind:value={formData.name} />
	{#if errors.name}<span class="error">{errors.name}</span>{/if}

	<button type="submit">Submit</button>
</form>
```

### Pattern 3: Debounced Input
```svelte
<script>
	import { onMount } from 'svelte';

	let searchTerm = '';
	let debounceTimer;

	$: debouncedSearch(searchTerm);

	function debouncedSearch(term: string) {
		clearTimeout(debounceTimer);
		debounceTimer = setTimeout(() => {
			performSearch(term);
		}, 300);
	}

	async function performSearch(term: string) {
		const results = await search(term);
		// Handle results
	}
</script>

<input bind:value={searchTerm} placeholder="Search..." />
```
