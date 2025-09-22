# GPPcrawler
A tool to crawl a list of URLs to identify if the pixels etc on the pages have implemented Global Privacy Protocol as part of page loading.

#Installation
python -m venv .venv
. .venv/bin/activate  # Windows: .venv\Scripts\activate (you may have to jiggle around getting this to work on Windows in your specific Shell)
pip install playwright pandas urllib3
playwright install chromium

#put your input URLs in a urls.txt file 
https://www.example.com

#Run:
python gpp_crawler.py -i urls.txt -o gpp_results.csv

#Notes
has_gpp_api = True and gpp_api_get_data = True
Strongest signal: GPP is implemented, the page exposed __gpp and returned data.

network_requests_with_gpp > 0
Signals that ad/analytics calls are carrying the GPP string downstream.

has_locator_iframe = True
Typical of a properly installed GPP API shim (similar to TCF locator).

cmp_hints
Best-effort CMP detection (helpful for triage, not authoritative).

#Caveats
Many sites load consent late. If you see false negatives, bump --wait-after-load to 4–5 seconds or use --headful to watch it.

Some CMPs gate the API until user interaction (e.g., accept/deny). This script takes a “passive observe” approach to avoid consent spoofing. If you do have a lawful basis to test post-consent, you can extend the script to click consent buttons by role/label.

Mobile/geo/AB tests can change behavior; consider running from a US IP when assessing US GPP strings.

This detects client-side signals. Some integrations also pass GPP server-to-server, which won’t appear in the browser.

#VPN
Obviously you'll need to run a VPN to get results based on California, Washington etc locales. There are clever things you can do with proxies, or just run a general VPN client on your machine and run it all in real-time.

#Results
I got a lot of results where gpp is showing as false, but there are gpp cookies present. Here's the explanation:
1. Why the API Checks Are All FALSE

has_gpp_api = FALSE → No window.__gpp function exposed to JavaScript.

has_locator_iframe = FALSE → No __gppLocator iframe shim present.

gpp_api_get_data = FALSE → Nothing to call.

This means that from the perspective of a browser script (like your Playwright probe), the publisher isn’t offering a JavaScript-level GPP API for other ad tech on the page to query.

2. Why Cookies Still Show GPP Values

Even without a public API, the CMP can:

Drop cookies or localStorage keys that carry GPP or US Privacy values.

Pass those values server-to-server (e.g. directly from CMP → SSP → DSP).

The cookie names you’re seeing are highly revealing:

OTGPPConsent → OneTrust’s storage key for GPP data.

gpp, gpp-string, gpp_sid → Variants of the actual IAB GPP string (and section IDs).

usprivacy → Legacy CCPA/“US Privacy String” storage, often still set in parallel.

So the CMP is clearly generating and persisting a GPP signal — just not surfacing it via the IAB API shim.

3. Why This Happens

There are a few reasons publishers/CMPs do this:

Performance & simplicity: Some implementations only write GPP to cookies for downstream ad tags to read, skipping the JS API layer.

Server-side focus: If the publisher routes consent data directly to their SSP/ad server, they may not need a browser-facing API.

Partial rollout: The CMP is configured to emit GPP signals, but not fully integrated with the IAB __gpp API.

Geo rules: Sometimes the API is exposed only in certain jurisdictions or states (so from California IP, you should be more likely to see it, but not guaranteed).

4. How to Interpret It

Presence of cookies like OTGPPConsent = ✅ GPP is being generated and stored.

Absence of __gpp API = ❌ The publisher hasn’t (yet) made it available in-browser for third-party JS.

So these sites are using GPP in some form, but not exposing the API endpoint your crawler is probing. From a compliance perspective, they’re sending the signals downstream — but from a measurement perspective, your current crawler logic undercounts them.
