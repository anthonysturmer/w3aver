<script lang="ts">
  import { onMount } from "svelte";
  import { bookmarks_colors_state } from "../../../global/bookmarks_colors.svelte";
  import {
    get_bookmark_color,
    toggle_bookmarks,
    type post_data,
  } from "../../../global/bookmarks.svelte";

  let { post, on_close }: { post: post_data; on_close: () => void } = $props();

  let dialog: HTMLDialogElement;
  let bookmark_color = $derived(get_bookmark_color(post));

  onMount(() => {
    dialog.showModal();
  });
</script>

<dialog
  bind:this={dialog}
  class="bookmarks-dialog"
  aria-label="Salvar post"
  closedby="any"
  onclose={on_close}
>
  <div class="bookmarks-div">
    <header>
      <h2>Salvar post</h2>
      <button type="button" onclick={() => dialog.close()}>Fechar</button>
    </header>

    <div class="bookmark-options">
      {#each bookmarks_colors_state.items as option (option.id)}
        <button
          type="button"
          aria-pressed={bookmark_color === option.color}
          onclick={() => toggle_bookmarks(post, option.id)}
        >
          {option.name}
        </button>
      {/each}
    </div>
  </div>
</dialog>

<style lang="scss">
  .bookmarks-dialog {
    position: fixed;
    inset: 0;
    box-sizing: border-box;
    width: min(420px, calc(100% - 32px));
    height: fit-content;
    max-height: calc(100% - 32px);
    margin: auto;
    padding: 0;
    border: 1px solid #ffffff26;
    border-radius: 16px;
    background: #181821;
    color: white;
  }

  .bookmarks-dialog::backdrop {
    background: rgb(0 0 0 / 45%);
    backdrop-filter: blur(5px);
  }

  .bookmarks-div {
    padding: 20px;
  }

  header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    margin-bottom: 16px;
  }

  h2 {
    margin: 0;
    font-size: 1.125rem;
  }

  .bookmark-options {
    display: grid;
    gap: 8px;
  }

  button {
    padding: 8px 12px;
    border: 1px solid #ffffff26;
    border-radius: 8px;
    background: transparent;
    color: inherit;
    text-align: left;
    cursor: pointer;
  }

  button:hover,
  button[aria-pressed="true"] {
    background: #ffffff16;
  }
</style>
