# Shared Database vs Database per Tenant

## Beginner-Friendly Learning Reference

**Purpose:** Understand the difference between Shared Database and
Database per Tenant using simple shop examples and everyday analogies.
This note focuses on the concepts and trade-offs---not code, SQL, or
database table design.

------------------------------------------------------------------------

## 1. Start with a simple example

Imagine we build one software platform for shop owners.

At first, only a few shops use it:

-   Shop 1
-   Shop 2
-   Shop 3

As the platform becomes popular, more shops join:

-   10 shops
-   100 shops
-   1,000 shops
-   And potentially many more

Now we need to make an important decision:

**Should all shops use the same database, or should every shop have its
own separate database?**

This is the basic question behind Shared Database vs Database per
Tenant.

A **tenant** is simply a customer or business using our software. In
this example, each shop is a tenant.

------------------------------------------------------------------------

## 2. Shared Database Approach

### Analogy: Families living in one apartment building

Imagine an apartment building:

-   Family 1 lives in Apartment 1.
-   Family 2 lives in Apartment 2.
-   Family 3 lives in Apartment 3.

Every family has its own private apartment, but all families live in the
same building.

The building is shared. Each family's private space is separate.

The Shared Database approach follows a similar idea:

-   Shop 1 uses the shared database.
-   Shop 2 uses the same shared database.
-   Shop 3 also uses the same shared database.
-   All other shops use that database too.

**One database is shared by all shops.**

Sharing a database does not mean shops should see each other's
information. Each shop must only be able to access its own data.

### Simple diagram

``` text
             ONE SHARED DATABASE
                     |
        +------------+------------+
        |            |            |
      Shop 1       Shop 2       Shop 3
        |            |            |
     Own data     Own data     Own data

          All shops use the same
              database.
```

### What happens as the business grows?

Whether we have 10 shops, 100 shops, or 1,000 shops, they can continue
using the same shared database. We do not need to create a completely
new database every time another shop joins.

**Main idea: One database, many shops.**

------------------------------------------------------------------------

## 3. Database per Tenant Approach

### Analogy: Every family has its own house

Now imagine a different situation.

Instead of living in one apartment building, every family has its own
separate house:

-   Family 1 has House 1.
-   Family 2 has House 2.
-   Family 3 has House 3.

Each family has its own house and private space.

Database per Tenant follows the same idea:

-   Shop 1 has its own database.
-   Shop 2 has its own database.
-   Shop 3 has its own database.
-   Every new shop gets a separate database.

**Each shop has its own database.**

### Simple diagram

``` text
Shop 1  ------>  Database 1

Shop 2  ------>  Database 2

Shop 3  ------>  Database 3

Shop 4  ------>  Database 4

   ...              ...
```

### What happens as the business grows?

If 1,000 shops join the platform, each shop gets a separate database.
This means we need to create and manage more databases as the number of
shops increases.

**Main idea: One database per shop.**

------------------------------------------------------------------------

## 4. Detailed comparison: Why are they different?

The two approaches may sound similar, but they create different
responsibilities for the company running the SaaS platform.

### 4.1 Infrastructure cost

**Shared Database --- Usually lower cost**

Imagine 1,000 shops are using our platform. In the shared approach, all
of them use the same database infrastructure.

We do not need to provision a new database every time a shop joins. We
manage the shared database and its resources.

This generally means less infrastructure and operational overhead.

**Database per Tenant --- Potentially higher cost**

Now imagine every shop has its own database. With 1,000 shops, we have
1,000 databases to provision and look after.

Those databases do not necessarily need 1,000 separate physical servers.
Many databases can run on the same database server. However, we still
have more databases to configure, monitor, back up, and maintain.

**Simple takeaway:** Shared infrastructure is usually more economical to
start with. Separate databases can add cost and operational overhead as
the number of tenants grows.

### 4.2 Management complexity

**Shared Database --- Easier to manage**

Imagine we want to make an improvement to the database structure used by
every shop.

Because all shops use the same shared database and the same common
structure, we generally make that change once.

We have one shared database environment to monitor and maintain.

**Database per Tenant --- More complex to manage**

Now imagine every shop has its own database.

If we make the same improvement, we need to apply it to all tenant
databases.

For example, if there are 1,000 shop databases, we need a reliable way
to update all 1,000.

What if the update succeeds for 997 shops but fails for 3? We now need
to identify those three databases, fix the problem, and make sure they
are brought up to date.

**Simple takeaway:** One shared database generally means fewer things to
manage. Many separate databases require more coordination and
automation.

### 4.3 Data isolation

**Shared Database --- Logical separation**

Imagine several families live in one apartment building. They share the
building, but each family has its own private apartment.

In a shared database, all shops use the same database, but the
application must keep each shop's information separate.

For example, Shop 1 must only see Shop 1's information. It must not be
able to access Shop 2's information.

The software needs to enforce this separation correctly. If the
application makes a mistake, such as allowing a shop to access another
shop's information, data could be exposed.

**Database per Tenant --- Separate database boundary**

Now imagine every family has its own house.

Shop 1's information is stored in its own database, while Shop 2's
information is stored in another database.

This gives each shop a separate database boundary. A normal query
connected to Shop 1's database will not automatically read Shop 2's
database.

However, separate databases do not remove the need for secure login,
permissions, and correct application behavior.

**Simple takeaway:** Shared Database separates tenants inside the same
database. Database per Tenant gives each tenant a separate database
boundary.

### 4.4 Initial setup and adding a new shop

**Shared Database --- Easier onboarding**

Imagine a new shop owner registers on our platform.

The shared database already exists and is ready to serve shops. We add
the new shop to the platform and allow it to use the existing database.

We do not need to create a separate database just for that new shop.

**Database per Tenant --- More setup for every new shop**

Now imagine the same shop registers, but our platform uses Database per
Tenant.

Before the shop can use the platform, we need to create its database and
prepare it for use. We also need to configure how the application
connects to that database.

So adding a new shop involves more steps.

**Simple takeaway:** Shared Database makes it easier to onboard new
tenants. Database per Tenant requires additional setup for every tenant.

### 4.5 Individual backup and restore

**Shared Database --- Restoring one shop can be difficult**

Imagine Shop 1 accidentally loses some of its information and asks us to
restore yesterday's backup.

But Shop 1, Shop 2, and Shop 3 all use the same database.

If we restore the entire database from yesterday, we might also
overwrite newer changes made by Shop 2 and Shop 3.

We therefore need a more careful process to recover only Shop 1's
information without disturbing the other shops.

This can be complicated, especially when different pieces of information
are related.

**Database per Tenant --- Individual restore is easier**

Now imagine every shop has its own database.

Shop 1's information is stored separately from Shop 2's information.

If Shop 1 needs a restore, we can work with Shop 1's database without
replacing Shop 2's entire database.

This makes individual tenant recovery more straightforward.

We still need proper backups and tested recovery procedures. A separate
database does not create backups automatically.

**Simple takeaway:** When every tenant has a separate database,
restoring one tenant's database is generally easier. In a shared
database, restoring only one tenant's information requires more careful
work.

------------------------------------------------------------------------

## 5. Quick comparison summary

  -----------------------------------------------------------------------
  Factor                  Shared Database         Database per Tenant
  ----------------------- ----------------------- -----------------------
  Infrastructure cost     Usually lower because   Potentially higher
                          tenants share database  because more databases
                          infrastructure.         must be provisioned and
                                                  maintained.

  Management              Generally easier        More complex because
                          because there is one    changes, backups,
                          shared database         monitoring, and
                          structure to manage.    maintenance must cover
                                                  many databases.

  Data isolation          Tenants share a         Each tenant has a
                          database, so the        separate database
                          application must        boundary, providing
                          carefully keep their    stronger separation at
                          data separate.          the database level.

  Initial setup           A new shop can use the  A new shop needs a
                          existing database.      database to be created
                                                  and configured.

  Individual restore      More difficult because  Easier because one
                          shops' data is stored   tenant's database can
                          together; restoring the be restored without
                          whole database may      restoring every other
                          affect everyone.        tenant's database.
  -----------------------------------------------------------------------

These are general tendencies. The actual cost, security, and complexity
depend on how the platform is built and hosted.

------------------------------------------------------------------------

## 6. What if we have 1,000 shops?

### Shared Database

All 1,000 shops continue using the same database.

``` text
              ONE DATABASE
                   |
       +-----------+-----------+
       |           |           |
     Shop 1      Shop 2      Shop 3
       |           |           |
      ...         ...         ...
                   |
                Shop 1000
```

### Database per Tenant

Every shop has its own database.

``` text
Shop 1     ---> Database 1
Shop 2     ---> Database 2
Shop 3     ---> Database 3
  ...             ...
Shop 1000  ---> Database 1000
```

Remember: 1,000 databases do not automatically mean 1,000 physical
servers. Multiple databases can run on the same server or database
cluster.

------------------------------------------------------------------------

## 7. Simple conclusion

Neither approach is automatically right for every application.

**Shared Database** means all shops use one common database. It is
generally easier and less expensive to start with because new shops can
use the database that already exists.

**Database per Tenant** means every shop has a separate database. It
provides a separate database boundary and makes individual tenant
restoration easier, but it requires more setup and ongoing management.

Remember these two sentences:

> **Shared Database: One database for many shops.**

> **Database per Tenant: One separate database for each shop.**

If you understand these two ideas and the five trade-offs above, you
understand the basic difference between the two approaches.
