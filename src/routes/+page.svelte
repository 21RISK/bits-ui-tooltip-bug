<script lang="ts">
  let count = $state(0);
</script>

<div class="space-y-6">
  <div>
    <h1 class="text-4xl font-bold text-gray-900">Home Page</h1>
    <p class="mt-2 text-gray-600">
      Welcome to the bits-ui bug reproduction demo.
    </p>
  </div>

  <div class="rounded-lg border bg-white p-6 shadow-sm">
    <h2 class="text-xl font-semibold mb-4">Bug Reproduction Steps:</h2>
    <ol class="list-decimal list-inside space-y-2 text-gray-700">
      <li>Look at the sidebar on the left</li>
      <li>Find the "User Menu" button at the bottom of the sidebar</li>
      <li>
        <strong>Hover</strong> over the user menu button to start the tooltip delay
        (150ms)
      </li>
      <li>
        <strong>Before</strong> the tooltip appears, <strong>click</strong> the button
        to open the dropdown
      </li>
      <li>Observe: The app should freeze for 5-10 seconds</li>
    </ol>

    <div class="mt-6 rounded-md bg-yellow-50 p-4 border border-yellow-200">
      <p class="text-sm text-yellow-800">
        <strong>Expected:</strong> Popover opens immediately<br />
        <strong>Actual:</strong> App freezes for 5-10 seconds
      </p>
    </div>
  </div>

  <div class="rounded-lg border bg-white p-6 shadow-sm">
    <h2 class="text-xl font-semibold mb-4">Interactive Counter</h2>
    <p class="text-gray-600 mb-4">
      Use this to verify the app is responsive (or frozen):
    </p>
    <div class="flex items-center gap-4">
      <button
        onclick={() => count++}
        class="rounded-md bg-blue-500 px-4 py-2 text-white hover:bg-blue-600"
      >
        Increment
      </button>
      <span class="text-2xl font-bold">{count}</span>
    </div>
  </div>
</div>
