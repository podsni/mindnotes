<script lang="ts">
  import ThemeSelector from './ThemeSelector.svelte'
  import FontSelector from './FontSelector.svelte'
  import GoogleDriveSync from './GoogleDriveSync.svelte'
  import DropboxSync from './DropboxSync.svelte'
  import { uiStore } from './store.svelte'

  let isOpen = $state(false)

  const toggleSidebar = () => {
    isOpen = !isOpen
  }

  // Close sidebar when clicking outside on mobile
  const handleClickOutside = (e: MouseEvent) => {
    if (!isOpen) return

    const target = e.target as HTMLElement
    if (!target.closest('.right-sidebar') && !target.closest('.right-sidebar-toggle')) {
      isOpen = false
    }
  }

  $effect(() => {
    if (isOpen && uiStore.isMobile) {
      document.addEventListener('click', handleClickOutside)
      return () => document.removeEventListener('click', handleClickOutside)
    }
  })
</script>

<!-- Floating Toggle Button (3 dots) -->
<button
  type="button"
  class="right-sidebar-toggle"
  class:open={isOpen}
  onclick={toggleSidebar}
  aria-label={isOpen ? 'Close settings panel' : 'Open settings panel'}
  title={isOpen ? 'Close settings' : 'Open settings & sync'}
>
  <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <circle cx="12" cy="5" r="1.5" />
    <circle cx="12" cy="12" r="1.5" />
    <circle cx="12" cy="19" r="1.5" />
  </svg>
</button>

<!-- Right Sidebar -->
<div class="right-sidebar" class:open={isOpen}>
  <div class="right-sidebar-header">
    <h2>Settings & Sync</h2>
    <button
      type="button"
      class="close-button"
      onclick={toggleSidebar}
      aria-label="Close"
    >
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <line x1="18" y1="6" x2="6" y2="18" />
        <line x1="6" y1="6" x2="18" y2="18" />
      </svg>
    </button>
  </div>

  <div class="right-sidebar-content">
    <!-- Theme Settings -->
    <div class="settings-section">
      <div class="section-title">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <circle cx="12" cy="12" r="5" />
          <line x1="12" y1="1" x2="12" y2="3" />
          <line x1="12" y1="21" x2="12" y2="23" />
          <line x1="4.22" y1="4.22" x2="5.64" y2="5.64" />
          <line x1="18.36" y1="18.36" x2="19.78" y2="19.78" />
          <line x1="1" y1="12" x2="3" y2="12" />
          <line x1="21" y1="12" x2="23" y2="12" />
          <line x1="4.22" y1="19.78" x2="5.64" y2="18.36" />
          <line x1="18.36" y1="5.64" x2="19.78" y2="4.22" />
        </svg>
        <h3>Theme</h3>
      </div>
      <ThemeSelector />
    </div>

    <!-- Font Settings -->
    <div class="settings-section">
      <div class="section-title">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M4 7V4h16v3M9 20h6M12 4v16" />
        </svg>
        <h3>Font</h3>
      </div>
      <FontSelector />
    </div>

    <!-- Sync Settings -->
    <div class="settings-section">
      <div class="section-title">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M21.5 2v6h-6M21.34 15.57a10 10 0 1 1-.57-8.38" />
        </svg>
        <h3>Cloud Sync</h3>
      </div>

      <!-- Google Drive Sync -->
      <div class="sync-item">
        <GoogleDriveSync />
      </div>

      <!-- Dropbox Sync -->
      <div class="sync-item">
        <DropboxSync />
      </div>
    </div>
  </div>
</div>

<!-- Backdrop for mobile -->
{#if isOpen && uiStore.isMobile}
  <div
    class="right-sidebar-backdrop"
    onclick={toggleSidebar}
    onkeydown={(e) => e.key === 'Escape' && toggleSidebar()}
    role="button"
    tabindex="-1"
    aria-label="Close settings panel"
  ></div>
{/if}

<style>
  /* Floating Toggle Button */
  .right-sidebar-toggle {
    position: fixed;
    top: 1rem;
    right: 1rem;
    z-index: 1002;
    width: 48px;
    height: 48px;
    background: var(--bg-secondary);
    border: 2px solid var(--border-color);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }

  .right-sidebar-toggle:hover {
    background: var(--hover-bg);
    border-color: var(--primary-color);
    transform: scale(1.1);
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.2);
  }

  .right-sidebar-toggle:active {
    transform: scale(0.95);
  }

  .right-sidebar-toggle.open {
    background: var(--primary-color);
    border-color: var(--primary-color);
  }

  .right-sidebar-toggle.open svg {
    color: white;
  }

  .right-sidebar-toggle svg {
    color: var(--text-primary);
    transition: color 0.3s;
  }

  /* Right Sidebar */
  .right-sidebar {
    position: fixed;
    top: 0;
    right: 0;
    width: 360px;
    height: 100vh;
    background: var(--bg-color);
    border-left: 1px solid var(--border-color);
    box-shadow: -4px 0 24px rgba(0, 0, 0, 0.1);
    z-index: 1001;
    transform: translateX(100%);
    transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    overflow-y: auto;
    overflow-x: hidden;
  }

  .right-sidebar.open {
    transform: translateX(0);
  }

  /* Scrollbar styling */
  .right-sidebar::-webkit-scrollbar {
    width: 8px;
  }

  .right-sidebar::-webkit-scrollbar-track {
    background: var(--bg-secondary);
  }

  .right-sidebar::-webkit-scrollbar-thumb {
    background: var(--border-color);
    border-radius: 4px;
  }

  .right-sidebar::-webkit-scrollbar-thumb:hover {
    background: var(--primary-color);
  }

  /* Header */
  .right-sidebar-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1.5rem 1.25rem;
    border-bottom: 2px solid var(--border-color);
    background: var(--bg-secondary);
    sticky: top 0;
    z-index: 10;
  }

  .right-sidebar-header h2 {
    margin: 0;
    font-size: 1.25rem;
    font-weight: 700;
    color: var(--text-primary);
  }

  .close-button {
    width: 32px;
    height: 32px;
    background: transparent;
    border: 1px solid var(--border-color);
    border-radius: 6px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.2s;
  }

  .close-button:hover {
    background: var(--error-bg);
    border-color: var(--error-color);
  }

  .close-button svg {
    color: var(--text-primary);
  }

  .close-button:hover svg {
    color: var(--error-color);
  }

  /* Content */
  .right-sidebar-content {
    padding: 1.5rem 1.25rem;
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }

  /* Settings Section */
  .settings-section {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .section-title {
    display: flex;
    align-items: center;
    gap: 0.625rem;
    padding-bottom: 0.75rem;
    border-bottom: 1px solid var(--border-color);
  }

  .section-title h3 {
    margin: 0;
    font-size: 1rem;
    font-weight: 600;
    color: var(--text-primary);
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .section-title svg {
    color: var(--primary-color);
    flex-shrink: 0;
  }

  .sync-item {
    margin-top: 0.5rem;
  }

  /* Backdrop for mobile */
  .right-sidebar-backdrop {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    z-index: 1000;
    animation: fadeIn 0.3s ease;
  }

  @keyframes fadeIn {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }

  /* Mobile Responsive */
  @media (max-width: 768px) {
    .right-sidebar {
      width: 90%;
      max-width: 400px;
    }

    .right-sidebar-toggle {
      width: 44px;
      height: 44px;
    }

    .right-sidebar-header {
      padding: 1.25rem 1rem;
    }

    .right-sidebar-header h2 {
      font-size: 1.125rem;
    }

    .right-sidebar-content {
      padding: 1.25rem 1rem;
    }
  }

  @media (max-width: 480px) {
    .right-sidebar {
      width: 100%;
      max-width: none;
    }

    .right-sidebar-toggle {
      top: 0.75rem;
      right: 0.75rem;
    }
  }

  /* Tablet */
  @media (min-width: 769px) and (max-width: 1024px) {
    .right-sidebar {
      width: 340px;
    }
  }

  /* Desktop Large */
  @media (min-width: 1440px) {
    .right-sidebar {
      width: 400px;
    }
  }
</style>
