<script lang="ts">
  import { onDestroy } from "svelte";
  let {
    url,
    title,
    description,
  }: {
    url: string;
    title: string;
    description: string | null;
  } = $props();

  const has_share =
    typeof navigator !== "undefined" && typeof navigator.share === "function";

  let toast_message = $state("");
  let toast_visible = $state(false);
  let toast_leaving = $state(false);
  let toast_key = $state(0);
  let toast_timeout: ReturnType<typeof setTimeout> | undefined;
  let toast_remove_timeout: ReturnType<typeof setTimeout> | undefined;
  let toast_component_destroyed = false;

  function show_toast(message: string): void {
    if (toast_component_destroyed) return;

    // Cancela os dois timers para que uma chamada nova substitua a anterior.
    clearTimeout(toast_timeout);
    clearTimeout(toast_remove_timeout);

    toast_message = message;
    toast_leaving = false;
    toast_visible = true;
    toast_key += 1;

    toast_timeout = setTimeout(() => {
      toast_visible = false;
      toast_leaving = true;

      // Mantém o elemento no DOM até a animação de saída terminar.
      toast_remove_timeout = setTimeout(() => {
        toast_message = "";
        toast_leaving = false;
      }, 230);
    }, 2500);
  }

  async function share_post() {
    if (
      typeof navigator !== "undefined" &&
      typeof navigator.share === "function"
    ) {
      try {
        await navigator.share({
          title,
          text: description || "Confira este post:",
          url,
        });
      } catch (error: unknown) {
        const was_cancelled =
          error instanceof DOMException && error.name === "AbortError";

        if (!was_cancelled) console.error(error);
      }
    } else {
      try {
        await navigator.clipboard.writeText(url);
        show_toast("Link copiado!");
      } catch (err: unknown) {
        console.error("Erro ao copiar", err);
      }
    }
  }

  onDestroy(() => {
    toast_component_destroyed = true;

    clearTimeout(toast_timeout);
    clearTimeout(toast_remove_timeout);
  });
</script>

<div class="post__share-container">
  {#key toast_key}
    {#if toast_message}
      <div
        class="toast"
        class:visible={toast_visible}
        class:leaving={toast_leaving}
        role="status"
        aria-live="polite"
      >
        {toast_message}
      </div>
    {/if}
  {/key}

  <button class="post__share-button" onclick={share_post}>
    {#if has_share}
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="1.4"
        stroke-linecap="round"
        stroke-linejoin="round"
        ><circle cx="18" cy="5" r="3" /><circle cx="6" cy="12" r="3" /><circle
          cx="18"
          cy="19"
          r="3"
        /><line x1="8.59" x2="15.42" y1="13.51" y2="17.49" /><line
          x1="15.41"
          x2="8.59"
          y1="6.51"
          y2="10.49"
        /></svg
      >
    {:else}
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="24"
        height="24"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        class="lucide lucide-link-2 preview-icon"
        ><path d="M9 17H7A5 5 0 0 1 7 7h2" /><path
          d="M15 7h2a5 5 0 1 1 0 10h-2"
        /><line x1="8" x2="16" y1="12" y2="12" /></svg
      >
    {/if}
  </button>
</div>

<style lang="scss">
  .post {
    &__share-button {
      background: none;
      border: 0px;
      margin-right: 14px;

      & svg {
        width: 20px;
        height: 20px;
        margin-top: 4px;

        & circle,
        line,
        path {
          color: rgb(82, 82, 82);
        }
      }
    }
  }

  .post__share-container {
    position: relative;
    display: flex;
    align-items: center;
  }

  .toast {
    position: absolute;
    right: 5px;
    bottom: calc(100% + 9px);
    padding: 9px 13px;
    background: #252532;
    color: white;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 600;
    line-height: 1.2;
    white-space: nowrap;
    opacity: 0;
    visibility: hidden;
    pointer-events: none;
    transform: translate3d(0, 8px, 0) scale(0.94);
    transform-origin: bottom right;
    filter: blur(1px);
    transition:
      opacity 190ms ease,
      transform 230ms cubic-bezier(0.4, 0, 0.2, 1),
      filter 190ms ease,
      visibility 0s linear 230ms;
    will-change: opacity, transform;
    z-index: 10;

    &::after {
      content: "";
      position: absolute;
      right: 10px;
      top: 100%;
      border: 6px solid transparent;
      border-top-color: #252532;
    }

    &.visible {
      opacity: 1;
      visibility: visible;
      transform: translate3d(0, 0, 0) scale(1);
      filter: blur(0);
      transition-delay: 0s;
      animation: toast-enter 340ms cubic-bezier(0.16, 1, 0.3, 1) both;
    }

    &.leaving {
      visibility: visible;
      animation: toast-exit 220ms cubic-bezier(0.4, 0, 1, 1) both;
    }
  }

  @keyframes toast-enter {
    0% {
      opacity: 0;
      transform: translate3d(0, 12px, 0) scale(0.9);
      filter: blur(2px);
    }

    70% {
      opacity: 1;
      transform: translate3d(0, -2px, 0) scale(1.025);
      filter: blur(0);
    }

    100% {
      opacity: 1;
      transform: translate3d(0, 0, 0) scale(1);
      filter: blur(0);
    }
  }

  @keyframes toast-exit {
    from {
      opacity: 1;
      transform: translate3d(0, 0, 0) scale(1);
      filter: blur(0);
    }

    to {
      opacity: 0;
      transform: translate3d(0, 7px, 0) scale(0.96);
      filter: blur(1px);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .toast,
    .toast.visible,
    .toast.leaving {
      animation: none;
      transition: none;
      filter: none;
      transform: none;
    }
  }
</style>
