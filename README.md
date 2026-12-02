# Edge New Tab Search → Google

A tiny Microsoft Edge extension that makes searches typed into the **Edge new tab page search box** go to Google instead of Bing — while keeping Edge's own new tab page (quick links, recently visited sites, layout) exactly as it is.

## Why

Edge has a setting, *Settings → Privacy, search, and services → Address bar and search → "Search on new tabs uses search box or address bar" → Address bar*, that's supposed to route new-tab searches through your default search engine. On some recent Edge builds (seen on 157.x) the new tab search box keeps sending searches to Bing even with that setting and Google as the default engine.

The usual workaround — an extension that replaces the new tab page with Google — has two drawbacks:

1. You lose Edge's new tab page (quick links / recent sites).
2. The replacement page loads a split second late and steals focus, so anything you've started typing in the address bar gets lost.

This extension doesn't touch the new tab page at all. It lets the search box do its thing, and redirects the resulting Bing search to the same query on Google before the Bing page loads.

## What it does (and doesn't)

- Redirects `bing.com/search?q=…` **only** when the search came from the new tab page — either initiated from `ntp.msn.com`, or carrying Bing's new-tab form code (`form=ANNT…`).
- Leaves every other Bing search alone (going to bing.com directly still works).
- No background script, no content scripts, no data collection. It's just a [`declarativeNetRequest`](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest) ruleset (`rules.json`); the browser applies the rules itself.
- Permissions: `declarativeNetRequest`, plus host access to `*.bing.com` so the redirect can apply.

## Install (unpacked)

1. Download or clone this repo somewhere it can stay.
2. Open `edge://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the repo folder.
4. Open a new tab and search from the search box.

Edge may occasionally nag about developer-mode extensions; it's safe to keep it enabled.

## Troubleshooting

If a new-tab search still lands on Bing, copy the Bing URL from the address bar and open an issue with it (the `form=` value in particular). Microsoft occasionally changes the form codes, and the rules in `rules.json` may need a new pattern.

## License

MIT
