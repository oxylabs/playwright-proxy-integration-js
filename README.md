# Oxylabs' Proxy Integration with Playwright 

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=JavaScript&color=brightgreen" />](https://github.com/topics/javascript) [<img src="https://img.shields.io/static/v1?label=&message=Web%20Scraping&color=important" />](https://github.com/topics/web-scraping) [<img src="https://img.shields.io/static/v1?label=&message=Rotating%20Proxies&color=blueviolet" />](https://github.com/topics/rotating-proxies)
- [What is a Playwright proxy integration?](#what-is-a-playwright-proxy-integration)
- [Requirements](#requirements)
- [Integrating Datacenter Proxies](#integrating-datacenter-proxies)
- [Integrating Residential Proxies](#integrating-residential-proxies)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)
## What is a Playwright proxy integration?

Playwright launches and controls real browsers from Node.js. A proxy integration is the small
amount of configuration that makes those browsers send their traffic through a proxy server rather
than straight out of your machine.

Playwright makes this unusually tidy. Rather than juggling command-line switches and a credentials
dialog, you pass a `proxy` object — `server`, `username`, `password` — to `chromium.launch()` or to
a browser context, and every request from that browser goes through it. This guide does that with
both Oxylabs [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877) and [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877), including picking a
random proxy per run and targeting a specific country.

## Requirements

### Playwright
```bash
npm install playwright
```

## Integrating Datacenter Proxies 

### Getting a List of Proxies

Open the following URL in the browser and enter your credentials. You will see a list of proxies in plain text:

```
https://proxy.oxylabs.io/all
```

### Using Proxies

If you wish to select any of the provided proxies, you need to save the proxy IP, along with the port, in a variable.

To use all these proxies, first, save these proxies as an array in your code:

```javascript
let proxies = [
    '127.0.0.1:60000',
    '127.0.0.2:60000',
    '127.0.0.3:60000',
    '127.0.0.4:60000'
  ]
```

To select one of the proxies randomly, use the following line of code:

```JavaScript
var proxy = proxies[Math.floor(Math.random() * proxies.length)];
```

Create a variable called `launchOptions` and assign the proxy information to it.

Don't forget to replace `USERNAME` and `PASSWORD` with your proxy user credentials.

```javascript
const launchOptions = {
        proxy: {
            server: proxy,
            username: 'USERNAME',
            password: 'PASSWORD'
        }
    };
```

After creating the `launchOptions` variable, create a `playwright` instance and launch the browser.

```javascript
const browser = await chromium.launch(launchOptions);
```

For the complete code sample, see [this file](datacenter_random.js).


## Integrating Residential Proxies

### Random Proxy Using the Proxy API
Proxy information can be supplied as a parameter to the `launch` method of `playwright` instance. 

Alternatively, create a variable called `launchOptions` and assign the proxy information to it.

Don't forget to replace `USERNAME` and `PASSWORD` with your proxy user credentials.

```javascript
const launchOptions = {
        proxy: {
            server: 'pr.oxylabs.io:7777',
            username: 'USERNAME',
            password: 'PASSWORD'
        },
        headless: false
    };
```

The additional benefit of using lauchOptions variable is that other information such as `headless` can be supplied to the `launch` method.:

After creating the `launchOptions` variable, create a `playwright` instance and launch the browser.

```javascript
const browser = await chromium.launch(launchOptions);
```

For the complete code sample, see [this file](residential_random.js).

### Country Specific Proxies

If you wish to use country-specific proxies, all you need to do is change the proxy server.

For example, if you wish to use the proxy for the United States, you can use the following code:

```javascript
const launchOptions = {
        proxy: {
            server: 'us-pr.oxylabs.io:10001',
            username: 'USERNAME',
            password: 'PASSWORD'
        },
        headless: false
    };

```

In this example, us-pr.oxylabs.io:10000 is the country specific entry point for the United States.

Another example is `gb-pr.oxylabs.io:20000`, which is the country specific entry point for United Kingdom.

For a complete list of all entry points, see [Country Specific Entry Nodes](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings/select-country?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877).

### Multiple Country Selection

To cover several markets with one launch configuration, keep the rotating server and list up to 20 ISO 3166-1 alpha-2 country codes in the `cc` parameter of the username:

```javascript
const launchOptions = {
        proxy: {
            server: 'pr.oxylabs.io:7777',
            username: 'customer-USERNAME-cc-DE,FR,GB,US,LT',
            password: 'PASSWORD'
        },
        headless: false
    };
```

Exit nodes are spread across the listed countries in proportion to the pool available in each. City, state, ZIP and ASN targeting do not apply alongside a country list. The feature covers Residential and Mobile Proxies — see the [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877).

## Practical use cases

| Use case | What it covers |
| --- | --- |
| Datacenter proxies | A proxy from the list passed to `chromium.launch()` with its credentials |
| Residential proxies | The rotating entry node used instead of a fixed address |
| Random selection | A proxy picked per run, so consecutive runs do not reuse one address |
| Country targeting | A country-specific entry node, for results as they appear in that market |
| Authentication | Username and password supplied in the `proxy` object rather than in the URL |
| Verification | A request that prints the exit IP, confirming traffic really leaves through the proxy |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Does Playwright support proxies that need a username and password?

Yes. Put them in the `proxy` object as `username` and `password` rather than embedding them in the server URL — Chromium will not accept credentials passed that way, which is the usual cause of a silent failure.

### Can I use a different proxy for each page?

Set the proxy on a browser context rather than on the browser: each `browser.newContext({proxy})` gets its own exit address, and contexts are cheap compared with launching a second browser.

### How do I choose the country a request comes from?

Use a country-specific entry node, or add the country to the proxy username. The [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings/select-country?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877) lists the available formats and country codes.

### Should I use datacenter or residential proxies with Playwright?

Datacenter proxies are faster and cheaper per request, which suits high-volume collection from targets that do not scrutinise the IP. Residential proxies come from real devices and are the better fit for consumer-facing sites and for location-sensitive results. Both are configured identically here — only the endpoint and credentials change.

### How can I confirm the proxy is actually being used?

Load `https://ip.oxylabs.io/location` in the automated browser and read what comes back. If the IP is the proxy's rather than your own, the integration is working; this is the check used at the end of each section.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877), and the [proxies documentation](https://developers.oxylabs.io/products/proxies?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877)
- [Proxy integration guides](https://github.com/oxylabs/proxy-integrations) — the same setup for Selenium, Puppeteer, Scrapy, cURL and more
- [Pricing](https://oxylabs.io/pricing/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=playwright-proxy-integration-js&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
