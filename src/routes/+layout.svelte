<script lang="ts">
  import "../app.css";
  import { Popover, Tooltip } from "bits-ui";
  import SidebarMenuButton from "$lib/components/sidebar-menu-button.svelte";

  let { children } = $props();

  let sidebarOpen = $state(true);
  let popoverOpen = $state(false);
</script>

<Tooltip.Provider>
  <div class="flex h-screen">
    <!-- Sidebar -->
    {#if sidebarOpen}
      <div class="flex h-full w-64 flex-col border-r bg-white transition-all">
        <!-- Sidebar Header -->
        <div class="flex items-center justify-between border-b px-4 py-4">
          <h2 class="text-lg font-semibold">Navigation</h2>
          <button
            onclick={() => (sidebarOpen = false)}
            class="rounded-md p-2 hover:bg-gray-100"
            aria-label="Close sidebar"
          >
            <svg
              class="h-5 w-5"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>
          </button>
        </div>

        <!-- Navigation Links -->
        <nav class="flex-1 space-y-1 px-3 py-4">
          <a
            href="/"
            class="flex items-center gap-3 rounded-md px-3 py-2 text-sm font-medium text-gray-700 hover:bg-gray-100"
          >
            <svg
              class="h-5 w-5"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"
              />
            </svg>
            Home
          </a>

          <a
            href="/about"
            class="flex items-center gap-3 rounded-md px-3 py-2 text-sm font-medium text-gray-700 hover:bg-gray-100"
          >
            <svg
              class="h-5 w-5"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
              />
            </svg>
            About
          </a>
        </nav>

        <!-- User Popover Menu (The Problematic Component) -->
        <div class="border-t px-3 py-4">
          <Popover.Root bind:open={popoverOpen}>
            <Popover.Trigger>
              {#snippet child({ props })}
                <SidebarMenuButton
                  {...props}
                  size="lg"
                  tooltipContent="User Menu"
                >
                  <div class="flex flex-1 items-center gap-3">
                    <div
                      class="flex h-10 w-10 items-center justify-center rounded-full bg-blue-500 text-white font-semibold"
                    >
                      UN
                    </div>
                    <div class="flex-1 text-sm">
                      <div class="font-medium text-gray-900">User Name</div>
                      <div class="text-xs text-gray-500">user@email.com</div>
                    </div>
                    <svg
                      class="h-4 w-4 text-gray-500"
                      fill="none"
                      stroke="currentColor"
                      viewBox="0 0 24 24"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        d="M19 9l-7 7-7-7"
                      />
                    </svg>
                  </div>
                </SidebarMenuButton>
              {/snippet}
            </Popover.Trigger>
            <Popover.Content
              class="z-50 min-w-[200px] overflow-hidden rounded-md border bg-white p-2 shadow-md"
              side="right"
              sideOffset={5}
            >
              <div class="space-y-1">
                <button
                  class="w-full flex cursor-pointer select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-gray-100 focus:bg-gray-100"
                >
                  Profile
                </button>
                <button
                  class="w-full flex cursor-pointer select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none transition-colors hover:bg-gray-100 focus:bg-gray-100"
                >
                  Settings
                </button>
                <div class="my-1 h-px bg-gray-200"></div>
                <button
                  class="w-full flex cursor-pointer select-none items-center rounded-sm px-2 py-1.5 text-sm text-red-600 outline-none transition-colors hover:bg-gray-100 focus:bg-gray-100"
                >
                  Sign out
                </button>
              </div>
            </Popover.Content>
          </Popover.Root>
        </div>
      </div>
    {/if}

    <!-- Main Content Area -->
    <main class="flex-1 overflow-auto bg-gray-50">
      <div class="p-4">
        {#if !sidebarOpen}
          <button
            onclick={() => (sidebarOpen = true)}
            class="mb-4 rounded-md bg-blue-500 px-4 py-2 text-white hover:bg-blue-600"
          >
            Open Sidebar
          </button>
        {/if}
      </div>
      <div class="mx-auto max-w-7xl p-8">
        {@render children()}
      </div>
    </main>
  </div>
</Tooltip.Provider>
