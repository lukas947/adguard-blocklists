# AdGuard Home DNS filters

These lists contain the shared rules from an AdGuard Home custom configuration.

| List | Rules | Subscription |
| --- | ---: | --- |
| TV4 Play | 1 | [Raw TXT](https://raw.githubusercontent.com/lukas947/adguard-blocklists/main/blocklists/tv4-play.txt) |
| Service domain blocks | 4 | [Raw TXT](https://raw.githubusercontent.com/lukas947/adguard-blocklists/main/blocklists/service-domains.txt) |
| Philips Hue | 2 | [Raw TXT](https://raw.githubusercontent.com/lukas947/adguard-blocklists/main/blocklists/philips-hue.txt) |
| Shared exceptions | 11 | [Raw TXT](https://raw.githubusercontent.com/lukas947/adguard-blocklists/main/exceptions/shared.txt) |

Add each subscription under **Filters → DNS blocklists**. Add the shared exceptions there too so the `@@` rules stay in the same filtering engine and retain normal `$important` precedence. AdGuard Home's **DNS allowlists** are evaluated separately and take precedence over DNS blocklists.

Keep device-specific rules in **Custom filtering rules**. After enabling and refreshing the subscriptions, remove only the corresponding shared rules from the custom field and check the query log for the affected devices. The important ePDG block takes precedence over a plain matching exception. The TV4 Play block is a single hostname from the supplied configuration. Playback testing is pending.

[AdGuard DNS rule syntax](https://adguard-dns.io/kb/general/dns-filtering-syntax/) · [AdGuard Home filtering precedence](https://github.com/AdguardTeam/AdGuardHome/issues/8709)
