<script lang="ts">
  import { Tooltip } from "bits-ui";
  import type { Snippet } from "svelte";

  interface Props {
    tooltipContent?: string;
    size?: "default" | "lg";
    children?: Snippet;
    [key: string]: any;
  }

  let {
    tooltipContent,
    size = "default",
    children,
    ...restProps
  }: Props = $props();

  const sizeClasses = {
    default: "px-3 py-2",
    lg: "px-4 py-3",
  };
</script>

{#if !tooltipContent}
  <button
    {...restProps}
    class="flex w-full items-center gap-3 rounded-md text-left transition-colors hover:bg-gray-100 {sizeClasses[
      size
    ]}"
  >
    {@render children?.()}
  </button>
{:else}
  <Tooltip.Root disableHoverableContent delayDuration={150}>
    <Tooltip.Trigger>
      {#snippet child({ props: tooltipTriggerProps })}
        <button
          {...tooltipTriggerProps}
          {...restProps}
          class="flex w-full items-center gap-3 rounded-md text-left transition-colors hover:bg-gray-100 {sizeClasses[
            size
          ]}"
        >
          {@render children?.()}
        </button>
      {/snippet}
    </Tooltip.Trigger>
    <Tooltip.Content
      side="right"
      class="z-50 overflow-hidden rounded-md bg-gray-900 px-3 py-1.5 text-sm text-white shadow-md"
    >
      {tooltipContent}
    </Tooltip.Content>
  </Tooltip.Root>
{/if}
