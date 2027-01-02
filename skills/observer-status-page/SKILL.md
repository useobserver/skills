---
name: observer-status-page
description: Changes how an Observer status page looks and what it shows. Reads pages and changes their settings (title, layout, time zone, language, subscriptions, branding, links, announcement, group order, search engine settings, theme preset), gives a page the look of a website, posts news on it (neither an incident nor planned work), arranges metrics in groups through a config document, and makes a protected page public only after explicit confirmation. Explains what stays in the console (password, IP allow-list, JWT, customer-scoped and SSO access, custom CSS, custom domains). Use when the user says "what's our status page URL", "switch the page to German", "group the metrics by region", "use the Panel layout", "make it look like our website", "tell customers the old API is ending", "stop search engines indexing the page", or "make the page public". For outages use observer-incidents; for planned work observer-maintenance; for new checks observer-checks; for the config file in git observer-config-as-code.
license: ISC
---

# Status pages

A status page shows chosen metrics, grouped and ordered, with its own look and
access mode. Settings change with `updatePage` or a page entry in a config
document. Through the API, which metrics show and how they are grouped
changes only through a config document (the console page editor can also
change them).

Needs: `read:config`; changes need `write:config`. News needs `read:incidents`
to read and `write:incidents` to post, because visitors see it. A client that
signed in with OAuth has both, unless the user switched off `write:incidents`; a
key from the device flow cannot post. On a scope error, ask the user to add
it. Do not retry.

## Read first

1. `listPages`: every page with `subdomain`, `title`, `public_url` (the active
   custom domain, else `https://<subdomain>.use.observer`), `access_mode` and
   custom domain state.
2. `getPage` for the one to change: its settings and its metrics in display
   order.

To give someone the address, use `public_url`.

## Change settings

1. Collect only the fields that change. `updatePage` changes the fields you
   send; the rest keep their value.

   | Field | Values |
   |---|---|
   | `title` | 2 to 120 characters |
   | `layout` | `minimal` (the Pulse layout), `panel`, `blueprint`, `signal` |
   | `timezone` | IANA name, for example `Europe/London` (default UTC) |
   | `locale` | `en`, `es`, `fr`, `de`, `pt-BR`, `it`, `nl`, `ja`, `ar`, `zh-CN` |
   | `allow_subscriptions`, `show_auto_refresh` | true or false |
   | `hide_branding` | true needs Starter or above |
   | `announcement` | `{ text, link, ends_at }`, one fixed line in the header; `text` up to 200 characters; `null` removes it |
   | `support_link` | `{ href, label }`, a header button; https or `mailto:`; `null` removes it |
   | `intro` | one sentence under the title, up to 200 characters |
   | `time_format` | `24h` (default) or `12h` |
   | `footer_links` | up to 5 `{ label, href }`; replaces the whole list |
   | `metric_group_order` | group names in order, `null` for ungrouped; `null` resets |
   | `metric_group_summary` | show each group as one summary row |
   | `seo_description`, `seo_noindex` | search engine text; ask engines not to index |
   | `theme` | `{ "preset": "<slug>" }`, replaces colours, fonts and spacing; slugs below |
   | `access_mode` | only `public` (see below) |

2. Show the user the before and after values. Page changes are visible to
   visitors at once.
3. Call `updatePage`. The response is the page plus `changed`, the settings
   that changed.
4. Verify: compare `changed` with what you meant to change, and `getPage`
   if anything looks off.

Theme presets: `minimal-dark`, `minimal-light`, `vibrant-card`, `monochrome`,
`corporate-blue`, `terminal-green`, `pastel`, `serif-newspaper`, `panel-dark`,
`panel-light`, `blueprint-dark`, `blueprint-light`. Any preset works with any
layout. A page without a theme of its own takes the layout's own colours, so to
switch to Panel, `layout` is often enough. `getPage` shows the current preset as
`theme_preset`. Applying one replaces colours and fonts the user chose by hand
in the console: say that first.

### Copy the look of a website

`setPageLook` with the page's id and `{ "website": "https://example.com" }`
reads the user's own public website and puts its colours, type, corners and
icon on the page, adjusted until the words can be read.

1. `getPage`. If `theme` is set, the page has a look of its own, which this
   replaces: say so and get a yes. A logo the page already has is kept.
2. `setPageLook`. Visitors see it at once. `look` says what was taken.
3. Give the user `public_url` to look at.

If it fails: 422 `look_unreadable` means the website did not answer or had
nothing to take; nothing changed, and `detail` says which. Offer a preset.

If a config document names that setting for the page, update the document
too, or its next apply sets the old value again.

## Make a page public

`access_mode: public` removes the page's password, allow-list, JWT, customer
scoping or SSO, and anyone can open it. Do this only when the user asks for
it in this conversation: name the current mode, say that its protection will
be removed, and get an explicit yes. Restating `public` on a public page
changes nothing. The other access modes carry credentials and are set only in
the console.

## Post news

News is for what visitors should know that is not a problem: an old API
version that ends, new support hours, a new sender address. It does not change
the page's status. For an outage open an incident (`observer-incidents`); for
planned work schedule a window (`observer-maintenance`).

1. `listPageNews` with the page's id: check it isn't there already.
2. Agree the text and show it in full:
   - `title`, up to 140 characters.
   - `body`, plain text up to 5,000 characters. Optional.
   - `top_until`, the time until which it stands at the top of the page.
     Without it, the news is only in the page's history.
   - `notify_subscribers`, default false. Ask; never turn it on by yourself.
3. After an explicit yes, `postPageNews`. It is on the page and in its feeds at
   once. It cannot be reworded, and subscribers cannot be told later.
4. Verify with `listPageNews` and give the user its `public_url`.

`updatePageNews` with `top_until: null` takes it off the top now and keeps it
in the history; a later time keeps it up longer. `deletePageNews` removes it
for good, but emails that went out stay sent: confirm by title first. To
correct a mistake, delete it and post it again. A page holds up to 200; then
`postPageNews` answers 409 `news_limit_reached`.

An `announcement` is different: a line in the header that is part of the
page's design and leaves nothing in the history. While news stands at the top,
it takes the announcement's place.

## Arrange metrics and groups

Which metrics a page shows, their group and their order live in the page's
`metrics` list in a config document:

```yaml
pages:
  - key: status
    subdomain: acme-status
    metrics:
      - { metric: api-health, group: API, order: 1 }
      - { metric: api-latency-3f9a1c, group: API, order: 2 }
      - { metric: db-connections, group: Data }
    metric_group_order: [API, Data]
    metric_group_summary: true
```

1. `exportConfig` with `all: true`, take the page entry as it is.
2. Edit `metrics`; references can name existing metrics by key.
3. `applyConfig` with `dryRun: true`. The page's diff lists metrics `added`,
   `removed` and `changed` and the `settings` that change. Show it.
4. Apply after approval, then `getPage` to confirm the order.

Per-metric console settings (public label, uptime bar) are kept by apply.

## Console only

Password, IP allow-list, JWT, customer-scoped and SSO access; custom CSS;
custom domains (and removing one before deleting a page). Point the user to
the console for these.

## Deleting a page

`deletePage` (config-managed pages only) is permanent and unpublishes the
address. Confirm by name and subdomain first. 409 `in_use` lists active
subscribers (`cascade: true` only with consent); 409
`custom_domain_attached` means remove the domain in the console first. Then
remove the page from the config document.

## Example requests

- "What's the link to our status page?"
- "Change the status page to Japanese and Tokyo time."
- "Group the checks into API, Website and Data, in that order."
- "Remove the password, the page can be public now."
- "Hide the page from Google while we're testing."
- "Use the Panel layout with the dark look."
- "Make the status page look like our website."
- "Post on the status page that API v1 ends on 1 March, for two weeks."

Guides: https://docs.use.observer/docs/guides/theme-customization,
https://docs.use.observer/docs/guides/page-news and
https://docs.use.observer/docs/guides/search-engine-settings
