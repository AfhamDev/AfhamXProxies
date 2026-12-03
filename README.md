# AfhamXProxies

Residential, Mobile, and Datacenter proxy network with country, US state, and city targeting, sticky sessions, and per-request rotation.

- Dashboard: [afhamxproxies.xyz](https://afhamxproxies.xyz)
- Python & Node.js SDK: [afhamxproxies-sdk](https://github.com/AfhamDev/afhamxproxies-sdk)
- Proxy Checker CLI: [afhamx-proxy-checker](https://github.com/AfhamDev/afhamx-proxy-checker)
- Chrome & Brave Extension: [AfhamXProxyExtension](https://github.com/AfhamDev/AfhamXProxyExtension)

## Proxy Pools

| Pool | Prefix | Notes |
| --- | --- | --- |
| Residential | `customer-resi-...` | Home ISP IPs with country, US state, and city targeting |
| Mobile | `customer-mobile-...` | Carrier mobile IPs |
| Datacenter | `customer-dc-...` | Low-latency datacenter IPs |

## Gateway Endpoints

- Host: `direct.afhamxproxies.xyz`
- Dual-protocol port (HTTP, HTTPS, SOCKS5): `14680`
- HTTP port range: `14700-14799`
- Auth: Proxy Basic Auth (`username` = routing string, `password` = your `afx_live_...` API key)

## Username Routing Syntax

Sticky session:

```text
customer-<pool>-country-<cc>[-state-<us_state>][-city-<city>]-sessid_<id>-hold<ttl>
```

Per-request rotation:

```text
customer-<pool>-country-<cc>[-state-<us_state>][-city-<city>]-rotate
```

Parameters:

- `<pool>`: `resi`, `mobile`, `dc`
- `<cc>`: ISO 3166-1 alpha-2 country code (`us`, `gb`, `de`, `nl`, `fr`, `in`, `jp`, `ca`) or `rand`
- `<us_state>` (optional, US): lowercase state name (`california`, `texas`, `new_york`, `florida`)
- `<city>` (optional): lowercase city name (`london`, `toronto`, `frankfurt`, `mumbai`, `tokyo`)
- `sessid_<id>`: 4-16 alphanumeric sticky session ID
- `hold<ttl>`: `10m`, `15m`, or `30m`

## Examples

### cURL

```bash
# Sticky US (California) Residential
curl -x http://customer-resi-country-us-state-california-sessid_demo1234-hold30m:YOUR_API_KEY@direct.afhamxproxies.xyz:14680 https://ipwho.is/

# Rotating Global Residential
curl -x http://customer-resi-country-rand-rotate:YOUR_API_KEY@direct.afhamxproxies.xyz:14680 https://api.ipify.org?format=json

# Sticky US Datacenter
curl -x http://customer-dc-country-us-sessid_dc01-hold30m:YOUR_API_KEY@direct.afhamxproxies.xyz:14680 https://ipwho.is/
```

### Python

```python
import requests

proxy = "http://customer-resi-country-gb-city-london-sessid_py01-hold15m:YOUR_API_KEY@direct.afhamxproxies.xyz:14680"
r = requests.get("https://ipwho.is/", proxies={"http": proxy, "https": proxy}, timeout=15)
print(r.json())
```

For sync/async clients, session rotation, and Playwright/Selenium helpers, see [afhamxproxies-sdk](https://github.com/AfhamDev/afhamxproxies-sdk).

### Node.js

```javascript
import { ProxyAgent } from "undici";

const dispatcher = new ProxyAgent(
  "http://customer-mobile-country-in-sessid_node01-hold30m:YOUR_API_KEY@direct.afhamxproxies.xyz:14680"
);
const res = await fetch("https://ipwho.is/", { dispatcher });
console.log(await res.json());
```

## Tools

- [afhamxproxies-sdk](https://github.com/AfhamDev/afhamxproxies-sdk) - Python (`AfhamXClient` / `AsyncAfhamXClient`) and Node.js SDK
- [afhamx-proxy-checker](https://github.com/AfhamDev/afhamx-proxy-checker) - Concurrent HTTP/HTTPS/SOCKS5 checker with TTFB percentiles and sticky-session verification
- [AfhamXProxyExtension](https://github.com/AfhamDev/AfhamXProxyExtension) - Chrome and Brave MV3 proxy switcher