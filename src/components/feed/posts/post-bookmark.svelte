<script lang="ts">
  import {
    is_bookmarked,
    type post_data,
  } from "../../../global/bookmarks.svelte";
  import PostBookmarksDiv from "./post-bookmarks-div.svelte";

  let { post }: { post: post_data } = $props();

  let bookmarks_options = $state(false);
  let bookmarked = $derived(is_bookmarked(post));
</script>

<button
  type="button"
  onclick={() => (bookmarks_options = true)}
  aria-haspopup="dialog"
  class="post__bookmark-button"
  class:active={bookmarked && !bookmarks_options}
  style:opacity={bookmarks_options ? "0.4" : undefined}
  aria-label={bookmarked ? "Gerenciar post salvo" : "Salvar post"}
>
  <svg
    class="post__bookmark-svg"
    xmlns="http://www.w3.org/2000/svg"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="1.5"
    stroke-linecap="round"
    stroke-linejoin="round"
  >
    <path
      d="M17 3a2 2 0 0 1 2 2v15a1 1 0 0 1-1.496.868l-4.512-2.578a2 2 0 0 0-1.984 0l-4.512 2.578A1 1 0 0 1 5 20V5a2 2 0 0 1 2-2z"
    ></path>
  </svg>
</button>

{#if bookmarks_options}
  <PostBookmarksDiv {post} on_close={() => (bookmarks_options = false)} />
{/if}

<style lang="scss">
  .post {
    &__bookmark-button {
      width: 30px;
      height: 30px;
      border-radius: 50%;
      display: flex;
      justify-content: center;
      align-items: center;
      background-color: transparent;
      color: white;
      border: 0;
      margin-right: -8px;
      cursor: pointer;
      transition: transform 0.15s ease;

      &.active path {
        fill: rgb(255, 255, 255);
        stroke: currentColor;
      }

      &:hover {
        transform: scale(1.1);
      }
    }

    &__bookmark-svg {
      width: 22px;
      height: 22px;
      stroke-width: 1.4px;
      stroke-linejoin: round;
      stroke-linecap: round;
    }
  }
</style>
