# packetstream proxies: $1/GB Pricing, Plans, Performance Trade-Offs, and Whether They’re Worth Buying

PacketStream sells one main thing: residential proxy bandwidth at **$1 per GB**, with no subscription and no expiration date on purchased balance. The catch is the **$50 minimum purchase**, which means you are buying 50 GB upfront rather than starting with a $5 top-up. The proxies come from real household connections running PacketStream’s app, and you can rotate exits or keep one sticky session going.

They are a strong fit for price monitoring, public web data collection, localized search tracking, ad verification, and other jobs where retries are acceptable. They are a weaker fit for accounts that require long-lived, stable identities, or for scraping targets that aggressively flag lower-quality residential IPs.

If you already know $1/GB and a $50 minimum work for your budget, you can [👉 buy PacketStream residential proxy bandwidth and start testing on your own workload](https://packetstream.io/?psr=6pqcnxw8g3).

**Disclosure:** links to PacketStream in this article are affiliate links. I earn a commission if you buy through them, at no extra cost to you. That is also why I would rather you buy the smallest amount appropriate to your test than lock yourself into traffic you cannot use.

## PacketStream plans and current official pricing

All prices below are in USD. Search, Fetch, and proxy traffic draw from the same account balance, which is useful if you are not sure which API will handle a particular target best.

| Plan and key differences | Price and billing terms | Purchase |
| --- | --- | --- |
| **Residential proxies — rotating or sticky.** Household IP exits; country-level targeting; automatic rotation or session ID. Rotating and sticky modes cost the same. | **$1.00/GB**, metered at the gateway. **$50 minimum purchase = 50 GB.** Pay as you go, no subscription, purchased balance does not expire. | [ Buy residential proxies](https://packetstream.io/?psr=6pqcnxw8g3) |
| **Search API.** Returns live search results as JSON or Markdown. Useful when maintaining a browser against a search engine is costing more than API calls. | **$0.0025 per successful call** — equivalent to **$2.50 per 1,000 successful searches**. Failed searches are not billed. Uses the same balance. | [ Use your PacketStream balance for the Search API](https://packetstream.io/?psr=6pqcnxw8g3) |
| **Fetch API.** Returns a public web page as Markdown instead of making you operate a full scraping stack for simple page retrieval. | **$0.0025 per successful call**. Uses the same balance as proxy bandwidth and Search. | [ Test the Fetch API with your PacketStream balance](https://packetstream.io/?psr=6pqcnxw8g3) |
| **White-label Reseller API.** PacketStream runs the network invisibly while you sell under your own brand. Includes API-based provisioning, balance management, usage management, and sub-user handling. You set the retail price and keep the customer relationship. | From **$1.00/GB**, with a **$500 minimum purchase**. Requires approval. | [ Apply for PacketStream’s white-label Reseller API](https://packetstream.io/?psr=6pqcnxw8g3) |

There is also a separate bandwidth-sharing program for people supplying household connections, not a proxy plan for buyers. Packeters earn **$0.10 per GB** of traffic carried through their connection, before cashout fees, with PayPal payouts. It is a different side of the marketplace; do not confuse the $0.10 supply rate with what customers pay for proxy bandwidth.

## What you actually get for $1/GB

The proxy product is residential-only. PacketStream does **not** currently sell datacenter, static ISP, or mobile proxy plans. Its inventory comes from people who installed the PacketStream app and chose to share their connection, while PacketStream pays them for the traffic carried over it.

That architecture explains both sides of the product.

Compared with datacenter proxies, residential exits are ordinary consumer ISP connections rather than published server ranges. A target site cannot always dismiss the entire provider with one IP-range rule. PacketStream’s official position is that this is precisely where residential proxies earn their higher price relative to cheap datacenter bandwidth.

Compared with larger premium residential networks, PacketStream competes on price and billing simplicity rather than on having the biggest possible inventory or the most location controls. Its standard interface is straightforward:

- One gateway: `proxy.packetstream.io`
- Recommended encrypted HTTPS proxy on port **31111**
- Legacy HTTP on port **31112**
- SOCKS5 on port **31113**; `socks5h://` is the appropriate form when you want remote DNS resolution
- Username plus authentication key
- No SDK required and no proxy list to maintain
- Works with existing HTTP clients, headless browsers, and scraping tools

The gateway picks an available exit for a new connection. That removes much of the operational work involved in maintaining a rotating list of endpoints, although it does not remove the need to handle retries, timeouts, CAPTCHAs, and target-site errors in your application.

## Country targeting is strict, with one detail worth understanding

PacketStream targets at the **country level**, not the city level. You append a country directive such as `_country-US` to your auth key, using an ISO two-letter code.

If PacketStream recognizes the country but has no exit available there, the request fails rather than quietly rerouting you through another country. That behavior matters for research and ad-verification jobs: a location error is much safer than receiving plausible-looking data from the wrong place.

A third-party specification check also notes a distinction between a recognized country with unavailable inventory and an unrecognized country code: the former fails, while the latter may be ignored and traffic can exit from any country. Validate your exact auth-key syntax and check the returned location rather than assuming every malformed parameter produces an error.

There is no documented city targeting to fall back on. If you need exits in a particular city rather than merely a country, PacketStream is not the right fit.

## Rotating and sticky sessions are not the same as static residential IPs

For rotation, a new proxy connection gets an available residential exit selected by the gateway.

For a sticky session, you add a session ID and keep using that exit. PacketStream states that the session remains tied to that household as long as you open a successful new connection at least once every **60 minutes**. The 60-minute figure is an idle-time limit, not a guarantee that the session will live for 60 minutes.

The household is still a real person’s connection. If it goes offline, new connections through that sticky session fail instead of being silently moved to a different IP. This is an important reliability boundary: **sticky does not mean static**.

That behavior suits short checkout flows, paginated browsing, logins where continuity helps, and other tasks lasting a handful of requests. It is poorly suited to workflows that must preserve one identity for hours or days. For those, you should look at a provider explicitly offering static residential or ISP assignments, and still confirm its own replacement and offline policies.

## Performance and success rates: the part price pages do not tell you

Residential proxy performance depends on the household handling your request. Bandwidth, latency, connection stability, and the IP’s prior reputation can all vary from one exit to another.

An independent review published in May 2026 reported the following results in its own tests; these are not guaranteed benchmarks and are not my personal measurements:

- Median latency of **320 ms** to a US target through US peers
- **P95 latency of 880 ms**
- Roughly **80–200 ms** of additional peer-routing latency compared with a datacenter exit
- About **84% success on Google**, with a CAPTCHA on roughly one in six requests at default rotation
- Account-creation outcomes that varied sharply by platform: in that test, 38 of 50 Reddit accounts were still alive after 24 hours, 22 of 50 X accounts succeeded, and 45 of 50 Pinterest accounts succeeded

Treat those figures as evidence of workload dependence, not as a universal score. A Pinterest result tells you very little about Google, and neither predicts success on a heavily defended retail site. The review also observed substantial North American and European concentration in the pool and inconsistent peer quality. Individual peers have bandwidth ceilings, which can make large downloads or throughput-heavy jobs frustrating even when small page requests work well.

PacketStream itself is more restrained: its site says target websites still control access and may block residential traffic. That statement is worth taking seriously. A residential IP is an input to access, not permission to bypass a website’s rules.

## The real cost is cost per usable result, not $1/GB

The headline price is easy to calculate. The $50 minimum buys **50 GB**, $100 buys **100 GB**, and so on, with no recurring subscription. The harder question is how much bandwidth produces an accepted response rather than a retry, timeout, CAPTCHA page, or block page.

A simple way to model it is:

**Effective cost per usable GB = $1.00 ÷ usable-output yield**

If 80% of your bandwidth produces data you can actually use, your effective cost is **$1.25 per usable GB**. At a 50% yield, it is **$2.00 per usable GB**. Those numbers still look competitive on bandwidth price, but a high retry rate also consumes engineering time and slows the job.

For a concrete budget example, suppose your initial estimate says a job needs 30 GB of clean responses. Do not immediately assume 30 GB of purchased traffic will suffice. Run a representative sample, record gateway-metered consumption, and count only outputs that pass your validation checks. Then extrapolate from measured yield.

Also remember that billing is **metered at the gateway**. Your internal estimate based only on final saved HTML or JSON may not match the amount PacketStream counts. Images, scripts, repeated responses, redirects, and failed attempts can all matter depending on what your client requests.

If you only need occasional search results or pages in Markdown, compare the API price against your proxy bandwidth consumption. One successful Search or Fetch call costs **$0.0025**, or **$2.50 per 1,000 successful calls**. At that unit price, 10,000 successful calls cost **$25** in nominal usage — although the proxy product’s $50 minimum still governs how much you initially purchase if you are buying proxy bandwidth.

## Who should buy PacketStream, and who should not

### It makes sense when…

- Your workload is **ecommerce price or availability monitoring** and you can retry failed requests.
- You collect **public web data** where country-level location is sufficient.
- You run **localized search tracking, ad verification, brand monitoring, or content-localization QA**.
- You want to test residential proxy economics without a monthly subscription.
- Your usage is irregular. Non-expiring balance means a quiet month does not wipe out unused credit.
- You need occasional long sessions only, with the understanding that a sticky exit is still a household peer and can disappear.

For budget-conscious teams with tolerant workloads, this is the strongest argument for PacketStream: you are not paying a monthly platform fee just to keep access alive. If you buy 50 GB and use it over several billing cycles, the credit remains available.

### Another provider is the better choice when…

- You need **mobile IPs, datacenter IPs, or static ISP IPs** from the same vendor.
- You require **city-level targeting**.
- Your workflow needs a sticky identity that survives beyond the availability of one household connection.
- You cannot tolerate retries or variable response times.
- You are automating high-value accounts on platforms with aggressive device and IP fingerprinting.
- You need enterprise-scale pool breadth or locations where PacketStream has little inventory. Larger residential competitors such as Bright Data, SOAX, and IPRoyal are worth evaluating for inventory depth and targeting breadth, even though their pricing models and minimum commitments differ.

On pure price, PacketStream has a compelling offer. On consistency, no provider’s $1/GB label removes the need to test your exact target.

## Trial credits, refunds, and the $5 claim you may see elsewhere

PacketStream’s current official minimum purchase is **$50**. Some third-party reviews still claim that $5 buys about 5 GB. Do not budget around that claim: it conflicts with the official $50 minimum.

Official trial credits do exist as a request process, but they are not an automatic free tier. You submit PacketStream’s trial request form or contact support with your use case. Support reviews the request, and both approval and credit amount are discretionary.

For a purchase, PacketStream advertises **24 hours to request a refund of your remaining balance**. Read that narrowly and practically: it is a short window to request the remainder back, not an unconditional long-term money-back guarantee. Check the current terms during checkout, save a copy for your records, and run your validation quickly after funding.

Support can be reached at **help@packetstream.io**. PacketStream says its team monitors that address around the clock, while explicitly noting that response times can vary.

## A sensible way to test without wasting the $50

Use a small, representative job rather than your easiest demo page. A gateway will often look good against a cooperative endpoint and disappoint against the site you actually care about.

1. **Define success before running.** A 200 status code alone is not enough. Validate expected page content, product prices, result localization, or whatever output your pipeline needs.
2. **Test both rotation and sticky sessions.** Rotation suits independent requests; sticky sessions are for workflows that genuinely benefit from continuity.
3. **Log latency and retries together.** A low average latency can hide a long tail. Track median and high-percentile response times, plus how often attempts have to be repeated.
4. **Test your actual countries.** An unavailable country exit fails by design. Measure whether those failures are occasional or frequent enough to disrupt your schedule.
5. **Keep session expectations realistic.** A sticky session is not a backup for an offline peer.
6. **Calculate cost from accepted outputs.** Include retries, discarded responses, and engineering overhead before comparing the result with a more expensive provider.
7. **Check refund and balance terms immediately.** Do the evaluation early enough to use the stated 24-hour remaining-balance refund window if the product clearly does not fit.

When you are ready to run that test, [👉 create a PacketStream account and fund residential proxy traffic](https://packetstream.io/?psr=6pqcnxw8g3). You only need a proxy URL and your existing client; there is no required SDK or sales call.

## Bottom line

PacketStream is easy to recommend conditionally. The official terms are unusually clean: **$1.00/GB, $50 minimum, no subscription, non-expiring purchased balance**, identical pricing for rotating and sticky modes, and strict failure rather than silent country substitution when a recognized target country has no available exit. Search and Fetch at **$0.0025 per successful call** give you another way to use the same balance when raw proxy scraping becomes inefficient.

The compromises are equally clear. There is no mobile or datacenter inventory, no city targeting, sticky sessions depend on one household staying online, and independent testing points to variable IP quality, elevated latency, and imperfect success on difficult targets.

Buy it if your workload tolerates retries and you care more about low bandwidth cost than maximum control. Skip it if identity stability, city precision, or highly consistent success is the core requirement. The $50 entry point is large enough that a disciplined test matters — but if the test works, non-expiring balance and the absence of a monthly fee make the economics difficult to dismiss.
