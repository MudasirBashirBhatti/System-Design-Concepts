# Custom Domain + Portal-Specific Subdomains

## Simple end-to-end implementation guide for a multi-tenant SaaS

**Example outcome**

A shop owner connects `xyz.com` to the SaaS platform. The shop then
uses:

  URL                           Portal
  ----------------------------- ------------
  `https://xyz.com`             Storefront
  `https://admin.xyz.com`       Admin
  `https://pos.xyz.com`         POS
  `https://inventory.xyz.com`   Inventory

The goal is to serve all these hostnames through your SaaS
infrastructure, identify the correct tenant and portal, and render the
correct application.

> This guide is provider-neutral. Exact DNS targets, domain registration
> steps, certificate setup, and hosting settings depend on your
> DNS/CDN/hosting provider. Use the exact values shown by that provider;
> never copy example IPs or targets from a tutorial.

------------------------------------------------------------------------

# 1. Understand the architecture

``` text
Customer-owned domain
  |
  +-- xyz.com
  +-- admin.xyz.com
  +-- pos.xyz.com
  +-- inventory.xyz.com
          |
          v
DNS provider
          |
          v
CDN / Edge / Reverse proxy
  - Accept hostname
  - Terminate HTTPS
  - Forward request to the application
          |
          v
Domain resolver
  - Find registered hostname
  - Resolve tenant ID
  - Resolve portal type
          |
          v
Next.js application
  - Storefront
  - Admin
  - POS
  - Inventory
          |
          v
NestJS API
  - Authenticate user
  - Verify tenant membership
  - Check portal permissions
  - Run tenant-scoped business logic
          |
          v
Database
```

Keep these responsibilities separate:

-   **DNS:** sends a hostname to your infrastructure.
-   **TLS/SSL:** provides HTTPS for that hostname.
-   **Domain resolver:** maps the hostname to a tenant and portal.
-   **Next.js routing:** renders the correct frontend.
-   **NestJS authorization:** decides whether the user may access the
    tenant and operation.
-   **Database isolation:** ensures tenant data cannot cross between
    shops.

A hostname is not proof that a user is authorized.

------------------------------------------------------------------------

# 2. Choose your hosting setup

Before configuring DNS, decide where the application runs.

A simple starting setup is:

``` text
One Next.js application
  - Storefront
  - Admin
  - POS
  - Inventory

One NestJS backend
  - Authentication
  - Tenant/domain management
  - Business modules

One PostgreSQL database
  - Tenants
  - Domains
  - Users and memberships
  - Business data
```

All four hostnames can point to the same application entry point. You do
not need four servers just because you have four subdomains.

Possible hosting options:

-   **Vercel:** convenient for Next.js; verify its current custom-domain
    and wildcard-domain support for your exact hostname pattern.
-   **Cloudflare for SaaS:** designed for platforms that serve
    customer-owned hostnames; evaluate Custom Hostnames and certificate
    workflows.
-   **AWS:** can be built with services such as CloudFront, Application
    Load Balancer, and AWS Certificate Manager.
-   **Self-hosted VPS:** use a reverse proxy such as Nginx or Caddy,
    plus an automated certificate solution. You must manage
    availability, scaling, certificates, and operations yourself.

Choose one hosting approach first. Do not mix configuration instructions
from different providers without understanding how their domain and TLS
systems work.

------------------------------------------------------------------------

# 3. Build the domain onboarding flow

In the shop owner's dashboard, create a section such as:

``` text
Settings
  └── Domains & Branding
        ├── Storefront domain
        ├── Admin subdomain
        ├── POS subdomain
        └── Inventory subdomain
```

The owner enters the domain:

``` text
xyz.com
```

Your system can derive the expected hostnames:

``` text
xyz.com
admin.xyz.com
pos.xyz.com
inventory.xyz.com
```

Recommended onboarding sequence:

1.  Owner enters the root domain.
2.  Backend normalizes and validates the domain.
3.  Backend checks that the domain is not already assigned to another
    tenant.
4.  Backend creates a pending domain setup.
5.  Dashboard displays the required DNS records.
6.  Owner adds those records at their DNS provider.
7.  Your system verifies domain ownership and DNS configuration.
8.  Your hosting/edge provider registers the hostnames.
9.  TLS certificates are provisioned.
10. Your system confirms that each hostname is ready.
11. Domain status changes to `ACTIVE`.

Do not mark a domain active just because the owner submitted its name.

## 3.1 Validate domain input

At minimum:

-   Normalize hostname casing.
-   Remove accidental whitespace and trailing dots.
-   Reject URL paths, query strings, and fragments.
-   Reject unsupported or invalid hostnames.
-   Prevent a hostname from being assigned to multiple tenants.
-   Reserve platform-owned hostnames.
-   Verify ownership before activation.

For production, use a maintained domain/hostname validation library
rather than relying only on a simple regular expression.

------------------------------------------------------------------------

# 4. Configure DNS records

Assume the shop owner controls DNS for `xyz.com`.

Your hosting provider will give you the target hostname or IP address.
In the examples below, `<SAAS_TARGET>` is a placeholder.

## 4.1 Root domain

For `xyz.com`, use the record type supported by the DNS provider and
hosting platform:

  -----------------------------------------------------------------------
  Type                    Name                    Target
  ----------------------- ----------------------- -----------------------
  A / ALIAS / ANAME /     `@`                     Provider-supplied apex
  flattened CNAME                                 target

  -----------------------------------------------------------------------

The root/apex domain often cannot use a normal CNAME record. Providers
may support ALIAS, ANAME, or CNAME flattening. Follow the provider's
exact instructions.

## 4.2 Portal subdomains

For the portal hostnames, a common setup is:

  Type    Name          Target
  ------- ------------- -----------------
  CNAME   `admin`       `<SAAS_TARGET>`
  CNAME   `pos`         `<SAAS_TARGET>`
  CNAME   `inventory`   `<SAAS_TARGET>`

The target is illustrative. Use the exact hostname supplied by your CDN
or hosting provider.

All these hostnames may point to the same entry point. Your application
determines which portal to render by looking up the incoming hostname.

## 4.3 Explicit records versus wildcard

For a first implementation, prefer explicit records for the portal
hostnames:

``` text
admin.xyz.com
pos.xyz.com
inventory.xyz.com
```

A wildcard record such as `*.xyz.com` may simplify DNS for many
subdomains, but it does not automatically register every hostname with
your hosting provider or provision all required certificates. Confirm
wildcard custom-hostname support before choosing it.

## 4.4 DNS verification

Useful commands:

``` bash
nslookup xyz.com
nslookup admin.xyz.com
nslookup pos.xyz.com
nslookup inventory.xyz.com
```

Or:

``` bash
dig xyz.com
dig admin.xyz.com
dig pos.xyz.com
dig inventory.xyz.com
```

Check that each hostname resolves to the target required by your
provider.

Common problems:

-   DNS was edited at the wrong provider.
-   Record name or target is incorrect.
-   A conflicting old record exists.
-   The provider has not accepted the hostname.
-   DNS changes have not propagated yet.

------------------------------------------------------------------------

# 5. Verify domain ownership

DNS pointing is not enough. Prove that the shop owner controls the
domain.

A common method is a TXT verification record.

Example:

  Type   Name             Value
  ------ ---------------- ------------------------------------
  TXT    `_saas-verify`   `saas-verification=<RANDOM_TOKEN>`

The owner adds the record to the `xyz.com` DNS zone.

Your backend queries DNS for the TXT record and compares the returned
value with the expected token.

Verification requirements:

-   Generate a cryptographically random token.
-   Store its hash where practical.
-   Give it an expiry time.
-   Allow safe retries.
-   Do not expose another tenant's verification token.
-   Re-verify if ownership or domain configuration changes.

Some hosting/CDN providers also require their own domain ownership
verification. Complete both your application-level verification and the
provider's required verification.

------------------------------------------------------------------------

# 6. Configure HTTPS / TLS certificates

All of these hostnames need valid HTTPS:

``` text
xyz.com
admin.xyz.com
pos.xyz.com
inventory.xyz.com
```

There are two common certificate strategies:

1.  Separate certificates for individual hostnames.
2.  A certificate covering the root domain and the required subdomains.

For example, a certificate containing both `xyz.com` and `*.xyz.com` can
cover the root and its first-level subdomains, if issued and configured
correctly.

Important:

-   `*.xyz.com` covers `admin.xyz.com`.
-   `*.xyz.com` does not cover `xyz.com` by itself.
-   `*.xyz.com` does not cover `a.admin.xyz.com`.
-   Certificate issuance must be automated for a SaaS that onboards many
    customer domains.
-   Renewal and expiry monitoring must be automated.

Use your CDN/hosting provider's managed certificate workflow where
possible. If self-hosting, use an ACME-compatible certificate manager
and follow its DNS or HTTP validation requirements.

Do not activate a hostname until the provider confirms that HTTPS is
ready.

------------------------------------------------------------------------

# 7. Create the domain database model

Use a central table to map each hostname to a tenant and portal.

Example Prisma model:

``` prisma
enum PortalType {
  STOREFRONT
  ADMIN
  POS
  INVENTORY
}

enum DomainStatus {
  PENDING
  VERIFIED
  PROVISIONING
  ACTIVE
  FAILED
  DISABLED
}

model TenantDomain {
  id             String       @id @default(uuid())
  tenantId       String
  hostname       String       @unique
  portalType     PortalType
  status         DomainStatus @default(PENDING)
  isPrimary      Boolean      @default(false)
  verifiedAt     DateTime?
  createdAt      DateTime     @default(now())
  updatedAt      DateTime     @updatedAt

  @@index([tenantId])
  @@index([hostname, status])
}
```

Example rows:

  tenantId     hostname              portalType   status
  ------------ --------------------- ------------ --------
  tenant-xyz   `xyz.com`             STOREFRONT   ACTIVE
  tenant-xyz   `admin.xyz.com`       ADMIN        ACTIVE
  tenant-xyz   `pos.xyz.com`         POS          ACTIVE
  tenant-xyz   `inventory.xyz.com`   INVENTORY    ACTIVE

Use the real tenant UUID in the database; `tenant-xyz` is only a
readable example.

For a fuller production design, also consider:

-   `domain_verification_challenges`: verification token hash, expiry,
    and state.
-   `domain_provisioning_events`: DNS/provider/certificate operation
    history.
-   `tenant_memberships`: user-to-tenant relationship and roles.

The hostname must be globally unique in your domain registry so that two
tenants cannot claim the same hostname.

------------------------------------------------------------------------

# 8. Resolve the hostname to a tenant and portal

When a request arrives, your system receives a hostname such as:

``` text
admin.xyz.com
```

The domain resolver should return a trusted result:

``` json
{
  "tenantId": "canonical-tenant-uuid",
  "hostname": "admin.xyz.com",
  "portal": "ADMIN",
  "status": "ACTIVE"
}
```

Expected mapping:

  Hostname              Tenant   Portal
  --------------------- -------- ------------
  `xyz.com`             XYZ      STOREFRONT
  `admin.xyz.com`       XYZ      ADMIN
  `pos.xyz.com`         XYZ      POS
  `inventory.xyz.com`   XYZ      INVENTORY

Create a backend service such as:

``` text
DomainResolverService
  ├── normalizeHostname()
  ├── findRegisteredDomain()
  ├── checkDomainStatus()
  ├── resolveTenant()
  └── resolvePortal()
```

The resolver must use the registered hostname mapping. Do not assume
that every hostname beginning with `admin.` belongs to a valid tenant.

For performance, cache verified hostname mappings with a short,
controlled TTL and invalidate the cache when a domain is changed,
disabled, or transferred.

------------------------------------------------------------------------

# 9. Organize the Next.js application

One Next.js application can serve all four portals.

Example structure:

``` text
src/
  app/
    (storefront)/
      page.tsx

    (admin)/
      admin/
        page.tsx
        products/
          page.tsx
        settings/
          page.tsx

    (pos)/
      pos/
        page.tsx

    (inventory)/
      inventory/
        page.tsx

  lib/
    domain/
      resolve-domain.ts

  components/
    storefront/
    admin/
    pos/
    inventory/

proxy.ts
```

Internal application routes:

  Portal       Internal route
  ------------ ----------------
  Storefront   `/`
  Admin        `/admin`
  POS          `/pos`
  Inventory    `/inventory`

Route groups such as `(admin)` do not appear in the URL. The actual
admin route begins with `/admin`.

For Next.js 16+, the convention is `proxy.ts`. Earlier versions use the
`middleware.ts` convention. Confirm the convention for the version
installed in your project.

------------------------------------------------------------------------

# 10. Configure Next.js Proxy

Place `proxy.ts` at the project root, or at `src/proxy.ts` if that is
where your Next.js application is rooted. Use the location that matches
your project structure.

The Proxy's job is to route the request to the correct internal portal.
The authoritative hostname-to-tenant mapping should come from your
trusted domain registry, not from a guess based on the first hostname
label.

## 10.1 Simple routing example

This example assumes a trusted domain-resolution function is available
to the application. `resolveRegisteredDomain()` is an
application-specific function that you must implement using your domain
registry or a trusted edge mapping service.

``` ts
import { NextRequest, NextResponse } from "next/server";

// Implement this using a trusted domain registry/cache.
// Return null for unknown, inactive, or unverified hostnames.
async function resolveRegisteredDomain(hostname: string) {
  // Example result:
  // {
  //   tenantId: "canonical-tenant-uuid",
  //   portal: "ADMIN",
  //   status: "ACTIVE"
  // }
  //
  // Replace this placeholder with your implementation.
  return null;
}

const portalRoutes: Record<string, string> = {
  STOREFRONT: "/",
  ADMIN: "/admin",
  POS: "/pos",
  INVENTORY: "/inventory",
};

export async function proxy(request: NextRequest) {
  const hostname = (request.headers.get("host") ?? "")
    .split(":")[0]
    .toLowerCase()
    .replace(/\\.$/, "");

  const domain = await resolveRegisteredDomain(hostname);

  if (!domain || domain.status !== "ACTIVE") {
    return new NextResponse("Domain not found or inactive", {
      status: 404,
    });
  }

  const route = portalRoutes[domain.portal];

  if (!route) {
    return new NextResponse("Unknown portal", {
      status: 404,
    });
  }

  const url = request.nextUrl.clone();

  // Root request maps to the portal's root page.
  // Preserve subpaths for pages such as /products or /settings.
  url.pathname =
    url.pathname === "/"
      ? route
      : `${route}${url.pathname}`;

  const headers = new Headers(request.headers);

  // These are routing context values, not authorization proof.
  // The backend must independently validate the tenant and user.
  headers.set("x-resolved-tenant-id", domain.tenantId);
  headers.set("x-resolved-portal", domain.portal);

  return NextResponse.rewrite(url, {
    request: { headers },
  });
}

export const config = {
  matcher: [
    "/((?!_next/static|_next/image|favicon.ico|robots.txt|sitemap.xml).*)",
  ],
};
```

**Important:** The placeholder returns `null`, so the example will
return 404 until you implement the trusted resolver. Do not replace it
with a rule that blindly trusts the hostname prefix.

Also verify that the resolver approach is supported by your deployment
runtime. If the Next.js Proxy runs at an edge location, use a suitable
low-latency edge mapping or supported network lookup. Avoid making a
slow database connection on every request.

## 10.2 Expected routing

  Incoming URL               Internal route
  -------------------------- -------------------
  `xyz.com/`                 `/`
  `admin.xyz.com/`           `/admin`
  `admin.xyz.com/products`   `/admin/products`
  `pos.xyz.com/`             `/pos`
  `inventory.xyz.com/`       `/inventory`

The browser keeps the original hostname. A rewrite changes the internal
route; it does not redirect the user to another URL.

------------------------------------------------------------------------

# 11. Implement NestJS authorization

Routing is not security. The backend must independently verify the user
and tenant.

Recommended request flow:

``` text
Incoming API request
       |
       v
Validate trusted request host/context
       |
       v
Resolve registered tenant domain
       |
       v
Authenticate user
       |
       v
Check user belongs to tenant
       |
       v
Check role and portal permission
       |
       v
Run tenant-scoped service operation
       |
       v
Query database using canonical tenant ID
```

Example tenant-scoped query:

``` ts
const products = await prisma.product.findMany({
  where: {
    tenantId: authenticatedTenantId,
  },
});
```

`authenticatedTenantId` must come from a validated backend context, not
an arbitrary browser-supplied header.

In NestJS, organize this with:

-   Authentication guard.
-   Tenant resolution middleware/service.
-   Tenant membership guard.
-   Role/permission guard.
-   Tenant-aware service/repository methods.

A storefront visitor must not automatically receive admin, POS, or
inventory permissions.

------------------------------------------------------------------------

# 12. Authentication and cookies

These are different origins:

``` text
https://xyz.com
https://admin.xyz.com
https://pos.xyz.com
```

Choose your session design deliberately.

A simple and isolated starting point is:

-   Use HTTPS everywhere.
-   Use `Secure`, `HttpOnly` cookies.
-   Prefer host-only cookies unless cross-subdomain sharing is genuinely
    required.
-   Use a shared identity/login flow if users need to sign in across
    portals.
-   Apply CSRF protection where cookie-based authentication is used.
-   Configure CORS only for the origins that need API access.

If you decide to share cookies across subdomains, carefully review the
cookie `Domain` attribute and its security implications. Do not set
cookies broadly across unrelated tenant domains.

------------------------------------------------------------------------

# 13. Local development

Use a development hostname such as `dukansphere.local` or another local
domain supported by your development setup.

For a basic Windows hosts-file test, open Notepad as Administrator and
edit:

``` text
C:\\Windows\\System32\\drivers\\etc\\hosts
```

Add:

``` text
127.0.0.1 dukansphere.local
127.0.0.1 shop.dukansphere.local
127.0.0.1 admin.shop.dukansphere.local
127.0.0.1 pos.shop.dukansphere.local
```

The hosts file does not support wildcard entries. Add each hostname
needed for testing.

For the customer-domain architecture, use a local mapping that your
resolver recognizes:

  Local hostname                   Test tenant   Portal
  -------------------------------- ------------- ------------
  `shop.dukansphere.local`         Demo tenant   STOREFRONT
  `admin.shop.dukansphere.local`   Demo tenant   ADMIN
  `pos.shop.dukansphere.local`     Demo tenant   POS

Run Next.js and test:

``` text
http://shop.dukansphere.local:3000/
http://admin.shop.dukansphere.local:3000/
http://pos.shop.dukansphere.local:3000/
```

Local HTTP testing does not verify production TLS. Test certificate
provisioning in a staging environment using your actual hosting
provider.

------------------------------------------------------------------------

# 14. Domain lifecycle and failure handling

A domain is not simply connected forever. It can be pending, active,
failed, or disconnected.

Suggested statuses:

``` text
PENDING_VERIFICATION
VERIFIED
PROVISIONING
SSL_PENDING
ACTIVE
FAILED
DISABLED
```

When the owner disconnects a domain:

1.  Mark the hostname disabled in your domain registry.
2.  Stop routing new requests to that tenant through that hostname.
3.  Invalidate cached domain mappings.
4.  Remove/detach the hostname from the hosting provider when
    appropriate.
5.  Handle certificate associations according to the provider's process.
6.  Keep an audit record.
7.  Require ownership verification before assigning that hostname to
    another tenant.

Also plan for DNS changes, expired domains, certificate failures, and
domain takeover attempts.

------------------------------------------------------------------------

# 15. Testing checklist

  -----------------------------------------------------------------------
  Test                                Expected result
  ----------------------------------- -----------------------------------
  `xyz.com`                           XYZ storefront

  `admin.xyz.com`                     XYZ admin

  `pos.xyz.com`                       XYZ POS

  `inventory.xyz.com`                 XYZ inventory

  Unknown hostname                    404 / unregistered-domain page

  Unverified hostname                 Not active

  Disabled hostname                   Not active

  Tenant A user accesses Tenant B     403 / access denied
  admin                               

  Storefront-only user accesses admin Login or access denied

  Certificate missing/invalid         Domain not ready; fix TLS before
                                      activation

  Tenant mapping changed              Old cached mapping invalidated
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 16. Production checklist

## DNS and hosting

-   [ ] Root domain record configured using provider-supplied target.
-   [ ] `admin`, `pos`, and `inventory` records configured.
-   [ ] All hostnames added/accepted by the hosting or edge provider.
-   [ ] DNS resolution verified.
-   [ ] HTTPS certificates issued for root and portal hostnames.

## Domain management

-   [ ] Domain ownership verification implemented.
-   [ ] Duplicate hostname assignment prevented.
-   [ ] Pending and failed states displayed in dashboard.
-   [ ] Domain mapping stored in database.
-   [ ] Domain changes invalidate cache.
-   [ ] Disconnect and reassignment flow implemented.

## Application and security

-   [ ] Next.js routes map to the correct portals.
-   [ ] Unknown hostnames are rejected.
-   [ ] Backend independently resolves and validates tenant context.
-   [ ] User membership and portal permissions are checked.
-   [ ] Every tenant-owned database query is scoped by tenant ID.
-   [ ] Cookie, CORS, and CSRF behavior tested.
-   [ ] Cross-tenant access tests pass.
-   [ ] Logs and monitoring capture domain/certificate failures.

------------------------------------------------------------------------

# 17. Recommended implementation order

Follow this order when implementing the architecture from scratch:

1.  Create one Next.js application with Storefront, Admin, POS, and
    Inventory route trees.
2.  Create the tenant and tenant-domain database models.
3.  Build the domain onboarding UI in the tenant dashboard.
4.  Implement domain ownership verification.
5.  Configure one test domain and its DNS records.
6.  Register the hostnames with your hosting/edge provider.
7.  Configure and verify HTTPS certificates.
8.  Implement trusted hostname-to-tenant/portal resolution.
9.  Add Next.js Proxy routing.
10. Implement NestJS tenant membership and portal authorization.
11. Test all hostnames and cross-tenant access.
12. Automate domain provisioning, certificate lifecycle, monitoring, and
    retries.
13. Launch only after the production checklist passes.

------------------------------------------------------------------------

# 18. Official documentation

Use the official documentation for the provider you choose:

-   [Next.js
    Proxy](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)
-   [Next.js
    rewrites](https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites)
-   [Cloudflare for
    SaaS](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/)
-   [Vercel Domains](https://vercel.com/docs/domains)
-   [AWS Certificate Manager](https://docs.aws.amazon.com/acm/)
-   [NestJS Guards](https://docs.nestjs.com/guards)
-   [MDN
    Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)

------------------------------------------------------------------------

## Final architecture summary

``` text
xyz.com                 -> Storefront
admin.xyz.com           -> Admin
pos.xyz.com              -> POS
inventory.xyz.com        -> Inventory

All hostnames
      |
      v
DNS + CDN / TLS
      |
      v
Trusted domain resolver
      |
      v
Next.js portal routing
      |
      v
NestJS authentication + authorization
      |
      v
Tenant-scoped database operations
```

**Core principle:** One tenant can have multiple verified hostnames, and
each hostname maps to one tenant and one portal. DNS gets the request to
your infrastructure, the domain resolver identifies the tenant and
portal, Next.js renders the correct UI, and NestJS enforces access and
data isolation.
