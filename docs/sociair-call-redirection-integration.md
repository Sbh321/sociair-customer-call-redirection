# Sociair — Customer Lookup & Call Redirection

## Overview

Sociair is a CRM and call-center platform. If your business already runs an in-house CRM or customer management system, your team doesn't need to switch tools to look up or call a customer in Sociair.

Instead, you embed a single link — usually behind a button — directly on your own customer pages. When someone clicks it, Sociair opens on your tenant, finds the customer by their phone number, and then either **shows the customer's detail**, **starts a call**, or **does both**, depending on the link you use.

This works as long as a customer with that phone number **already exists** in your Sociair tenant.

---

## How it works

Every link points to one route on your tenant subdomain:

```
https://<your-tenant>.<base-domain>/smm/lead-by-mobile-encoded/<ENCODED_MOBILE>?<options>
```

| Part | Meaning | Example |
|------|---------|---------|
| `<your-tenant>` | Your Sociair subdomain | `bank` |
| `<base-domain>` | The Sociair domain your tenant is hosted on — `sociair.io` by default, but can differ for white-labeled or region-specific deployments | `sociair.io` |
| `<ENCODED_MOBILE>` | The customer's mobile number, **Base64-encoded** | `OTg0MzM0ODgxOA==` |
| `<options>` | Query parameters that control the behavior | `?action=call&detail=false` |

The mobile number is Base64-encoded so it can be passed cleanly inside a URL.

**Example:** mobile `9849123456` → Base64 `OTg0MzM0ODgxOA==`

So a full URL on the `bank` tenant looks like:

```
https://bank.sociair.io/smm/lead-by-mobile-encoded/OTg0MzM0ODgxOA==
```

---

## The three modes

The query parameters decide what Sociair does after it finds the customer.

### 1. Call from the home page (no detail page)

```
https://bank.sociair.io/smm/lead-by-mobile-encoded/OTg0MzM0ODgxOA==?action=call&detail=false
```

Stays on the Sociair home page and **immediately starts a call** to the customer. Best when your agents just want to dial without navigating away.

### 2. Open the detail page and call

```
https://bank.sociair.io/smm/lead-by-mobile-encoded/OTg0MzM0ODgxOA==?action=call
```

Opens the **customer detail page** and **starts a call** at the same time. Best when an agent needs the customer's context while on the call.

### 3. Just view the detail page

```
https://bank.sociair.io/smm/lead-by-mobile-encoded/OTg0MzM0ODgxOA==
```

Opens the **customer detail page only** — no call is placed. Best for a "View in Sociair" button.

| Mode | `action` | `detail` | Result |
|------|----------|----------|--------|
| 1 | `call` | `false` | Call from home page, no detail view |
| 2 | `call` | *(omitted)* | Open detail page **and** call |
| 3 | *(omitted)* | *(omitted)* | Open detail page only |

---

## Agent status requirement for calling

Placing a call (`action=call`) requires the agent (the person clicking the link) to be **online** in Sociair's call system. This is handled automatically: if the agent is currently offline, paused, or on a break, Sociair switches them to **Online** first, then proceeds with the call once the status change succeeds. There's nothing to configure — this always happens for both call modes (1 and 2).

If the agent is already online, nothing extra happens — the call proceeds as normal.

---

## Integration guide

Integrating is two steps: **(1) Base64-encode the mobile number**, then **(2) build the link / button**.

### Step 1 — Base64-encode the mobile number

Use whatever language powers your customer page. Below are the most common.

**JavaScript (browser)**
```javascript
const mobile = "9849123456";
const encoded = btoa(mobile); // "OTg0MzM0ODgxOA=="
```

**PHP**
```php
$mobile  = "9849123456";
$encoded = base64_encode($mobile); // "OTg0MzM0ODgxOA=="
```

**Python**
```python
import base64
mobile  = "9849123456"
encoded = base64.b64encode(mobile.encode()).decode()  # "OTg0MzM0ODgxOA=="
```

### Step 2 — Build the link / button

Replace `bank` with your own tenant subdomain. Replace `sociair.io` with your own base domain if you're on a white-labeled or region-specific deployment.

**Plain HTML button (just view detail)**
```html
<a href="https://bank.sociair.io/smm/lead-by-mobile-encoded/OTg0MzM0ODgxOA=="
   target="_blank" rel="noopener">
  View in Sociair
</a>
```

**Call from home page**
```html
<a href="https://bank.sociair.io/smm/lead-by-mobile-encoded/OTg0MzM0ODgxOA==?action=call&detail=false"
   target="_blank" rel="noopener">
  Call customer
</a>
```

**Open detail and call**
```html
<a href="https://bank.sociair.io/smm/lead-by-mobile-encoded/OTg0MzM0ODgxOA==?action=call"
   target="_blank" rel="noopener">
  Open & call
</a>
```

### Building the URL dynamically

When the number comes from your own database, build the URL on the fly:

**JavaScript**
```javascript
const TENANT      = "bank";
const BASE_DOMAIN = "sociair.io"; // change if you're on a white-labeled domain
const BASE        = `https://${TENANT}.${BASE_DOMAIN}/smm/lead-by-mobile-encoded`;

function sociairUrl(mobile, { call = false, detail = true } = {}) {
  const encoded = encodeURIComponent(btoa(mobile)); // URL-safe
  const params  = new URLSearchParams();
  if (call) params.set("action", "call");
  if (!detail) params.set("detail", "false");
  const qs = params.toString();
  return qs ? `${BASE}/${encoded}?${qs}` : `${BASE}/${encoded}`;
}

// Examples
sociairUrl("9849123456");                        // view detail only
sociairUrl("9849123456", { call: true });        // open detail + call (auto-online if offline)
sociairUrl("9849123456", { call: true, detail: false }); // call from home page (auto-online if offline)
```

**PHP**
```php
function sociairUrl($mobile, $call = false, $detail = true, $tenant = "bank", $baseDomain = "sociair.io") {
    $encoded = rawurlencode(base64_encode($mobile));
    $base    = "https://{$tenant}.{$baseDomain}/smm/lead-by-mobile-encoded/{$encoded}";

    $params = [];
    if ($call)   $params["action"] = "call";
    if (!$detail) $params["detail"] = "false";

    return $params ? $base . "?" . http_build_query($params) : $base;
}
```

---

## Requirements & notes

- **The customer must already exist** in your Sociair tenant for that phone number. If no match is found, Sociair cannot show a detail page or place a call.
- **Use the same number format stored in Sociair.** Encode the number exactly as it appears in your tenant (including or excluding country code, leading zeros, etc.) so the lookup matches.
- **An active Sociair session is required.** The person clicking the link should be logged into your tenant. If they aren't, Sociair will prompt them to log in first, then continue to the requested action.
- **URL-encode the Base64 value.** Base64 output can contain `+`, `/`, and `=`. To be safe across all browsers and servers, wrap the encoded value with `encodeURIComponent` / `rawurlencode` as shown above before placing it in the URL.
- **`target="_blank"`** opens Sociair in a new tab so your agents keep your own CRM open alongside it. Drop it if you prefer same-tab navigation.
- **Default behavior** (no query params) is always "view detail only" — calling never happens unless you add `action=call`.
- **Agent must be online to call.** Sociair handles this automatically: if the agent is offline, it switches them to Online before placing the call. See [Agent status requirement for calling](#agent-status-requirement-for-calling).

---

## Quick reference

```
Base URL:   https://<tenant>.<base-domain>/smm/lead-by-mobile-encoded/<base64-mobile>
            (base-domain defaults to sociair.io)

Mode 1  →  ?action=call&detail=false   Call from home page
Mode 2  →  ?action=call                Open detail + call
Mode 3  →  (no params)                 Open detail only

Modes 1 and 2 auto-switch the agent to Online first if they're currently offline.
```
