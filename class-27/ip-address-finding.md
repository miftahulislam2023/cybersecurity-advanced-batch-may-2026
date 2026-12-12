## Claude
```txt
    A Cloudflare-proxied domain resolves to Cloudflare's IP addresses, not the real server (the "origin"). The origin usually leaks some other way, though, and these are the standard places to look. Only use them on sites you own or have written permission to test.

    **Where the origin IP usually leaks**

    1. **Historical DNS records.** Many sites ran on their real IP before they moved behind Cloudflare. Services like SecurityTrails, ViewDNS.info (IP History), DNSDumpster and Whoisology keep old A records, and that old IP often still points to the same server.

    2. **Subdomains that aren't proxied.** Admins often proxy `www` and the root domain but leave others "DNS only" (grey cloud), such as `mail.`, `ftp.`, `cpanel.`, `dev.`, `staging.`, `direct.` and `origin.`. You can find subdomains through certificate transparency logs (crt.sh, Censys), or with tools like `subfinder` and `amass`.

    3. **Mail records.** If the site sends or receives email on the same server, the IP often shows up in its MX and SPF records:
    ```
    dig MX example.com
    dig TXT example.com   # look for ip4: in the SPF record
    ```

    4. **Email headers.** Get the site to email you (sign-up, password reset, newsletter) and read the raw headers. The `Received:` lines often show the origin server's IP.

    5. **Internet-wide scanners.** Censys, Shodan, FOFA and ZoomEye scan every IPv4 address directly. You can search them for:
    - the site's SSL certificate (by SHA-256 fingerprint or by the domain name in the cert)
    - its favicon hash (`http.favicon.hash:` on Shodan)
    - a unique page title or HTML string

    Any hit that isn't a Cloudflare IP is a candidate.

    6. **Requests the server makes outward.** Features that make the server fetch a URL you supply (WordPress XML-RPC pingbacks, webhooks, "import from URL", link previews, avatar fetchers) reveal its IP when you point them at a server you control.

    7. **Leaks in the application.** Check error pages, debug output, `phpinfo()`, response headers, JavaScript files, and exposed config or `.git` files for hardcoded IPs or internal hostnames.

    **How to confirm a candidate IP**

    Send a request straight to the candidate IP with the real hostname:
    ```
    curl -sk --resolve example.com:443:1.2.3.4 https://example.com -I
    ```
    If you get the same site back without Cloudflare headers like `cf-ray`, you've found the origin.

    **How defenders stop this** (useful for Adamas clients)

    - Firewall the origin so it only accepts traffic from Cloudflare's published IP ranges, or use Authenticated Origin Pulls (mTLS).
    - Better still, use Cloudflare Tunnel (`cloudflared`), which gives the origin no public inbound ports at all.
    - Change the server's IP after moving to Cloudflare, so historical DNS records point nowhere useful.
    - Proxy every subdomain, or host mail and other services on separate infrastructure.
    - Send email through a third-party provider instead of the web server.
    - Disable XML-RPC pingbacks, and route outbound fetches through a proxy.
```

## ChatGPT
```txt
    **You can find the IP that visitors connect to, but for a Cloudflare-proxied website, that is usually a Cloudflare IP.** The actual hosting server’s address is called the **origin IP**, and ordinary DNS lookups do not reveal it when proxying is enabled. [Cloudflare DNS docs](https://developers.cloudflare.com/dns/proxy-status/?utm_source=chatgpt.com)

    ## 1. Find the website’s publicly visible IP

    Use `nslookup` in your terminal or Command Prompt:

    ```bash
    nslookup example.com
    ```

    Or, on macOS/Linux with `dig` installed:

    ```bash
    # IPv4 addresses
    dig +short example.com A

    # IPv6 addresses
    dig +short example.com AAAA
    ```

    Replace `example.com` with the exact hostname you want to check, such as `www.example.com`.

    **For a proxied hostname, the returned addresses belong to Cloudflare’s network.** Cloudflare addresses can be shared by many websites, so you cannot translate one Cloudflare IP into one specific origin IP. For the same reason, using `ping` or `traceroute` against that hostname does not reveal the connection from Cloudflare to the origin. [Cloudflare Fundamentals docs](https://developers.cloudflare.com/fundamentals/concepts/cloudflare-ip-addresses/?ref=arabroot.io\&utm_source=chatgpt.com)

    ## 2. If you own or manage the website

    The most reliable method is to inspect its configuration:

    1. Open the **Cloudflare dashboard** and select your domain.
    2. Go to **DNS → Records**.
    3. Find the record for the hostname.
    4. For a typical **A** or **AAAA** record, inspect its **Content** value—the configured origin IPv4 or IPv6 address. You can read this while keeping proxying enabled. [Cloudflare DNS docs](https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-dns-records/?utm_source=chatgpt.com)

    For example, a configuration might look like this:

    | Record | Name          | Content        | Proxy status |
    | ------ | ------------- | -------------- | ------------ |
    | A      | `example.com` | `203.0.113.10` | Proxied      |

    Here, `203.0.113.10` represents the configured origin address, while public DNS queries return Cloudflare addresses. **This is an illustrative example; that IP is reserved for documentation.** [Cloudflare DNS docs](https://developers.cloudflare.com/dns/proxy-status/?utm_source=chatgpt.com)

    If the setup uses a **CNAME**, a load balancer, or a hosting platform, check that service’s configuration or hosting dashboard for the actual endpoint. Cloudflare also directs site owners to their hosting provider when they are unsure which origin IP to use. [Cloudflare DNS docs](https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-dns-records/?utm_source=chatgpt.com)

    ## 3. If you do not manage the website

    **There is no guaranteed public command that reveals its current origin IP.** However, public information sometimes contains clues:

    | Possible clue                              | What it can tell you                                        | Limitation                                 |
    | ------------------------------------------ | ----------------------------------------------------------- | ------------------------------------------ |
    | **Historical DNS records**                 | An address published before Cloudflare proxying was enabled | The site may have moved or changed its IP  |
    | **DNS-only records for related hostnames** | An address exposed by an unproxied service                  | That service may run on a different server |

    Cloudflare explicitly documents historical DNS and unproxied records as possible sources of origin-IP exposure. These give you **candidate addresses**, so an address appearing in those records is not proof that it currently hosts the website. [Cloudflare Learning Paths](https://developers.cloudflare.com/learning-paths/prevent-ddos-attacks/advanced/protect-origin-ip/?utm_source=chatgpt.com)

    There may also be **no public origin IP to discover**: Cloudflare Tunnel can connect to a server inside a private network without that server having a publicly routable address. [Cloudflare Docs](https://developers.cloudflare.com/tunnel/concepts/?utm_source=chatgpt.com)

    One distinction to remember: **using Cloudflare nameservers does not automatically mean a website is proxied.** A record configured as **DNS only** publishes its destination normally. [Cloudflare DNS docs](https://developers.cloudflare.com/dns/proxy-status/?utm_source=chatgpt.com)

    **Are you trying to find the origin IP of your own website, or check another website’s public IP?**
```

## Gemini
When a domain is proxied through Cloudflare, standard DNS lookups (`ping`, `dig`, `nslookup`) return Cloudflare's Anycast edge IP rather than the actual server. Finding the origin IP relies on locating historical records, unproxied services, or internet-wide scan matches that expose the server directly.

### 1. Check Historical DNS Records

If the domain existed before moving behind Cloudflare, its old `A` record often still points to the current origin server.

* **SecurityTrails:** Search the domain and open the **Historical Data** tab to view previous `A` records.
* **ViewDNS.info:** Use the **IP History** tool to check past IP assignments.
* **DNSDumpster / Completedns:** Cross-check historical snapshots for older hosting IPs.

### 2. Enumerate Unproxied Subdomains

Site administrators frequently proxy the root domain and `www`, while leaving utility subdomains set to "DNS Only" (unproxied) on the same server or subnet. Common targets include `mail`, `cpanel`, `ftp`, `direct`, `dev`, `staging`, `api`, `vpn`, and `ssh`.

* Query Certificate Transparency logs at **crt.sh** (`%.example.com`) or run a subdomain enumerator like `subfinder`:
```bash
subfinder -d example.com -silent | dnsx -a -resp

```


* Compare the resolved IPs against Cloudflare's public IP ranges (`[https://www.cloudflare.com/ips-v4](https://www.cloudflare.com/ips-v4)`). Any IP outside those ranges is a candidate origin server.

### 3. Inspect Email Headers and SPF Records

If the server sends email directly rather than through a third-party provider (like Google Workspace or Mailgun), outgoing mail often leaks the origin IP.

* **SPF Records:** Query the domain's `TXT` records to look for hardcoded `ip4:` directives:
```bash
dig +short TXT example.com

```


* **MX Records:** Check if mail is handled directly by a subdomain pointing to the same host:
```bash
dig +short MX example.com

```


* **Outgoing Email Headers:** Trigger an automated email from the site (account signup, password reset, or newsletter) and inspect the raw source (`Show Original` / `View Source`). Look for the earliest `Received: from` header or `client-ip=` in the `Authentication-Results` header.

### 4. Search Internet-Wide Scan Databases (SSL & Fingerprints)

Crawlers like Shodan, Censys, and FOFA continuously scan IPv4 space and index SSL certificates and HTTP responses. Even if a server sits behind Cloudflare, it often still answers directly on port 443 with a certificate containing the domain name.

* **Censys:** Search by TLS certificate subject:
```text
services.tls.certificates.leaf_data.subject.common_name: "example.com"

```


* **Shodan (SSL certificate):**
```text
ssl.cert.subject.cn:"example.com"

```


* **Shodan (Favicon hash):** Download the site's `/favicon.ico`, calculate its MurmurHash3 value, and search:
```text
http.favicon.hash:<HASH_VALUE>

```


* **Shodan (HTML title or unique headers):**
```text
http.title:"Exact Page Title Here"

```



### 5. Trigger Outbound Requests (Webhooks & Fetchers)

If the application includes features where the server initiates an outbound HTTP request—such as importing a profile image from a URL, configuring a webhook, or WordPress XML-RPC pingbacks—point that feature to a server or listener you control (such as Interactsh or a simple web server on a VPS). The incoming request in your access log will show the origin server's IP address.

---

### Verifying a Candidate Origin IP

Once you identify a potential IP, verify that it actually serves the website by sending an HTTPS request directly to that IP while passing the target domain in the SNI and `Host` header:

```bash
curl -i --resolve example.com:443:<CANDIDATE_IP> https://example.com

```

If the server responds directly with the site's HTML and does not include Cloudflare headers (such as `server: cloudflare` or `cf-ray`), the origin IP is confirmed. If the server uses a self-signed certificate on the origin, add the `-k` flag to bypass certificate verification.

### When the Origin IP Cannot Be Found

None of these techniques will work if the site is properly hardened: using **Cloudflare Tunnel** (`cloudflared`) so the origin has no public listening ports, rotating to a fresh IP after enabling Cloudflare, routing all mail through external services, and configuring the origin firewall to drop all traffic that does not originate from Cloudflare's IP ranges.