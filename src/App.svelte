<script lang="ts">
  import "./lib/index";
  import { onMount } from "svelte";
  import * as nip19 from "nostr-tools/nip19";
  import { SimplePool } from "nostr-tools/pool";
  import type { Event } from "nostr-tools/core";

  const defaultRelays = [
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

  let code = $derived.by(() => {
    const note = document.implementation
      .createHTMLDocument()
      .createElement("nostr-note");
    note.setAttribute("data", JSON.stringify(event));
    for (const [name, value] of Object.entries(attributes)) {
      note.setAttribute(name, value);
    }
    return (
      '<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"><\/script>' +
      note.outerHTML
    );
  });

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
          onblur={(event) =>
            (customization["profile-url"] = event.currentTarget.value)}
        />
      </label>
      <label>
        Event URL
        <input
          type="text"
          placeholder={"https://example.com/notes/{event}"}
          onblur={(event) =>
            (customization["event-url"] = event.currentTarget.value)}
        />
      </label>
      <label>
        Hashtag URL
        <input
          type="text"
          placeholder={"https://example.com/search?q=%23{hashtag}"}
          onblur={(event) =>
            (customization["hashtag-url"] = event.currentTarget.value)}
        />
      </label>
      <label>
        Icon URL
        <input
          type="text"
          placeholder="https://example.com/icon.svg"
          onblur={(event) =>
            (customization["icon-url"] = event.currentTarget.value)}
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
  form,
  section {
    margin: 2rem auto;
  }

  input {
    padding: 0.5rem;
  }

  form {
    display: flex;
    gap: 4px;
  }

  form input[type="text"] {
    flex: 1;
    min-width: 0;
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
