### Safari
There was support for Safari in the past, several years ago, but not anymore, and it's unknown whether there will be again or not, however there are currently ongoing active main discussions regarding its revival in the coming future:
- [Explanation of the state of uBlock Origin (and other blockers) for Safari](https://github.com/el1t/uBlock-Safari/issues/158)
- [feature: maybe it's time to rethink the possibility of porting to Safari](https://github.com/uBlockOrigin/uBOL-home/issues/52)
- [Safari Version](https://github.com/gorhill/uBlock/issues/1596)
- [Is there going to be a Safari version coming soon?](https://github.com/uBlockOrigin/uBlock-issues/discussions/3197)

Hence there is no point in spamming the issue tracker by creating new separate duplicates over and over, discussion and sharing opinions should be continued in already existing main threads, new threads will be labeled as `invalid` or `duplicate` and closed.

### Canary

Chrome/Edge Canary are not officially supported, due to too high likelihood of breakage ([example](https://github.com/uBlockOrigin/uBlock-issues/issues/3217#issuecomment-2227376037)). Use either beta or stable.

Also there exists a big pile of invalid issues created over years by Canary users, many of them with an answer: "don't open issues with Canary":
- (01.2016) [gorhill/uBlock/issues/1252#issuecomment-172654184](https://github.com/gorhill/uBlock/issues/1252#issuecomment-172654184)
- (01.2016) [gorhill/uBlock/issues/1253#issuecomment-172651477](https://github.com/gorhill/uBlock/issues/1253#issuecomment-172651477)
- (02.2016) [gorhill/uBlock/issues/1335#issuecomment-178927374](https://github.com/gorhill/uBlock/issues/1335#issuecomment-178927374)
- (04.2017) [gorhill/uBlock/issues/2546#issuecomment-294603426](https://github.com/gorhill/uBlock/issues/2546#issuecomment-294603426)
- (08.2017) [gorhill/uBlock/issues/2896#issuecomment-324897929](https://github.com/gorhill/uBlock/issues/2896#issuecomment-324897929)
- (06.2018) [uBlockOrigin/uBlock-issues/issues/57#issuecomment-394481405](https://github.com/uBlockOrigin/uBlock-issues/issues/57#issuecomment-394481405)
- (08.2018) [uBlockOrigin/uBlock-issues/issues/177#issuecomment-414500231](https://github.com/uBlockOrigin/uBlock-issues/issues/177#issuecomment-414500231)
- (10.2018) [uBlockOrigin/uBlock-issues/issues/273#issuecomment-430796056](https://github.com/uBlockOrigin/uBlock-issues/issues/273#issuecomment-430796056)
- (11.2018) [uBlockOrigin/uBlock-issues/issues/294#issuecomment-434950694](https://github.com/uBlockOrigin/uBlock-issues/issues/294#issuecomment-434950694)
- (11.2018) [uBlockOrigin/uBlock-issues/issues/294#issuecomment-435066706](https://github.com/uBlockOrigin/uBlock-issues/issues/294#issuecomment-435066706)
- (04.2021) [uBlockOrigin/uBlock-issues/issues/1562#issuecomment-824048891](https://github.com/uBlockOrigin/uBlock-issues/issues/1562#issuecomment-824048891)
- (06.2022) [uBlockOrigin/uBlock-issues/issues/2139#issuecomment-1153992778](https://github.com/uBlockOrigin/uBlock-issues/issues/2139#issuecomment-1153992778)
- (07.2024) [uBlockOrigin/uBlock-issues/issues/3217#issuecomment-2227376037](https://github.com/uBlockOrigin/uBlock-issues/issues/3217#issuecomment-2227376037)

Hence there is no point in spamming the issue tracker by creating new invalid issues over and over, new threads will be labeled as `invalid` or `duplicate` and closed.

### Mobile

The only mobile platform that is officially supported by uBO is Firefox Mobile:
- https://github.com/uBlockOrigin/uBlock-issues/discussions/4193#discussioncomment-19453107
- https://github.com/uBlockOrigin/uBlock-issues/issues/3531#issuecomment-2612349906
- https://github.com/uBlockOrigin/uBlock-issues/issues/3478#issuecomment-2525365917
- https://github.com/uBlockOrigin/uBlock-issues/issues/1890#issuecomment-998068582

### Arc

Arc is not officially supported. Arc has stated it will be discontinued on December 22, 2026.

### Brave

Since the deprecation of MV2, uBO has been Brave-hosted, which means Brave has been hosting uBO and few other MV2 extensions in its own repository:
- https://brave.com/blog/brave-shields-manifest-v3/
- https://github.com/uBlockOrigin/uBlock-issues/discussions/3821

### Dia

Dia is not officially supported.

### Edge iOS:

Edge iOS is not officially supported:
- https://github.com/uBlockOrigin/uAssets/issues/34781#issuecomment-6086126267

### Helium

Helium is not officially supported. Helium includes their own customized version of uBO which is not supported by the uBO project.

### IronFox

IronFox is not officially supported. IronFox includes their own customized version of uBO which is not supported by the uBO project.

### Kiwi

Kiwi is not officially supported. It disables ad blockers on pages, and it's implemented in a way which can be exploited by any page. It also lags with updates, exposing users to security issues. 
- https://github.com/uBlockOrigin/uBlock-issues/issues/2791#issuecomment-1699419516

### Tor

Since by default Tor browser runs in Private mode (Incognito), uBO requires a permission "Allow this extension to run in Private Windows" to be accepted, this permission can be accepted during uBO installation, or changed later in browser addons settings, see related links:
- extensions in Private mode: https://support.mozilla.org/en-US/kb/extensions-private-browsing
- related uBO issue: [ublock doesn't work on Tor](https://github.com/uBlockOrigin/uBlock-issues/issues/3330)
- about Private mode: https://support.mozilla.org/en-US/kb/private-browsing-use-firefox-without-history
- ongoing discussion regarding shipping uBO with Tor browser by default:
[Add uBlock Origin to the Tor Browser](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/17569)
- other uBO & Tor related issues:
  - https://github.com/uBlockOrigin/uBlock-issues/issues?q=in%3Atitle+tor
  - https://github.com/gorhill/uBlock/issues?q=in%3Atitle+tor





