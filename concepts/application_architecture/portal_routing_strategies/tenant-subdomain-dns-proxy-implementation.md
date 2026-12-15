# Tenant Subdomain & Admin Portal Routing

## DNS configuration and Next.js Proxy implementation

This guide implements two admin URL patterns for a tenant:

-   Storefront: `https://xyz.dukansphere.com`
-   Admin using a path: `https://xyz.dukansphere.com/admin`
-   Admin using a nested subdomain: `https://admin.xyz.dukansphere.com`

Both admin URLs should render the **same admin application**. The Proxy
handles URL routing; the backend remains responsible for authentication,
authorization, tenant membership, and data isolation.

> Replace `dukansphere.com` with your actual domain. DNS targets shown
> below are conceptual placeholders. Always use the exact target values
> supplied by your hosting provider.

------------------------------------------------------------------------

## 1. Understand the hostname patterns

  ----------------------------------------------------------------------------------------------
  URL                                    Tenant slug       Portal            Expected
                                                                             application route
  -------------------------------------- ----------------- ----------------- -------------------
  `xyz.dukansphere.com/`                 `xyz`             Storefront        `/`

  `xyz.dukansphere.com/admin`            `xyz`             Admin             `/admin`

  `admin.xyz.dukansphere.com/`           `xyz`             Admin             `/admin`

  `admin.xyz.dukansphere.com/products`   `xyz`             Admin             `/admin/products`
  ----------------------------------------------------------------------------------------------

The first hostname has one label before the root domain (`xyz`). The
nested admin hostname has two (`admin.xyz`).

------------------------------------------------------------------------

# Part A --- DNS configuration

## 2. Identify where DNS is managed

Before adding records, identify the authoritative DNS provider for your
domain. It may be Cloudflare, your domain registrar, or your hosting
provider.

Make DNS changes in the provider that currently hosts the domain's
authoritative nameservers. Changing records in a non-authoritative
dashboard will not affect live DNS.

## 3. Add the root-domain record

The root domain is:

``` text
dukansphere.com
```

Your hosting provider will tell you whether to create an `A`, `AAAA`, or
`ALIAS/ANAME` record, or another provider-specific apex configuration.

Conceptual example:

  Type        Name / Host   Target
  ----------- ------------- ----------------------------------
  A / ALIAS   `@`           Hosting-provider-supplied target

Do not copy an IP address from an unrelated tutorial. Use the target
displayed in your hosting project's domain setup instructions.

## 4. Add wildcard DNS for tenant subdomains

To support:

``` text
xyz.dukansphere.com
abc.dukansphere.com
shop1.dukansphere.com
```

create a wildcard record, if supported by your DNS and hosting
providers.

Conceptual example:

  Type    Name / Host   Target
  ------- ------------- ------------------------------------
  CNAME   `*`           Hosting-provider-supplied hostname

This wildcard is intended to cover one label directly under
`dukansphere.com`.

### Important: wildcard DNS is not automatically recursive

A record for:

``` text
*.dukansphere.com
```

normally covers:

``` text
xyz.dukansphere.com
```

It does **not** automatically guarantee DNS coverage for:

``` text
admin.xyz.dukansphere.com
```

For the nested hostname, add an explicit record or a nested wildcard if
your DNS provider supports it.

Conceptual example:

  Type    Name / Host   Target
  ------- ------------- ------------------------------------
  CNAME   `*.xyz`       Hosting-provider-supplied hostname

This is an example for the `xyz` tenant. If tenants can use arbitrary
slugs and each needs nested hostnames, check whether your DNS provider
supports the required wildcard depth and whether your hosting provider
accepts those hostnames. Some platforms require explicit domain
onboarding or a different routing arrangement.

## 5. Add domains to the hosting platform

DNS records alone are not enough. The hosting platform must also accept
the incoming hostnames and route them to the correct application.

In your hosting dashboard:

1.  Open the project that hosts the Next.js application.
2.  Open its Domains / Custom Domains settings.
3.  Add the root domain `dukansphere.com`.
4.  Add the wildcard domain `*.dukansphere.com`, if supported.
5.  Add or configure nested hostname coverage for
    `admin.xyz.dukansphere.com`.
6.  Follow the platform's DNS verification instructions.
7.  Wait until the platform reports the domains as configured and valid.

If using Vercel, consult its current wildcard-domain and
domain-configuration documentation. Wildcard domain support,
DNS-provider requirements, and certificate provisioning can depend on
the account and setup.

## 6. Configure TLS / SSL certificates

The browser must receive a valid certificate for every hostname.

A certificate for:

``` text
*.dukansphere.com
```

covers:

``` text
xyz.dukansphere.com
```

but does **not** cover:

``` text
admin.xyz.dukansphere.com
```

A wildcard certificate generally matches only one hostname label at the
level where the wildcard appears. Nested hostnames need suitable
additional certificate coverage, such as a certificate for
`*.xyz.dukansphere.com`, an explicit hostname certificate, or a
hosting-provider-managed solution that supports the pattern.

Before production:

-   Confirm both tenant and nested-admin hostnames have valid HTTPS
    certificates.
-   Confirm certificate renewal is automated.
-   Redirect HTTP to HTTPS.
-   Do not collect credentials over HTTP.

## 7. DNS verification

After saving DNS records, verify resolution using:

``` bash
nslookup dukansphere.com
nslookup xyz.dukansphere.com
nslookup admin.xyz.dukansphere.com
```

Or:

``` bash
dig dukansphere.com
dig xyz.dukansphere.com
dig admin.xyz.dukansphere.com
```

Expected result: each hostname resolves to the destination required by
your hosting provider. DNS propagation can take time; the exact duration
depends on TTL and provider behavior.

If a hostname does not resolve, check:

-   You edited the authoritative DNS zone.
-   The record name is correct (`*`, `*.xyz`, or explicit hostname).
-   The target matches the hosting provider's instructions.
-   There is no conflicting record.
-   The hosting platform has the hostname configured.

------------------------------------------------------------------------

# Part B --- Next.js Proxy configuration

## 8. Suggested Next.js App Router structure

The following structure keeps storefront and admin UI in one Next.js
application:

``` text
src/
  app/
    (storefront)/
      page.tsx
      products/
        page.tsx

    (admin)/
      admin/
        page.tsx
        products/
          page.tsx
        inventory/
          page.tsx
        settings/
          page.tsx

  components/
    storefront/
    admin/

  lib/
    tenant/

proxy.ts
```

Route groups such as `(storefront)` and `(admin)` do not appear in the
public URL. The admin route tree still begins at `/admin`.

For Next.js 16 and newer, use the `proxy.ts` convention. In earlier
Next.js versions, the corresponding convention is `middleware.ts`.
Confirm the convention for the exact Next.js version in your project.

## 9. Add `proxy.ts`

For a project using a `src` directory, place the file at:

``` text
src/proxy.ts
```

If your project does not use `src`, place it at the project root:

``` text
proxy.ts
```

Use one location only, following your project's existing Next.js
structure.

### Example implementation

``` ts
import { NextRequest, NextResponse } from "next/server";

const ROOT_DOMAIN = "dukansphere.com";

const RESERVED_TENANT_SLUGS = new Set([
  "www",
  "app",
  "api",
  "admin",
  "support",
  "status",
]);

function getHostname(request: NextRequest): string {
  return (request.headers.get("host") ?? "")
    .split(":")[0]
    .toLowerCase()
    .replace(/\.$/, "");
}

export function proxy(request: NextRequest) {
  const hostname = getHostname(request);
  const url = request.nextUrl.clone();

  const domainSuffix = `.${ROOT_DOMAIN}`;

  let tenantSlug: string | null = null;
  let portal: "storefront" | "admin" = "storefront";

  if (!hostname.endsWith(domainSuffix)) {
    return NextResponse.next();
  }

  const subdomainPart = hostname.slice(
    0,
    -domainSuffix.length
  );

  const labels = subdomainPart.split(".");

  // Pattern 1: xyz.dukansphere.com
  if (labels.length === 1 && labels[0]) {
    tenantSlug = labels[0];

    // xyz.dukansphere.com/admin
    if (
      url.pathname === "/admin" ||
      url.pathname.startsWith("/admin/")
    ) {
      portal = "admin";
    }
  }

  // Pattern 2: admin.xyz.dukansphere.com
  if (
    labels.length === 2 &&
    labels[0] === "admin" &&
    labels[1]
  ) {
    portal = "admin";
    tenantSlug = labels[1];

    // Map nested admin hostname to the shared /admin route tree.
    url.pathname =
      url.pathname === "/"
        ? "/admin"
        : `/admin${url.pathname}`;
  }

  if (!tenantSlug) {
    return NextResponse.next();
  }

  if (RESERVED_TENANT_SLUGS.has(tenantSlug)) {
    return new NextResponse("Reserved hostname", {
      status: 404,
    });
  }

  // These headers are routing hints for the Next.js request.
  // They are NOT proof of tenant authorization.
  const requestHeaders = new Headers(request.headers);

  // Overwrite values rather than trusting browser-supplied headers.
  requestHeaders.set("x-resolved-tenant-slug", tenantSlug);
  requestHeaders.set("x-resolved-portal", portal);

  return NextResponse.rewrite(url, {
    request: {
      headers: requestHeaders,
    },
  });
}

export const config = {
  matcher: [
    "/((?!_next/static|_next/image|favicon.ico|robots.txt|sitemap.xml).*)",
  ],
};
```

### What this Proxy does

  Incoming request                       Rewrite destination
  -------------------------------------- ---------------------
  `xyz.dukansphere.com/`                 `/`
  `xyz.dukansphere.com/admin`            `/admin`
  `admin.xyz.dukansphere.com/`           `/admin`
  `admin.xyz.dukansphere.com/products`   `/admin/products`

The browser continues to display the original hostname. A rewrite
changes the internal route used to render the response; it does not
redirect the browser to a different URL.

### Important implementation limitations

This sample is a routing starting point, not a complete production
tenant resolver.

Before production, add:

-   An explicit hostname allow-list and hostname validation.
-   A tenant lookup against your trusted tenant registry.
-   Handling for unknown, suspended, or inactive tenants.
-   Rules for platform domains and reserved slugs.
-   Deliberate handling of API routes, static files, trailing slashes,
    and query strings.
-   Tests for malformed or unexpected hostnames.

Do not rely on arbitrary `X-Forwarded-Host` values unless they are
supplied by a trusted proxy and validated.

## 10. How Next.js resolves the tenant

The Proxy extracts a candidate tenant slug from the hostname:

``` text
xyz.dukansphere.com
        |
        v
    tenantSlug = xyz
```

The application should resolve that slug through a trusted server-side
tenant registry and obtain the canonical tenant ID.

For example, maintain a domain mapping table:

``` text
tenant_domains
--------------
id
tenant_id
hostname
domain_type
is_verified
is_active
created_at
```

Example record:

``` text
tenant_id: <canonical tenant UUID>
hostname: xyz.dukansphere.com
domain_type: platform_subdomain
is_verified: true
is_active: true
```

For `admin.xyz.dukansphere.com`, validate the hostname pattern and
resolve `xyz` to the registered tenant.

Do not treat the slug as the tenant's security identity. Use the
canonical tenant ID internally.

------------------------------------------------------------------------

# Part C --- Backend security requirements

## 11. Do not confuse routing with authorization

The Proxy selects the frontend route. It does not prove that a user is
allowed to access a tenant.

The NestJS backend must independently:

1.  Authenticate the user.
2.  Resolve the tenant from trusted server-side data or an authenticated
    tenant context.
3.  Verify that the user belongs to that tenant.
4.  Verify the user's role and permissions for the requested
    portal/action.
5.  Scope database queries by the canonical tenant ID.

A browser can send arbitrary request headers. Therefore, never authorize
a request merely because it contains:

``` http
x-resolved-tenant-slug: xyz
```

Also note: headers added to a Next.js rewrite request are not
automatically guaranteed to appear on separate browser-to-NestJS API
requests. Design API tenant context explicitly and validate it in the
backend.

## 12. Authentication and cookie considerations

These are different origins:

``` text
https://xyz.dukansphere.com
https://admin.xyz.dukansphere.com
```

Decide whether the user should:

-   Sign in separately on each hostname; or
-   Use a shared authentication/session design.

Host-only secure cookies provide stronger host isolation. If sharing
cookies across tenant subdomains is required, carefully evaluate the
cookie `Domain`, `Secure`, `HttpOnly`, `SameSite`, and CSRF settings.

Avoid setting tenant session cookies broadly on `.dukansphere.com`
without a security review. A broad cookie scope can increase
cross-tenant exposure.

------------------------------------------------------------------------

# Part D --- Local development

## 13. Add local hostnames on Windows

For local testing, use a development-only domain such as
`dukansphere.local`.

Open Notepad as Administrator and edit:

``` text
C:\Windows\System32\drivers\etc\hosts
```

Add:

``` text
127.0.0.1 dukansphere.local
127.0.0.1 xyz.dukansphere.local
127.0.0.1 admin.xyz.dukansphere.local
```

The Windows hosts file does not support wildcard entries. Add each
hostname you want to test.

Run the Next.js development server, then open:

``` text
http://xyz.dukansphere.local:3000/
http://xyz.dukansphere.local:3000/admin
http://admin.xyz.dukansphere.local:3000/
http://admin.xyz.dukansphere.local:3000/products
```

If the development server rejects custom Host headers, configure the
supported development-host setting for your installed Next.js version.
Do not disable host validation broadly in production.

------------------------------------------------------------------------

# Part E --- Testing and launch checklist

## 14. Routing tests

  Test                                   Expected result
  -------------------------------------- ---------------------------------------
  `xyz.dukansphere.com/`                 Tenant xyz storefront
  `xyz.dukansphere.com/admin`            Tenant xyz admin
  `admin.xyz.dukansphere.com/`           Same tenant xyz admin
  `admin.xyz.dukansphere.com/products`   Tenant xyz admin products
  Unknown tenant hostname                Not-found / inactive tenant response
  Tenant A user opens Tenant B admin     Access denied
  Storefront-only user opens admin       Login or access denied
  Forged tenant header                   Not trusted; backend validates tenant

## 15. Production checklist

-   [ ] Root domain DNS record points to the correct hosting target.
-   [ ] `*.dukansphere.com` wildcard is configured if required.
-   [ ] Nested hostname DNS coverage is configured.
-   [ ] Hosting platform accepts every required hostname.
-   [ ] TLS certificates cover both one-level and nested hostnames.
-   [ ] Reserved tenant slugs are blocked.
-   [ ] Unknown and inactive tenants are handled safely.
-   [ ] Proxy rewrites only intended application routes.
-   [ ] Backend independently verifies tenant membership and
    permissions.
-   [ ] Every tenant-owned database query is scoped by tenant ID.
-   [ ] Cookie scope, CSRF, CORS, and session behavior are tested.
-   [ ] Cross-tenant access tests pass.
-   [ ] DNS and certificate renewal are monitored.

------------------------------------------------------------------------

## Official references

-   Next.js Proxy:
    https://nextjs.org/docs/app/api-reference/file-conventions/proxy
-   Next.js rewrites:
    https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites
-   Vercel domains: https://vercel.com/docs/domains/working-with-domains
-   NestJS Guards: https://docs.nestjs.com/guards
-   MDN Set-Cookie:
    https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie

## Final note

The two admin URL patterns should resolve to one shared admin
application. Keep DNS, hostname routing, tenant lookup, authentication,
authorization, and tenant data isolation as separate responsibilities.
This makes the design easier to test and safer to extend.
