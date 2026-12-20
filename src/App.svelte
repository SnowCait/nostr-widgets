<script lang="ts">
  import "./lib/index";
  import { onMount } from "svelte";
  import * as nip19 from "nostr-tools/nip19";
  import { SimplePool } from "nostr-tools/pool";
  import type { Event } from "nostr-tools/core";

  const defaultRelays = [
    "wss://relay.nostr.band/",
    "wss://nos.lol/",
    "wss://relay.damus.io/",
    "wss://yabu.me/",
  ];

  let nevent = $state("");
  let event = $state<Event | null>(null);
  let customization = $state({
    "profile-url": "",
    "event-url": "",
    "hashtag-url": "",
    "icon-url": "",
  });
  let attributes = $derived(
    Object.fromEntries(
      Object.entries(customization).filter(([, value]) => value !== ""),
    ),
  );

  function escapeAttribute(value: string) {
    return value
      .replaceAll("&", "&amp;")
      .replaceAll('"', "&quot;")
      .replaceAll("'", "&#39;")
      .replaceAll("<", "&lt;")
      .replaceAll(">", "&gt;")
      .replaceAll("\r", "&#13;");
  }

  let code = $derived(
    [
      '<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"><\/script>',
      `<nostr-note data='${escapeAttribute(JSON.stringify(event))}'${Object.entries(
        attributes,
      )
        .map(([name, value]) => ` ${name}="${escapeAttribute(value)}"`)
        .join("")}></nostr-note>`,
    ].join(""),
  );

  onMount(async () => {
    const params = new URLSearchParams(window.location.search);
    nevent = params.get("nevent") ?? "";
    if (!nevent) {
      return;
    }
    try {
      const result = nip19.decode(nevent.trim());
      if (result.type !== "nevent") {
        return;
      }
      const { id, relays } = result.data;
      const pool = new SimplePool();
      event = await pool.get([...(relays ?? []), ...defaultRelays], {
        ids: [id],
      });
    } catch (error) {
      console.error(error);
    }
  });
</script>

<main>
  <h1>Nostr Widgets</h1>
  <p>Embed Nostr notes into your website.</p>

  <form>
    <input
      type="text"
      name="nevent"
      placeholder="nevent1..."
      bind:value={nevent}
    />
    <input type="submit" value="Show" />
  </form>

  {#if event}
    <nostr-note
      data={JSON.stringify(event)}
      profileUrl={customization["profile-url"] || undefined}
      eventUrl={customization["event-url"] || undefined}
      hashtagUrl={customization["hashtag-url"] || undefined}
      iconUrl={customization["icon-url"] || undefined}
    ></nostr-note>
    <section class="customize">
      <h2>Customize</h2>
      <label>
        Profile URL
        <input
          type="text"
          placeholder={"https://example.com/users/{profile}"}
          bind:value={customization["profile-url"]}
        />
      </label>
      <label>
        Event URL
        <input
          type="text"
          placeholder={"https://example.com/notes/{event}"}
          bind:value={customization["event-url"]}
        />
      </label>
      <label>
        Hashtag URL
        <input
          type="text"
          placeholder={"https://example.com/search?q=%23{hashtag}"}
          bind:value={customization["hashtag-url"]}
        />
      </label>
      <label>
        Icon URL
        <input
          type="text"
          placeholder="https://example.com/icon.svg"
          bind:value={customization["icon-url"]}
        />
      </label>
    </section>
    <section>
      <button onclick={() => navigator.clipboard.writeText(code)}>
        Copy code
      </button>
      <textarea>{code}</textarea>
    </section>
  {/if}
</main>

<footer>
  <a
    href="https://github.com/SnowCait/nostr-widgets"
    target="_blank"
    rel="noopener noreferrer">GitHub</a
  >
</footer>

<style>
  :global(#app) {
    width: 100%;
    min-width: 0;
    box-sizing: border-box;
  }

  form,
  section {
    margin: 2rem auto;
  }

  input {
    padding: 0.5rem;
  }

  form input[type="text"] {
    width: 500px;
    max-width: 100%;
    box-sizing: border-box;
  }

  .customize {
    text-align: left;
  }

  .customize label {
    display: block;
    margin-bottom: 1rem;
  }

  .customize input {
    display: block;
    width: 100%;
    box-sizing: border-box;
  }

  textarea {
    box-sizing: border-box;
    width: 100%;
    height: 10rem;
  }

  footer a {
    color: gray;
  }
</style>
