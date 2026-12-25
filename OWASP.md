# OWASP: frontend and backend risks

What can go wrong in a web app, and how to prevent it, with code. The examples use a small **shop**: a React frontend and the NestJS API from the [nestjs-course](https://github.com/elias2089/nestjs-course) repo. File paths like `src/orders/orders.service.ts` belong to that repo.

- More frontend theory (in Spanish) → [FRONTEND-SENIOR, section 10](FRONTEND-SENIOR.md#10-seguridad-en-frontend)
- More backend theory → [BACKEND_THINKING, section 13](https://github.com/elias2089/nestjs-course/blob/main/BACKEND_THINKING.md#13-owasp-api-security-top-10)
- How login and tokens work → [BACKEND_THINKING, section 14](https://github.com/elias2089/nestjs-course/blob/main/BACKEND_THINKING.md#14-how-authentication-and-authorization-work)

**Status in nestjs-course** (December 2026): ✅ done · 🟡 partly done · ➕ not done yet

## Contents

1. [The main rule](#1-the-main-rule)
2. [Frontend risks](#2-frontend-risks)
3. [Backend risks (API Top 10)](#3-backend-risks-api-top-10)
4. [OWASP Top 10:2025 map](#4-owasp-top-102025-map)
5. [Checklist](#5-checklist)

---

## 1. The main rule

**The frontend reduces risk. The backend enforces security.**

The user controls the browser. Anyone can skip your React app and call the API with `curl`, so a check that exists only in React protects nothing.

| Check | In React | In the API |
| --- | --- | --- |
| Validate a form | For a fast, friendly error | **Required** |
| Hide an admin button | For a clean UI | **Required**: check the role |
| Show only my orders | Not a protection | **Required**: filter by owner |

OWASP publishes several lists. This file uses two: the **API Security Top 10 (2023)** for the backend, and the general **Top 10 (2025)** for the whole app. Section 2 collects the most common browser risks. The numbers F1–F8 are ours, not OWASP's.

---

## 2. Frontend risks

| # | Risk | Main defense |
| --- | --- | --- |
| F1 | Cross-site scripting (XSS) | Let React escape text; sanitize HTML; CSP |
| F2 | Cross-site request forgery (CSRF) | `SameSite` cookies + `Origin` check, or bearer tokens |
| F3 | Stolen tokens | Never in `localStorage` |
| F4 | Security only in the UI | Check again in the API |
| F5 | Secrets in the bundle | Secrets stay on the server |
| F6 | Clickjacking | CSP `frame-ancestors` |
| F7 | Open redirect | Allowlist of paths |
| F8 | Vulnerable packages | Lockfile, audits, updates |

### F1. Cross-site scripting (XSS)

**The risk:** An attacker's JavaScript runs inside your page. It can do everything the user can do.

**In the shop:** A product review contains `<img src=x onerror="stealData()">`. Every visitor who opens the product runs that code.

```tsx
// ❌ The browser runs the attacker's code
<div dangerouslySetInnerHTML={{ __html: review.text }} />

// ✅ React escapes the text: the tag is shown, not executed
<div>{review.text}</div>
```

If you really need HTML (a rich text editor), sanitize it first:

```tsx
import DOMPurify from 'dompurify';

<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(review.html) }} />
```

Links from users are dangerous too, because `javascript:alert(1)` is a valid URL:

```tsx
function isSafeUrl(value: string): boolean {
  try {
    return ['https:', 'http:'].includes(new URL(value).protocol);
  } catch {
    return false;
  }
}

{isSafeUrl(user.website) && <a href={user.website}>Website</a>}
```

**Second layer: a Content Security Policy.** It is a header on the **HTML page**, so the server or CDN that serves React must send it. Helmet in the API protects only the API's own responses.

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; connect-src 'self' https://api.shop.com; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

### F2. Cross-site request forgery (CSRF)

**The risk:** The browser sends cookies automatically. Another website can use that to make a request in the user's name.

**In the shop:** If the API used a session cookie, `evil.com` could submit a hidden form to `POST /v1/orders/7/pay`.

**The shop API is not exposed to this**, because it uses bearer tokens. The browser never adds an `Authorization: Bearer` header by itself; our code does:

```ts
await fetch(`${API}/orders/7/pay`, {
  method: 'POST',
  headers: { Authorization: `Bearer ${accessToken}` },
});
```

With cookies, you need protection:

```ts
// 1. The cookie is not sent with POST requests from other sites
res.cookie('session', token, {
  httpOnly: true, // JavaScript can't read it
  secure: true, // only over HTTPS
  sameSite: 'lax',
});

// 2. Reject changes that come from an unknown origin
const SAFE_METHODS = ['GET', 'HEAD', 'OPTIONS'];

app.use((req: Request, res: Response, next: NextFunction) => {
  const origin = req.headers.origin;
  const allowed = origin !== undefined && allowedOrigins.includes(origin);
  if (SAFE_METHODS.includes(req.method) || allowed) return next();
  res.status(403).json({ message: 'Origin not allowed' });
});
```

The second check also rejects clients without an `Origin` header, such as `curl` or a mobile app. Use it only for routes that authenticate with cookies.

> ⚠️ **CORS is not a CSRF defense.** It stops another site from **reading** the response, but a simple form request still reaches the API. Also, `GET` must never change data.

### F3. Stolen tokens

**The risk:** Any script in the page can read `localStorage`. One XSS bug, and the attacker has the token.

```ts
// ❌ Every script in the page can read it
localStorage.setItem('token', accessToken);

// ✅ In memory: harder to steal, and gone after a reload
let accessToken: string | null = null;

export const setAccessToken = (token: string | null) => {
  accessToken = token;
};
export const getAccessToken = () => accessToken;
```

To stay logged in after a reload, keep a **refresh token** in an `HttpOnly` cookie, and use it to get a new access token:

```http
Set-Cookie: refresh=...; HttpOnly; Secure; SameSite=Strict; Path=/v1/auth
```

**In nestjs-course:** 🟡 Access tokens live for 15 minutes, which limits the damage. There are no refresh tokens yet (`refreshToken: false`), so with a token in memory, the user must log in again after a reload.

> An `HttpOnly` cookie can't be **read** by XSS, but the attacker's script can still **send requests** while the page is open. Preventing XSS always comes first.

### F4. Security only in the UI

**The risk:** The admin button is hidden, but the API route is open.

```tsx
// This is good UX, but it is not security
{user.role === 'admin' && <button onClick={deleteProduct}>Delete</button>}
```

```ts
// ✅ The real protection (src/products/products.controller.ts)
@Delete(':id')
@Can(ProductPolicy, 'manage')
```

**In nestjs-course:** ✅ See [API5](#api5-broken-function-level-authorization).

### F5. Secrets in the bundle

**The risk:** Everything in the frontend is public. Variables with the `VITE_` or `NEXT_PUBLIC_` prefix are copied into the JavaScript that every visitor downloads.

```ts
// ❌ Anyone can read this key in the browser
const key = import.meta.env.VITE_STRIPE_SECRET_KEY;

// ✅ Only public values in the frontend
const apiUrl = import.meta.env.VITE_API_URL;

// ✅ The secret stays in the API
const key = config.getOrThrow<string>('STRIPE_SECRET_KEY');
```

If a secret was ever published, deleting it is not enough. **Rotate it**: create a new one and disable the old one.

### F6. Clickjacking

**The risk:** Another site loads your page in an invisible `<iframe>`. The user thinks they click "Win a prize", but they click "Pay".

```http
Content-Security-Policy: frame-ancestors 'none'
X-Frame-Options: DENY
```

The first header is the modern one; the second is for old browsers. Both go on the **HTML page**. A `<meta>` tag doesn't work for `frame-ancestors`.

### F7. Open redirect

**The risk:** After the login, the app goes to a URL that the attacker chose: `shop.com/login?next=https://evil.com/login`. The user trusts `shop.com`, and types the password again in a fake page.

```ts
// ❌ Goes anywhere
window.location.href = params.get('next')!;

// ✅ Only known paths
const ALLOWED_PATHS = new Set(['/orders', '/profile', '/checkout']);

const next = params.get('next') ?? '';
navigate(ALLOWED_PATHS.has(next) ? next : '/');
```

> Checking only `next.startsWith('/')` is not enough: `//evil.com` and `/\evil.com` start with `/`, and browsers can read them as another website.

### F8. Vulnerable packages

**The risk:** Your code is fine, but a package you installed has a known vulnerability, or was replaced with a malicious version. This applies to the backend too.

```bash
pnpm audit --audit-level high     # known vulnerabilities
pnpm install --frozen-lockfile    # CI: install exactly what the lockfile says
pnpm why <package>                # who brought this package?
```

For scripts from a CDN, add an integrity hash. The browser refuses the file if it changes:

```html
<script src="https://cdn.example.com/lib.js" integrity="sha384-..." crossorigin="anonymous"></script>
```

**In nestjs-course:** 🟡 The lockfile is committed. ➕ Automatic audits need CI.

---

## 3. Backend risks (API Top 10)

| # | Risk | Main defense | Status |
| --- | --- | --- | --- |
| API1 | Broken Object Level Authorization | Filter by owner | ✅ |
| API2 | Broken Authentication | Hashing, rate limits, short tokens | ✅ |
| API3 | Broken Object Property Level Authorization | Input schemas, hidden columns | ✅ |
| API4 | Unrestricted Resource Consumption | Limits everywhere | 🟡 |
| API5 | Broken Function Level Authorization | Deny by default, policies | ✅ |
| API6 | Unrestricted Access to Sensitive Business Flows | Business limits | ➕ |
| API7 | Server-Side Request Forgery | Allowlist of hosts | ➕ |
| API8 | Security Misconfiguration | Validated, safe defaults | ✅ |
| API9 | Improper Inventory Management | Generated docs, versions | ✅ |
| API10 | Unsafe Consumption of APIs | Validate and verify external data | ➕ |

### API1: Broken Object Level Authorization

**The attack:** Ana is logged in, and changes the id in the URL to read Luis's order.

```ts
// ❌ Any logged-in user can read any order
this.ordersRepository.findOne({ where: { id } });

// ✅ src/orders/orders.service.ts: userId comes from the token, never from the client
const order = await this.ordersRepository.findOne({
  where: { id, user: { id: userId } },
});
if (!order) throw new NotFoundException(`Order with id ${id} not found`);
```

Answer `404`, not `403`: a `403` confirms that the order exists.

### API2: Broken Authentication

**The attack:** A bot tries thousands of passwords on the login route.

```ts
// ✅ src/auth/auth.controller.ts: 5 attempts per minute
const STRICT_LIMIT = { default: { limit: 5, ttl: 60_000 } };

@Public()
@Post('login')
@Throttle(STRICT_LIMIT)
async login(@Body({ schema: loginSchema }) dto: LoginDto) {
  const user = await this.auth.verify(dto.email, dto.password);
  // The same message for a wrong email and a wrong password
  if (!user) throw new UnauthorizedException('Invalid email or password');
  return this.tokens.issue(String(user.id), { method: 'password' });
}
```

`verify()` calls the password hasher even when the email doesn't exist, so the response time doesn't reveal which emails are registered.

### API3: Broken Object Property Level Authorization

**The attack (writing):** Someone registers with `"role": "admin"` in the body.

```ts
// ❌ Saves whatever the client sends
this.users.save(req.body);

// ✅ src/auth/dto/register.dto.ts: no "role" here, so Zod removes it
export const registerSchema = z.object({
  firstName: z.string().min(2).max(100),
  lastName: z.string().min(2).max(100).optional(),
  email: z.email().toLowerCase(),
  password: z.string().min(8).max(128),
});
```

**The attack (reading):** A response includes the password hash.

```ts
// ✅ src/user/entities/user.entity.ts: not loaded unless a query asks for it
@Column({ name: 'password_hash', select: false })
passwordHash: string;

// ✅ src/user/user.service.ts: after save(), the object still has the hash, so remove it
const { passwordHash: _passwordHash, ...user } =
  await this.usersRepository.save(userCreate);
return user;
```

### API4: Unrestricted Resource Consumption

**The attack:** `GET /v1/products?limit=1000000`.

```ts
// ✅ src/products/dto/list-products.query.ts
limit: z.coerce.number().int().min(1).max(100).default(20),
search: z.string().trim().min(1).max(100).optional(),
```

There is also a global rate limit per user (`THROTTLE_LIMIT`).

➕ **Missing: timeouts** for slow queries and external calls. For example, in the TypeORM options for Postgres:

```ts
extra: {
  statement_timeout: 5_000, // Postgres cancels a query after 5 s
  connectionTimeoutMillis: 3_000, // don't wait forever for a connection
},
```

### API5: Broken Function Level Authorization

**The attack:** A customer guesses `DELETE /v1/products/1`.

```ts
// ✅ src/products/product.policy.ts
@Policy()
export class ProductPolicy {
  manage(user: User | null): boolean {
    return user?.role === Role.ADMIN;
  }
}

// ✅ src/products/products.controller.ts
@Delete(':id')
@Can(ProductPolicy, 'manage')
```

Global guards protect every route. You open a route with `@Public()`, so a forgotten decorator closes it instead of opening it. Test it: a customer must get `403`.

### API6: Unrestricted Access to Sensitive Business Flows

**The attack:** A bot buys all the stock in one second. Every request is valid.

➕ **Current gap** in `src/orders/dto/create-order.dto.ts`: `quantity` and the number of items have no maximum.

```ts
// ❌ Today: one order can take all the stock
quantity: z.number().int().positive(),

// ✅ Better: a business limit
const MAX_UNITS_PER_PRODUCT = 5;
const MAX_ITEMS_PER_ORDER = 20;

const orderItemSchema = z.object({
  productId: z.number().int().positive(),
  quantity: z.number().int().positive().max(MAX_UNITS_PER_PRODUCT),
});

items: z.array(orderItemSchema).min(1).max(MAX_ITEMS_PER_ORDER),
```

A bot can still send many small orders, so add a stricter limit to the route too:

```ts
@Post()
@Throttle({ default: { limit: 10, ttl: 60_000 } })
```

### API7: Server-Side Request Forgery

**The attack:** An "import image from URL" feature receives `http://169.254.169.254/latest/meta-data/`. That is an internal cloud address, and **your server** can reach it.

➕ The shop API doesn't fetch URLs from clients today. If you add that feature:

```ts
const ALLOWED_IMAGE_HOSTS = new Set(['images.example.com']);

export async function fetchImage(input: string): Promise<Response> {
  if (!URL.canParse(input)) throw new BadRequestException('Invalid URL');
  const url = new URL(input);
  if (url.protocol !== 'https:' || !ALLOWED_IMAGE_HOSTS.has(url.hostname)) {
    throw new BadRequestException('Image host not allowed');
  }
  return fetch(url, {
    redirect: 'error', // an allowed URL could redirect to an internal one
    signal: AbortSignal.timeout(5_000),
  });
}
```

If you must accept **any** host, you also need to block private IP addresses **after** the DNS lookup, because a public domain can point to an internal IP. Prefer an allowlist.

### API8: Security Misconfiguration

**The attack:** An error response shows SQL, or CORS lets every website call the API.

```ts
// ✅ src/config/env.schema.ts: a bad value stops the app at startup
JWT_SECRET: z.string().min(32),
SWAGGER_ENABLED: z.stringbool().default(false),

// ✅ src/app.setup.ts: only known origins
app.enableCors({
  origin: config.getOrThrow<string[]>('CORS_ORIGINS'),
  credentials: false,
});

// ✅ src/common/filters/all-exceptions.filter.ts: details go to the logs, not to the client
return {
  statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
  message: 'Internal server error',
};
```

### API9: Improper Inventory Management

**The attack:** `/v2` is safe, but the old `/v1` route is still online with an old bug.

```ts
// ✅ src/app.setup.ts: every route has a version
app.enableVersioning({ type: VersioningType.URI, defaultVersion: '1' });

// When v2 exists, announce the end of v1, and then really delete it
@Header('Deprecation', 'true')
@Header('Sunset', 'Wed, 30 Jun 2027 23:59:59 GMT')
```

Swagger generates the list of routes from the code, so no route is forgotten.

### API10: Unsafe Consumption of APIs

**The attack:** Anyone sends `{ "orderId": 7, "status": "paid" }` to your payment webhook, and gets free products.

➕ `POST /v1/orders/:id/pay` is a **simulated** payment, for practice only. In a real shop, the payment provider's signed webhook marks the order as paid.

**1. Verify who sent it.** This shows the idea; each provider has its own signature format:

```ts
import { createHmac, timingSafeEqual } from 'node:crypto';

export function isValidSignature(
  rawBody: Buffer,
  signature: string,
  secret: string,
): boolean {
  const expected = createHmac('sha256', secret).update(rawBody).digest();
  const received = Buffer.from(signature, 'hex');
  // timingSafeEqual throws if the lengths are different
  return (
    received.length === expected.length && timingSafeEqual(received, expected)
  );
}
```

- Use the **raw** body (`NestFactory.create(AppModule, { rawBody: true })`). Parsing and serializing the JSON again can change it, and break the signature.
- Check the timestamp too, and ignore events you already processed. Otherwise, an attacker can send an old valid event again.
- In a real project, use the provider's SDK or [`@nestjs/webhooks`](https://docs.nestjs.com/http/webhooks.md) instead of your own code.

**2. Validate the data**, as you do with users:

```ts
const paymentSchema = z.object({
  id: z.string(),
  status: z.enum(['pending', 'paid', 'failed']),
  amount: z.number().positive(),
});

const res = await fetch(`${PAYMENTS_URL}/payments/${encodeURIComponent(id)}`, {
  redirect: 'error',
  signal: AbortSignal.timeout(5_000),
});
if (!res.ok) throw new BadGatewayException('Payment provider error');
const payment = paymentSchema.parse(await res.json());
```

Also compare `amount` with the order's total before you mark it as paid.

---

## 4. OWASP Top 10:2025 map

The general list covers the whole app. This table connects it with the sections above.

| 2025 | Risk | Where in this file | Status |
| --- | --- | --- | --- |
| A01 | Broken Access Control | F2, F4, API1, API5, API7 | ✅ for the current features |
| A02 | Security Misconfiguration | F6, API8 | ✅ in the API |
| A03 | Software Supply Chain Failures | F8 | 🟡 no audits in CI |
| A04 | Cryptographic Failures | F3, API2 (password hashing) | 🟡 HTTPS depends on the deployment |
| A05 | Injection | F1, and SQL injection below | ✅ in the API |
| A06 | Insecure Design | API6 | ➕ business limits |
| A07 | Authentication Failures | F3, API2 | ✅ |
| A08 | Software or Data Integrity Failures | F8, API10 | ➕ webhook signatures |
| A09 | Security Logging and Alerting Failures | See below | 🟡 logs, but no alerts |
| A10 | Mishandling of Exceptional Conditions | API8, and see below | ✅ |

**A05: SQL injection**

```ts
.where(`id = ${id}`)          // ❌ the input becomes part of the SQL
.where('id = :id', { id })    // ✅ the input is only a value
```

**A09: Logging and alerting.** The API writes one log line per request with its `X-Request-Id`, method, URL and status, never the body or the `Authorization` header. (Health checks are excluded.) Never put a token in a URL, because URLs are logged. Alerts are still missing: for example, "many `401` responses in one minute".

**A10: Exceptional conditions.** When something fails halfway, the app must stay in a safe state. `OrdersService.create()` uses a transaction: if one product has no stock, all the changes are undone.

---

## 5. Checklist

**Frontend**

- [ ] No `dangerouslySetInnerHTML` without DOMPurify.
- [ ] URLs from users are checked before they go in `href`.
- [ ] The HTML page has a CSP with `frame-ancestors`.
- [ ] No tokens in `localStorage`.
- [ ] No secrets in `VITE_*` or `NEXT_PUBLIC_*` variables.
- [ ] Redirects use an allowlist.

**Backend**

- [ ] Every query for private data filters by the owner.
- [ ] Every route is closed unless it is marked as public.
- [ ] Every input has a schema, with maximum values.
- [ ] Login and sign-up have strict rate limits.
- [ ] Responses never contain hashes, stack traces or SQL.
- [ ] Every external call has a timeout, and its response is validated.
- [ ] Every webhook signature is verified.

**Both**

- [ ] HTTPS everywhere.
- [ ] `pnpm audit` runs in CI.
- [ ] If you use cookies: `HttpOnly`, `Secure`, `SameSite`, and a CSRF defense.

## Sources

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/): short practical guides, for example for XSS and CSRF
