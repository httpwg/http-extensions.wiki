[Captive Portals](http://en.wikipedia.org/wiki/Captive_portal) are a perennial source of annoyance on the Internet. 

Current practice around them is fairly ad hoc; therefore, a first step at improving the situation would be to document current practice, with an eye towards encouraging alignment in behaviour.

Beyond that, there are a few interesting problems to solve, including:

* False Positives - some networks don't use a Web browser interface to log in; e.g., they [require a VPN to access the network](http://stackoverflow.com/questions/14606131/using-captive-network-assistant-on-macosx-to-connect-to-vpn). 
* False Negatives - because so many different heuristics are used, it's common for an OS or browser to think it's on an open network, [when in fact there is a captive portal](https://discussions.apple.com/thread/6251349).
* Longevity - often, it's necessary to [repeatedly log into a captive portal](https://community.aerohive.com/aerohive/topics/ios_7_captive_portal_issues). This could be because of limitations in the portal itself, or in the OS-side detection (some implementations don't send Cookies, for example).

Stakeholders in this discussion include:

* Operating System vendors (desktop and mobile) - captive portal detection / handling is most often done here
* Browser vendors - sometimes it happens here too
* Captive Portal vendors 
* Network operators

### References

* [Mozilla bug](https://bugzilla.mozilla.org/show_bug.cgi?id=562917)
* [Chrome docs](http://www.chromium.org/chromium-os/chromiumos-design-docs/network-portal-detection) and [recent bug](https://code.google.com/p/chromium/issues/detail?id=240237)
* [511 HTTP status code](http://tools.ietf.org/html/rfc6585#section-6) and [related Mozilla bug](https://bugzilla.mozilla.org/show_bug.cgi?id=728658)
* [Microsoft on how Vista handles network status](http://technet.microsoft.com/en-us/library/cc766017%28WS.10%29.aspx)
* [SuperUser on how Windows 7 handles network status](http://blog.superuser.com/2011/05/16/windows-7-network-awareness/)