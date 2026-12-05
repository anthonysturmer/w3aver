<script lang="ts">
  import {
    is_subscribed,
    toggle_subscriptions,
  } from "../../../global/subscriptions.svelte";
  import type { post_data } from "../../../global/bookmarks.svelte";
  import { iframe_url } from "../../../global/iframe.svelte";
  import { is_hidden, hide_profile } from "../../../global/hidden.svelte";
  import PostBookmark from "./post-bookmark.svelte";
  import PostShare from "./post-share.svelte";

  interface post_props {
    post: post_data;
    favicon?: string;
    on_profile_click: () => void;
    is_last: boolean;
  }

  let {
    post,
    favicon,
    on_profile_click,
    is_last = false,
  }: post_props = $props();

  let [url, post_favicon, title, image, description, tags, date] =
    $derived(post);
  let domain = $derived(new URL(url).hostname);
  let subscribed = $derived(is_subscribed(domain));
  let hidden = $derived(is_hidden(url));
</script>

<article
  class="post {is_last ? 'post--last' : ''}"
  style:display={hidden ? "none" : undefined}
>
  <div class="post__profile">
    <button class="post__profile-left" onclick={on_profile_click}>
      <img
        loading="lazy"
        src={post_favicon}
        class="post__favicon"
        alt={`Favicon de ${domain}`}
      />
      <p class="post__profile-name">{domain}</p>
    </button>

    <div class="post__profile-right">
      {#if !subscribed}
        <button
          class="post__hide-button"
          onclick={() => hide_profile(url)}
          aria-label={`Ocultar ${domain}`}
          title={`Ocultar ${domain}`}
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            ><circle cx="12" cy="12" r="10"></circle><path
              d="M4.929 4.929 19.07 19.071"
            ></path></svg
          >
        </button>
      {/if}

      <button
        class="post__subscribe {subscribed ? 'active' : ''}"
        onclick={() => toggle_subscriptions(url)}
      >
        {#if subscribed}
          <svg
            class="post__subscribe-svg"
            xmlns="http://www.w3.org/2000/svg"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M20 6 9 17l-5-5"></path>
          </svg>
        {:else}
          <svg
            width="16"
            height="16"
            xmlns="http://www.w3.org/2000/svg"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <circle cx="12" cy="12" r="10"></circle>
            <path d="M12 8v8"></path>
            <path d="M8 12h8"></path>
          </svg>
        {/if}
      </button>
    </div>
  </div>

  <a
    class="post__content-link"
    href={url}
    target="_blank"
    rel="noopener noreferrer"
    aria-label={`Abrir o site: ${title}`}
    onclick={(event) => {
      event.preventDefault();
      iframe_url.url = url;
    }}
  >
    <h2 class="post__title">{title}</h2>

    {#if image}
      <img
        loading="lazy"
        src={image}
        class="post__img"
        alt={`Imagem do post: ${title}`}
      />
    {/if}

    {#if description}
      <p class="post__description">{description}</p>
    {/if}
  </a>

  <div class="post__tag-div mobile">
    {#each tags as tag, index (index)}
      <button class="post__tag-button">{tag}</button>
    {/each}
  </div>

  <div class="post__bottom">
    <time class="post__data">{date}</time>

    <div class="post__tag-div desktop">
      {#each tags as tag, index (index)}
        <button class="post__tag-button">{tag}</button>
      {/each}
    </div>

    <PostShare {url} {title} {description} />
    <PostBookmark {post} />
  </div>
</article>

<style lang="scss">
  .post {
    width: 100%;
    gap: 10px;
    height: fit-content;
    display: flex;
    flex-direction: column;
    padding: 16px;
    border-top: 0;
    border-bottom: 1px solid rgba(255, 255, 255, 0.208);
    box-sizing: border-box;
    min-height: 200px;

    &--last {
      border-bottom: 0;
    }

    &__content-link {
      width: 100%;
      display: flex;
      flex-direction: column;
      gap: 10px;
      color: inherit;
      text-decoration: none;
    }

    &__profile {
      border: 1px solid rgba(255, 255, 255, 0.201);
      border-radius: 40px;
      padding: 5px;
      box-sizing: border-box;
      width: 100%;
      height: 48px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.9rem;
    }

    &__profile-left {
      height: 100%;
      width: fit-content;
      display: flex;
      flex-direction: row;
      align-items: center;
      gap: 10px;
      background-color: transparent;
      border: transparent;
    }

    &__profile-name {
      cursor: pointer;
    }

    &__profile-right {
      display: flex;
      flex-direction: row;
      gap: 10px;
      margin-right: 4px;

      & svg path,
      circle {
        color: rgb(82, 82, 82);
      }
    }

    &__favicon {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background-color: rgb(119, 127, 135);
    }

    &__subscribe {
      height: 20px;
      background-color: transparent;
      color: rgb(255, 255, 255);
      border: 0;
      margin-right: 7px;
      display: flex;
      justify-content: center;
      align-items: center;

      &-svg {
        width: 14px;
        margin-right: 4px;
        stroke-width: 2.5px;
      }
    }

    &__title {
      width: 100%;
      margin-top: 5px;
      margin-bottom: 5px;
      height: fit-content;
      max-height: 80px;
      font-size: 1.1rem;
      font-weight: 600;
      line-height: 1.3em;
      letter-spacing: 0.02em;
    }

    &__description {
      width: 100%;
      font-size: 0.9rem;
      color: #ffffffae;
      margin-top: -5px;
      font-weight: 500;
      line-height: 1.3em;
      letter-spacing: 0.02em;
      flex: 1;
    }

    &__img {
      width: 100%;
      border: 1px solid rgba(255, 255, 255, 0.253);
      aspect-ratio: 16 / 12;
      object-fit: cover;
      object-position: center;
    }

    &__bottom {
      width: 100%;
      position: relative;
      background-color: rgba(102, 20, 157, 0);
      color: rgba(255, 255, 255, 0.484);
      height: fit-content;
      display: flex;
      flex-direction: row;
      align-items: center;

      padding-bottom: 2px;
      font-size: 0.9rem;
    }

    @media (min-width: 600px) {
      &__bottom {
        padding-top: 10px;
      }
    }

    &__data {
      font-size: 0.8rem;
      color: rgb(177, 177, 177);
      letter-spacing: 1px;
      padding-left: 4px;
      white-space: nowrap;
    }

    &__tag-div {
      display: flex;
      flex-direction: row;
      gap: 12px;
      max-width: 100%;
      overflow-x: auto;
      padding: 2px;
      scrollbar-width: none;

      &::-webkit-scrollbar {
        display: none;
      }
    }

    &__tag-div.desktop {
      margin-left: 18px;
      flex: 1;
    }

    &__tag-div.mobile {
      margin-top: 2px;
    }

    @media (max-width: 600px) {
      &__tag-div.desktop button {
        display: none;
      }
    }

    @media (min-width: 600px) {
      &__tag-div.mobile {
        display: none;
      }
    }

    &__tag-button {
      background-color: rgba(252, 252, 252, 0);
      white-space: nowrap;
      padding: 3px 10px;
      border: 0;
      border-radius: 4px;
      color: rgba(255, 255, 255, 0.825);
      outline: 1px solid rgba(255, 255, 255, 0.16);
      cursor: default;
    }

    &__hide-button {
      background-color: transparent;
      border: 0;

      > svg {
        margin-bottom: -2.5px;
        width: 15px;
        height: 15px;
      }
    }
  }
</style>
