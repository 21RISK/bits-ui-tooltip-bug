<div class="space-y-6">
  <div>
    <h1 class="text-4xl font-bold text-gray-900">About Page</h1>
    <p class="mt-2 text-gray-600">
      This page demonstrates that navigation works properly.
    </p>
  </div>

  <div class="rounded-lg border bg-white p-6 shadow-sm">
    <h2 class="text-xl font-semibold mb-4">About This Demo</h2>
    <div class="space-y-4 text-gray-700">
      <p>
        This is a minimal reproduction of a bug in <strong>bits-ui</strong> where
        clicking a Popover.Trigger that's wrapped inside a Tooltip.Trigger causes
        the application to freeze.
      </p>

      <div class="rounded-md bg-blue-50 p-4 border border-blue-200">
        <h3 class="font-semibold text-blue-900 mb-2">Technical Details:</h3>
        <ul class="list-disc list-inside space-y-1 text-sm text-blue-800">
          <li>Svelte 5 (latest)</li>
          <li>SvelteKit (latest)</li>
          <li>bits-ui: ^2.14.4</li>
          <li>TypeScript</li>
          <li>Tailwind CSS</li>
        </ul>
      </div>

      <p>The freeze occurs specifically when:</p>
      <ul class="list-disc list-inside space-y-1 ml-4">
        <li>A Popover.Trigger is wrapped in a Tooltip.Trigger</li>
        <li>The tooltip has a delay (delayDuration={150})</li>
        <li>
          The button is clicked <strong>during</strong> the tooltip's delay period
        </li>
        <li>Before the tooltip actually appears on screen</li>
        <li>Both Tooltip and Popover compete for focus/portal management</li>
      </ul>
    </div>
  </div>

  <div class="rounded-lg border bg-white p-6 shadow-sm">
    <h2 class="text-xl font-semibold mb-4">Component Structure</h2>
    <p class="text-gray-600 mb-4">
      The bug occurs when a Popover.Trigger passes props to a button that's
      wrapped in a Tooltip.Trigger using the child snippet pattern:
    </p>
    <pre class="bg-gray-50 p-4 rounded text-sm overflow-x-auto"><code
        >{`<Popover.Root bind:open>
  <Popover.Trigger>
    {#snippet child({ props: popoverProps })}
      <SidebarMenuButton {...popoverProps} tooltipContent="...">
        <!-- Inside SidebarMenuButton: -->
        <Tooltip.Root delayDuration={150}>
          <Tooltip.Trigger>
            {#snippet child({ props: tooltipProps })}
              <button {...tooltipProps} {...popoverProps}>
                [Content]
              </button>
            {/snippet}
          </Tooltip.Trigger>
        </Tooltip.Root>
      </SidebarMenuButton>
    {/snippet}
  </Popover.Trigger>
  <Popover.Content>...</Popover.Content>
</Popover.Root>`}</code
      ></pre>
  </div>
</div>
