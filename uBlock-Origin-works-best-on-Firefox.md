This document explains why uBO works best in Firefox.

### CNAME-uncloaking

Ability to uncloak 3rd-party servers disguised as 1st-party through [CNAME record](https://en.wikipedia.org/wiki/CNAME_record). The effect of this is to make uBO on Firefox the most efficient at blocking 3rd-party trackers relative to other browser/blocker pairs:

![c](https://user-images.githubusercontent.com/585534/103416937-b623c400-4b56-11eb-8e94-b4851a2248b7.png)

The dark green/red bars are uBO before/after it gained the ability to uncloak CNAMEs on Firefox.

Source: [_"Characterizing CNAME Cloaking-Based Tracking on the Web"_](https://blog.apnic.net/2020/08/04/characterizing-cname-cloaking-based-tracking/) at [Asia Pacific Network Information Centre](https://www.apnic.net/about-apnic/), August 2020.

### IP address filtering

Since uBO is able to fetch the DNS record related to a specific URL, it can filter according to the IP addresses present in DNS record. See [`ipaddress=`](./Static-filter-syntax#ipaddress).

### HTML filtering

[HTML filtering](./Static-filter-syntax#html-filters) is the ability to filter the response body of HTML documents _before_ parsing them by the browser.

For example, this allows the removal of specific tags in HTML documents before they are parsed and executed by the browser, something not possible in a reliable manner in other browsers. This feature requires the [`webRequest.filterResponseData()`](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/webRequest/filterResponseData) API, currently only available in Firefox.

### Response body filtering

See [Implement network filter option `replace=`](https://github.com/gorhill/uBlock/commit/7c3e060c01).

### Browser launch

Firefox will wait for uBO to be ready before sending network requests from already opened tab(s) at browser launch.

In Chromium-based browsers, this is not the case. Tracker/advertisement payloads may find their way into already opened tabs before uBO is ready, while Firefox will properly filter these.

Reliably blocking at browser launch is especially important for whoever uses default-deny mode for 3rd-party resources or JavaScript.

A [setting](./Dashboard:-Filter-lists#suspend-network-activity-until-all-filter-lists-are-loaded) is available, disabled by default, to mitigate this issue in Chromium-based browsers. This setting does not cover 100% of all use cases, and some exceptions may apply. 

Also see related discussion: [Blocking "early" requests is not possible](https://github.com/gorhill/uBlock/issues/1327)

### Delaratively-injected scriptlets

Scriptlet filters are injected as declarative content scripts through Firefox-specific [`contentScripts` API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/contentScripts), such that there are no issues of race condition with a web page's own JavaScript.

### Native PSL API

Firefox exposes [`publicSuffix` API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/publicSuffix) to MV2 extensions such that uBO can use this native API instead of its own [JS-based version](https://github.com/gorhill/publicsuffixlist.js). The [native API](https://searchfox.org/firefox-main/rev/58d2c916b7bc1944b9cf34f0d74ce909fbe73e65/toolkit/components/extensions/webidl-api/ExtensionPublicSuffix.cpp) also mean that uBO no longer needs to fetch the PSL list from remote server as the API guarantees always up to date results.

### Storage compression

The Firefox version of uBO uses LZ4 compression by default to store raw filter lists, compiled list data, and memory snapshots to disk storage.

LZ4 compression requires the use of [`IndexedDB`](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API), which is problematic with Chromium-based browsers in the incognito mode where instances of `IndexedDB` get reset, causing uBO to launch inefficiently and with out-of-date filter lists (see [#399](https://github.com/uBlockOrigin/uBlock-issues/issues/399)). `IndexedDB` is required because it supports storing [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob)-based data, a capability unavailable to [`browser.storage.local` API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage/local).