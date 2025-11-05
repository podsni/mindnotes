<script lang="ts">
  import { onDestroy } from 'svelte'
  import { notesStore, uiStore } from './store.svelte'
  import { router } from './router'
  import VirtualList from 'svelte-virtual-list'
  import Settings from './Settings.svelte'

  let searchInput = $state('')
  let touchStartX = $state(0)
  let touchCurrentX = $state(0)
  let isDragging = $state(false)
  let listContainer: HTMLDivElement | undefined = $state()
  let scrollFrame = 0

  const VIRTUAL_ITEM_HEIGHT = 96

  const handleSearch = (e: Event) => {
    const target = e.target as HTMLInputElement
    searchInput = target.value
    notesStore.search(searchInput)
  }

  const handleNewNote = async () => {
    const id = await notesStore.createNote('New Note', '')
    router.navigate(`/note/${id}`)
    // Close sidebar on mobile after creating note
    if (uiStore.isMobile) {
      uiStore.closeSidebar()
    }
  }

  const handleNoteClick = () => {
    // Close sidebar on mobile when clicking a note
    if (uiStore.isMobile) {
      uiStore.closeSidebar()
    }
  }

  const handleDeleteNote = async (e: Event, noteId: number) => {
    e.preventDefault() // Prevent navigation
    e.stopPropagation() // Prevent click bubbling
    
    if (confirm('Are you sure you want to delete this note?')) {
      await notesStore.deleteNote(noteId)
    }
  }

  const handleTogglePin = async (e: Event, noteId: number) => {
    e.preventDefault()
    e.stopPropagation()
    await notesStore.togglePin(noteId)
  }

  const handleExport = async () => {
    await notesStore.exportNotes()
  }

  const handleImport = async (e: Event) => {
    const input = e.target as HTMLInputElement
    const file = input.files?.[0]
    if (file) {
      try {
        const count = await notesStore.importNotesFromFile(file)
        alert(`Successfully imported ${count} notes!`)
      } catch (error) {
        alert('Failed to import notes. Please check the file format.')
      }
      // Reset input
      input.value = ''
    }
  }

  const formatDate = (timestamp: number) => {
    const date = new Date(timestamp)
    const now = new Date()
    const diff = now.getTime() - date.getTime()
    const days = Math.floor(diff / (1000 * 60 * 60 * 24))

    if (days === 0) return 'Today'
    if (days === 1) return 'Yesterday'
    if (days < 7) return `${days} days ago`
    return date.toLocaleDateString()
  }

  // Infinite scroll handler
  const handleScroll = (e: Event) => {
    const target = e.target as HTMLElement

    if (scrollFrame) {
      cancelAnimationFrame(scrollFrame)
    }

    scrollFrame = requestAnimationFrame(() => {
      const { scrollTop, scrollHeight, clientHeight } = target
      if (scrollTop + clientHeight >= scrollHeight * 0.8) {
        void notesStore.loadMoreNotes()
      }
      scrollFrame = 0
    })
  }

  onDestroy(() => {
    if (scrollFrame) {
      cancelAnimationFrame(scrollFrame)
      scrollFrame = 0
    }
  })

  // Swipe gesture handlers - only for safe areas
  const handleTouchStart = (e: TouchEvent) => {
    const target = e.target as HTMLElement
    
    // Ignore touch on interactive elements
    if (
      target.tagName === 'INPUT' ||
      target.tagName === 'BUTTON' ||
      target.tagName === 'A' ||
      target.tagName === 'SELECT' ||
      target.closest('input') ||
      target.closest('button') ||
      target.closest('a') ||
      target.closest('.settings-container') ||
      target.closest('.toolbar') ||
      target.closest('.search-box')
    ) {
      isDragging = false
      return
    }
    
    touchStartX = e.touches[0].clientX
    touchCurrentX = e.touches[0].clientX
    isDragging = true
  }

  const handleTouchMove = (e: TouchEvent) => {
    if (!isDragging) return
    touchCurrentX = e.touches[0].clientX
  }

  const handleTouchEnd = () => {
    if (!isDragging) return
    
    const diff = touchCurrentX - touchStartX
    
    // Swipe left to close (threshold: 80px for better control)
    if (diff < -80 && uiStore.isMobile) {
      uiStore.closeSidebar()
    }
    
    isDragging = false
    touchStartX = 0
    touchCurrentX = 0
  }
</script>

<aside 
  class="sidebar" 
  class:open={uiStore.sidebarOpen}
  class:dragging={isDragging}
  ontouchstart={handleTouchStart}
  ontouchmove={handleTouchMove}
  ontouchend={handleTouchEnd}
>
  <div class="sidebar-header">
    <h1>📝 MindNote</h1>
    <div class="header-actions">
      <button onclick={handleNewNote} class="btn-new">
        + New
      </button>
    </div>
  </div>

  <div class="toolbar">
    <button onclick={handleExport} class="btn-tool" title="Export notes">
      📤 Export
    </button>
    <label class="btn-tool" title="Import notes">
      📥 Import
      <input 
        type="file" 
        accept="application/json"
        onchange={handleImport}
        style="display: none;"
      />
    </label>
  </div>

  <!-- Settings (Theme, Font, Export/Import) -->
  <Settings />

  <div class="search-box">
    <input
      type="text"
      placeholder="Search notes..."
      value={searchInput}
      oninput={handleSearch}
    />
  </div>

  <div class="notes-list" bind:this={listContainer} onscroll={handleScroll}>
    {#if notesStore.isLoading && notesStore.notes.length === 0}
      <div class="loading">
        <div class="spinner"></div>
        <p>Loading notes...</p>
      </div>
    {:else if notesStore.notes.length === 0}
      <div class="empty">
        <p>No notes yet</p>
        <p class="hint">Create your first note!</p>
      </div>
    {:else if notesStore.notes.length > 50}
      <!-- Use virtual list for large datasets (>50 notes) - OPTIMIZED -->
      <VirtualList items={notesStore.notes} let:item height="calc(100vh - 250px)" itemHeight={VIRTUAL_ITEM_HEIGHT}>
        {#if item.id}
          <a href="#/note/{item.id}" class="note-item" class:pinned={item.pinned} onclick={handleNoteClick}>
            <div class="note-content">
              <div class="note-header">
                <div class="note-title">
                  {#if item.pinned}
                    <span class="pin-icon">📌</span>
                  {/if}
                  {item.title || 'Untitled'}
                </div>
                <span class="word-count" title="{item.wordCount} words, {item.charCount} characters">
                  {item.wordCount}w · {item.charCount}c
                </span>
              </div>
              <div class="note-preview">{item.preview}</div>
              <div class="note-date">{formatDate(item.updatedAt)}</div>
            </div>
            <div class="note-actions">
              <button 
                class="btn-pin-note" 
                onclick={(e) => handleTogglePin(e, item.id!)}
                title={item.pinned ? 'Unpin note' : 'Pin note'}
                aria-label={item.pinned ? 'Unpin note' : 'Pin note'}
              >
                {item.pinned ? '📍' : '📌'}
              </button>
              <button 
                class="btn-delete-note" 
                onclick={(e) => handleDeleteNote(e, item.id!)}
                title="Delete note"
                aria-label="Delete note"
              >
                🗑️
              </button>
            </div>
          </a>
        {/if}
      </VirtualList>
    {:else}
      <!-- Regular list for small datasets (≤50 notes) - OPTIMIZED -->
      {#each notesStore.notes as note (note.id)}
        {#if note.id}
          <a href="#/note/{note.id}" class="note-item" class:pinned={note.pinned} onclick={handleNoteClick}>
            <div class="note-content">
              <div class="note-header">
                <div class="note-title">
                  {#if note.pinned}
                    <span class="pin-icon">📌</span>
                  {/if}
                  {note.title || 'Untitled'}
                </div>
                <span class="word-count" title="{note.wordCount} words, {note.charCount} characters">
                  {note.wordCount}w · {note.charCount}c
                </span>
              </div>
              <div class="note-preview">{note.preview}</div>
              <div class="note-date">{formatDate(note.updatedAt)}</div>
            </div>
            <div class="note-actions">
              <button 
                class="btn-pin-note" 
                onclick={(e) => handleTogglePin(e, note.id!)}
                title={note.pinned ? 'Unpin note' : 'Pin note'}
                aria-label={note.pinned ? 'Unpin note' : 'Pin note'}
              >
                {note.pinned ? '📍' : '📌'}
              </button>
              <button 
                class="btn-delete-note" 
                onclick={(e) => handleDeleteNote(e, note.id!)}
                title="Delete note"
                aria-label="Delete note"
              >
                🗑️
              </button>
            </div>
          </a>
        {/if}
      {/each}
    {/if}
  </div>
</aside>

<style>
  .sidebar {
    width: 280px;
    height: 100vh;
    background: var(--bg-color);
    border-right: 1px solid var(--border-color);
    display: flex;
    flex-direction: column;
    overflow: hidden;
    transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1), width 0.3s ease, background-color 0.3s;
    position: relative;
    touch-action: pan-y; /* Allow vertical scrolling */
    box-shadow: 2px 0 8px rgba(0, 0, 0, 0.1);
  }

  .sidebar.dragging {
    transition: none; /* Disable transition during drag */
    user-select: none;
  }

  /* Desktop: Collapsible sidebar */
  @media (min-width: 1025px) {
    .sidebar {
      width: 280px;
      position: fixed;
      left: 0;
      top: 0;
      z-index: 1000;
      transform: translateX(0);
    }

    .sidebar:not(.open) {
      transform: translateX(-100%);
    }

    .sidebar.open {
      transform: translateX(0);
    }
  }

  /* Tablet: Sidebar can collapse */
  @media (max-width: 1024px) {
    .sidebar {
      position: fixed;
      left: 0;
      top: 0;
      z-index: 1000;
      transform: translateX(-100%);
      box-shadow: 2px 0 10px rgba(0, 0, 0, 0.3);
    }

    .sidebar.open {
      transform: translateX(0);
    }
  }

  /* Mobile: Full overlay drawer */
  @media (max-width: 600px) {
    .sidebar {
      width: 85%;
      max-width: 320px;
    }
  }

  .sidebar-header {
    padding: 1.25rem 1rem;
    border-bottom: 1px solid var(--border-color);
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: linear-gradient(to bottom, var(--bg-color), var(--card-bg));
  }

  .sidebar-header h1 {
    font-size: 1.3rem;
    margin: 0;
    font-weight: 700;
    background: linear-gradient(135deg, var(--text-color), var(--primary-color));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .header-actions {
    display: flex;
    gap: 0.5rem;
    align-items: center;
  }



  .btn-new {
    background: linear-gradient(135deg, var(--primary-color), var(--primary-hover));
    color: white;
    border: none;
    padding: 0.6rem 1.2rem;
    border-radius: 8px;
    cursor: pointer;
    font-size: 0.9rem;
    font-weight: 600;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: 0 2px 8px rgba(0, 122, 204, 0.3);
  }

  .btn-new:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 122, 204, 0.4);
  }

  .btn-new:active {
    transform: translateY(0);
  }

  .toolbar {
    padding: 0.75rem 1rem;
    border-bottom: 1px solid var(--border-color);
    display: flex;
    gap: 0.5rem;
  }

  .btn-tool {
    flex: 1;
    background: var(--card-bg);
    border: 1px solid var(--border-color);
    color: var(--text-color);
    padding: 0.5rem 0.85rem;
    border-radius: 6px;
    cursor: pointer;
    font-size: 0.85rem;
    font-weight: 500;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    white-space: nowrap;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  }

  .btn-tool:hover {
    background: var(--hover-bg);
    border-color: var(--primary-color);
    transform: translateY(-1px);
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.15);
  }

  .btn-tool:active {
    transform: translateY(0);
  }

  .search-box {
    padding: 1rem;
    border-bottom: 1px solid var(--border-color);
  }

  .search-box input {
    width: 100%;
    padding: 0.65rem 0.85rem;
    background: var(--card-bg);
    border: 1.5px solid var(--border-color);
    border-radius: 8px;
    color: var(--text-color);
    font-size: 0.9rem;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  }

  .search-box input:focus {
    outline: none;
    border-color: var(--primary-color);
    box-shadow: 0 0 0 3px rgba(0, 122, 204, 0.1);
    transform: translateY(-1px);
  }

  .search-box input::placeholder {
    color: var(--text-secondary);
    opacity: 0.7;
  }

  .notes-list {
    flex: 1;
    overflow-y: auto;
    padding: 0.5rem;
  }

  .loading, .empty {
    text-align: center;
    padding: 2rem 1rem;
    color: var(--text-secondary);
  }

  .loading {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
  }

  .spinner {
    width: 32px;
    height: 32px;
    border: 3px solid var(--border-color);
    border-top-color: var(--accent);
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  .empty .hint {
    font-size: 0.85rem;
    margin-top: 0.5rem;
  }

  :global(.note-item) {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 0.5rem;
    padding: 0.85rem;
    margin-bottom: 0.5rem;
    background: var(--card-bg);
    border-radius: 8px;
    border: 1.5px solid transparent;
    cursor: pointer;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    text-decoration: none;
    color: inherit;
    position: relative;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  }

  :global(.note-item:hover) {
    background: var(--hover-bg);
    border-color: var(--primary-color);
    transform: translateX(4px);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.12);
  }

  :global(.note-item.active) {
    background: var(--hover-bg);
    border-color: var(--primary-color);
  }

  :global(.note-item.pinned) {
    background: var(--pinned-bg);
    border-color: var(--primary-color);
    box-shadow: 0 2px 6px rgba(0, 122, 204, 0.15);
  }

  .note-content {
    flex: 1;
    min-width: 0; /* Allow text truncation */
  }

  .note-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;
    margin-bottom: 0.25rem;
  }

  .note-title {
    font-weight: 600;
    font-size: 0.95rem;
    color: var(--text-color);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    display: flex;
    align-items: center;
    gap: 0.25rem;
    flex: 1;
    min-width: 0;
  }

  .pin-icon {
    font-size: 0.85rem;
    flex-shrink: 0;
  }

  .word-count {
    font-size: 0.7rem;
    color: var(--text-secondary);
    opacity: 0.7;
    white-space: nowrap;
    flex-shrink: 0;
  }

  .note-preview {
    font-size: 0.85rem;
    color: var(--text-secondary);
    line-height: 1.4;
    margin-bottom: 0.25rem;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .note-date {
    font-size: 0.75rem;
    color: var(--text-secondary);
  }

  .note-actions {
    display: flex;
    gap: 0.25rem;
    opacity: 0;
    transition: opacity 0.2s;
  }

  :global(.note-item:hover) .note-actions {
    opacity: 1;
  }

  .btn-pin-note,
  .btn-delete-note {
    background: transparent;
    border: none;
    color: var(--text-secondary);
    cursor: pointer;
    padding: 0.35rem 0.6rem;
    border-radius: 6px;
    font-size: 1rem;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    flex-shrink: 0;
  }

  .btn-pin-note:hover {
    background: var(--primary-color);
    color: white;
    transform: scale(1.15) rotate(-12deg);
    box-shadow: 0 2px 8px rgba(0, 122, 204, 0.3);
  }

  .btn-delete-note:hover {
    background: #ff4444;
    color: white;
    transform: scale(1.15);
    box-shadow: 0 2px 8px rgba(255, 68, 68, 0.3);
  }

  .btn-pin-note:active,
  .btn-delete-note:active {
    transform: scale(1.05);
  }

  /* Always show action buttons on mobile */
  @media (max-width: 768px) {
    .note-actions {
      opacity: 1;
    }
  }

  /* Scrollbar styling */
  .notes-list::-webkit-scrollbar {
    width: 6px;
  }

  .notes-list::-webkit-scrollbar-track {
    background: var(--bg-color);
  }

  .notes-list::-webkit-scrollbar-thumb {
    background: var(--border-color);
    border-radius: 3px;
  }

  .notes-list::-webkit-scrollbar-thumb:hover {
    background: var(--text-secondary);
  }
</style>
