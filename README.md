# Nostr Widgets

Embed Nostr notes into your website.

## Note

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script>
<nostr-note data='{...}'></nostr-note>
```

### Attributes

| attribute | required | value |
| --------- | :------: | ----- |
| `data` | yes | Note JSON, e.g. `{ "kind": 1, "id": "", "pubkey": "", ... }` |
| `profile-url` | no | Profile link template containing `{profile}` |
| `event-url` | no | Event link template containing `{event}` |
| `hashtag-url` | no | Hashtag link template containing `{hashtag}` |
| `icon-url` | no | URL of the image displayed in the upper-right corner |

Each optional attribute can be set independently. Omitted attributes retain the
existing nostter links and icon. In particular, the author's default profile
link prefers their NIP-05 identifier when available.

- `{profile}` is the author's `npub` for their picture and name, or the original
  `npub` or `nprofile` for a profile reference in the note.
- `{event}` is the note's `nevent` for the icon and date, or the original `note`,
  `nevent`, or `naddr` for an event reference in the note. Original references
  retain their relay hints and other encoded information.
- `{hashtag}` is the hashtag as it appears in the note, without `#`, URL encoded
  without changing its case or normalizing it. If the destination needs `#`,
  include `%23` in the template, as in
  `https://nostter.app/search?q=%23{hashtag}`.

For example:

```html
<nostr-note
  data='{...}'
  profile-url="https://example.com/users/{profile}"
  event-url="https://example.com/notes/{event}"
  hashtag-url="https://example.com/search?q={hashtag}"
  icon-url="https://example.com/icon.svg"
></nostr-note>
```

### Styles

You can override styles with CSS variables.  
See the `:host` of [Note.svelte](./src/lib/Note.svelte) for the list of variables.

```html
<nostr-note data='{...}' style="--border-color: red;"></nostr-note>
```
