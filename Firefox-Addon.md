##Cannot install firefox Addon!!!
No problem. [How to Disable signing requirement](https://support.mozilla.org/ja/kb/add-on-signing-in-firefox#w_accoaechlhauagkiniaceaoiaeaoao-ioiocdckaiaaaa) to install stray addon.



#Camera Extension
[SonyCameraRemoteControllerAddon](https://github.com/hrl7/SonyCameraRemoteControllerAddon) is developed with [cfx](https://developer.mozilla.org/en/Add-ons/SDK/Tools/cfx).

> cfx is no longer supported as of Firefox 44 and no longer accepted for add-on submission. jpm should now be used instead.

cfx is deprecated, so you should develop with [jpm](https://developer.mozilla.org/en-US/Add-ons/SDK/Tools/jpm#Installation) probably. The significant point is the way to avoid restriction of [Same-Origin-Policy](https://developer.mozilla.org/en/docs/Web/Security/Same-origin_policy).


