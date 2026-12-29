<script lang="ts">
  import Icons from "./Icons.svelte";

  interface Props {
    message: string | null;
    kind?: "error" | "info";
    actionLabel?: string | null;
    onAction?: (() => void) | null;
    onDismiss: () => void;
  }

  let { message, kind = "error", actionLabel = null, onAction = null, onDismiss }: Props = $props();
</script>

{#if message}
  <div
    role="alert"
    aria-live="assertive"
    class="fixed right-4 bottom-4 z-50 w-[min(24rem,calc(100vw-2rem))] rounded-md border border-[var(--border-color)] px-3.5 py-2.5 text-xs shadow-lg"
    style="
      background: {kind === 'info' ? 'var(--ok-bg)' : 'var(--err-bg)'};
      color: {kind === 'info' ? 'var(--ok-text)' : 'var(--err-text)'};
    "
  >
    <div class="flex items-start gap-2.5">
      <span class="mt-0.5 shrink-0">
        <Icons name={kind === "info" ? "check" : "alert"} size={15} />
      </span>
      <span
        class="min-w-0 flex-1 leading-relaxed font-medium [overflow-wrap:anywhere] line-clamp-3"
        title={message}
      >
        {message}
      </span>
      <button
        type="button"
        onclick={onDismiss}
        aria-label="Dismiss notification"
        class="-mt-0.5 -mr-1 flex h-6 w-6 shrink-0 items-center justify-center rounded hover:bg-black/10"
      >
        <Icons name="close" size={13} />
      </button>
    </div>
    {#if actionLabel && onAction}
      <div class="mt-2 flex justify-end">
        <button
          type="button"
          onclick={onAction}
          class="rounded border border-current/50 px-2.5 py-1 text-[11px] font-semibold hover:bg-black/10"
        >
          {actionLabel}
        </button>
      </div>
    {/if}
  </div>
{/if}
