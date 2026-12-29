---
title: Customer Data Isolation
description: How the Hornbill platform keeps each customer's data separate, written for security, risk and compliance teams.
keywords: data isolation, tenant isolation, data segregation, multi-tenant, security, instance, separation between customers
---
# Customer Data Isolation

This paper explains how the Hornbill platform keeps each customer's data separate from every other customer's. It's written for security, risk and compliance teams who are assessing Hornbill.

## Summary

Every Hornbill customer has their own *instance*. An instance is a self-contained set of data with its own database, search indexes and file storage.

Isolation is part of the platform's architecture. It isn't something each application has to add:

* **Nothing works without an instance.** The platform finds a customer's data through the instance that a request belongs to. If there's no valid instance, the request fails.
* **Each customer has their own database.** Customers' records are never mixed in the same tables.
* **The database and search servers enforce the separation too.** Each instance has its own accounts, which have no rights to any other customer's data. If our own code asked for the wrong customer's database, the database server would refuse.
* **Working across instances is the exception.** It's reserved for specific platform management tasks, such as creating an instance.
* **It all runs on a private network that only Hornbill controls.** We run the network ourselves, and customer data can't be reached directly from the internet without going through the firewalls that Hornbill also operates and controls.

## Approaches to Isolation

Cloud services usually keep customers apart in one of two ways. Hornbill combines the strengths of both.

![Diagram comparing three models. Multi-instance gives each customer separate software and separate data. A shared database holds every customer's records together, with software keeping them apart. Hornbill runs one platform and one software version, with a separate database, search indexes and files for each customer.](/_books/esp-fundamentals/security/images/data-isolation-models.svg)

| Model | Where customers are separated | Main trade-off |
|:---|:---|:---|
| **Multi-instance** | Each customer has their own copy of the software and data | Strong isolation, but customers can end up on different versions, which makes updates and security fixes slower to deliver |
| **Shared database** | Customers share the same tables, and the software filters the records | Efficient, but separation often depends on every query being written correctly |
| **Hornbill** | Customers share a platform, but each has their own database, search indexes and files | Strong data isolation, with every customer on the same maintained version |

Isolation on Hornbill is logical, not physical. Customers share infrastructure, and one database server can host several customers' databases. The controls described here keep them apart.

## How a Request Reaches Your Data

Every request for customer data follows the same path, whether it comes from a person, an integration or an automated task.

![Diagram of a request from a customer A user. An instance context is created, then a security context inside it, and platform code runs inside both. The code can only reach customer A's database, search indexes, files and cache. Customer B's data is not reachable from it.](/_books/esp-fundamentals/security/images/data-isolation-request.svg)

1. **The request arrives.** It has to say which instance it's for.
1. **The platform creates an instance context.** If the instance isn't valid, the request goes no further.
1. **The platform creates a security context.** This identifies the account making the request. A session belongs to one instance and isn't valid on another.
1. **The code runs.** It works inside both contexts, and can only reach that instance's data.

## How the Code Enforces Isolation

Isolation doesn't depend on developers remembering a rule. It comes from the way the platform's code is built, using two *contexts* that travel with the work.

![Diagram of two nested contexts. The instance context is the outer boundary and answers whose data this is. The security context is inside it and answers who is asking and what they can do. Platform code runs inside both, and reaches only that instance's database, search, files and cache.](/_books/esp-fundamentals/security/images/data-isolation-contexts.svg)

### Instance Context

The instance context answers the question **"Whose data is this?"** It holds the locations and credentials for one instance's data, and nothing about any other customer's.

Code that works with customer data needs an instance context before it can reach anything:

* A **database connection** takes its server, database name and account from the instance context.
* A **search** takes its index names and account from it.
* A **file location** is built from it.
* A **cache connection** is made for the instance it identifies.

If the instance context is missing, the code has nothing to connect to and the operation fails.

### Security Context

The security context answers the question **"Who is asking, and what can they do?"** It identifies the account behind a request, along with its rights.

A security context can't be created without an instance context. This isn't a convention that developers are asked to follow: code that tries to create one without the other won't compile. Every security context therefore belongs to one instance, and rights on one instance mean nothing on another.

Requests from people and integrations run in the security context of the account they signed in with. Automated tasks that need a security context use a system account. See [Security Context](/esp-fundamentals/security/user-accounts#security-context).

### Why Two Contexts Matter

The two contexts do different jobs:

| Context | What it controls | What it prevents |
|:---|:---|:---|
| **Instance context** | Which customer's data the code can reach | One customer reaching another customer's data |
| **Security context** | What an account can see and do within that instance | People going beyond their rights in their own organization |

Even an administrator with full rights is limited to their own instance, because those rights only exist inside it.

This makes the safe way of working the normal way of working. A developer who follows the platform's standard patterns gets isolation automatically, and code that works across instances is unusual enough to stand out in a review. The database and search servers then check access again, as described in the next section.

## Isolation in Each Layer

| Layer | What each instance has | Enforced by the platform | Also enforced by a separate server |
|:---|:---|:---:|:---:|
| **Database** | Its own database and accounts | Yes | Yes |
| **Search** | Its own indexes and account | Yes | Yes |
| **Files** | Its own storage area and access key | Yes | No |
| **Cache** | Its own entries | Yes | No |

### Database

Each instance has its own database and three accounts of its own. All three only have rights to that instance's database, and each task uses the one with the least privilege it needs:

* **Read-only**, for queries that don't change data, including those sent to replica servers.
* **Read/write**, for everyday transactions.
* **Administration**, for setup and for changes to the database structure.

For efficiency, database connections are reused. Before a connection is used for a different instance, it has to sign in again with that instance's account.

### Search

Each instance has its own search indexes, and its own account that can only search and update those indexes. Applications can't query the search servers directly. They use a Hornbill service that adds the instance to every index name.

### Files

Attachments, images and documents are held in a separate storage area for each instance, which the platform locates through the instance context. Secure links to files are encrypted with a key that belongs to the instance, and only work for the session they were created for.

Within a storage area, each file is identified by a strong fingerprint of its content. This avoids storing the same file twice for one customer. Files are never shared between customers, even if they're identical.

### Cache

The platform keeps some data in memory to improve performance. Each entry is stored under its instance, so a request can only read entries that belong to its own instance.

## Our Private Network

The controls above keep customers apart from each other. Around them is another boundary, which protects the platform from the outside: a secure private network that Hornbill, and only Hornbill, controls.

This isn't a virtual network rented from a public cloud provider. We run Hornbill on dedicated infrastructure that we manage ourselves, so there's no cloud provider's network layer shared with other companies:

* **We control and run the network.** That includes the firewalls, gateways, switches and cabling in each of our private networks.
* **We control physical access.** Nobody can reach the equipment without access to our racks.
* **We watch for changes.** All devices, ports and connections on the network are monitored.
* **There's no direct way in from the internet.** The platform's live databases, search servers, file storage and cache can't be reached from outside. Requests have to come through the firewalls that Hornbill operates and controls, and then through our front-end servers. If you choose to use [Direct Database Access](/esp-fundamentals/core-capabilities/direct-database-access), you connect to a separate copy of your own data, not to the live database.

Connections between your users and Hornbill are encrypted using HTTPS with TLS 1.2 or 1.3. This encryption ends at the edge of the private network, where Hornbill's services communicate with each other. See [data-transfer security](/hornbill-cloud/faqs) and [Data Centers](/hornbill-cloud/data-centers).

## What Happens if Something Goes Wrong

No software is free of faults, so we designed the platform so that a single mistake shouldn't expose another customer's data.

![Diagram of two database requests that both use customer A's account. The first asks for customer A's database and is allowed. The second, caused by a software fault, asks for customer B's database and is refused by the database server.](/_books/esp-fundamentals/security/images/data-isolation-blocked.svg)

| If this happened | What would stop it |
|:---|:---|
| A request doesn't identify an instance | The request fails, because there's no data location to use |
| A user changes the instance in a web address | Their session isn't valid on the other instance |
| A query names another customer's database | The database server refuses, because the account has no rights to it |
| A search names another customer's index | The search server refuses, because the account has no rights to it |
| Someone obtains a secure file link | The link doesn't work without the session it was created for |

## Access Across Instances

### Platform Management

Some tasks involve more than one instance. Creating or removing an instance needs separate administrative credentials, which are used only by our management tools. Routine background tasks, such as removing expired data, work through instances one at a time. Each step uses that instance's own context.

### Hornbill Staff

Our Cloud team can access the servers that run the service. Our policy requires authorization from your nominated contacts before they access your instance's data, and server access is logged and reviewed. See [who has access to your data](/hornbill-cloud/faqs) and [Operations](/hornbill-cloud/iso/operations#access).

### Sharing You Choose

Some features let you share data outside your instance, and none of them are used unless you choose them:

* [Multi-client capabilities](/esp-fundamentals/core-capabilities/multi-client-msp) let a managed service provider work on a client's instance. Both parties have to authorize each agent.
* [Direct Database Access](/esp-fundamentals/core-capabilities/direct-database-access) gives you a read-only copy of your own data for reporting.
* Integrations send data to the services you connect.

## Mapping to Security Standards

Hornbill's information security management system is certified to ISO/IEC 27001 and ISO/IEC 27018. You can see the certificates in [About ISO](/hornbill-cloud/iso/about-iso).

The table shows how the design relates to the controls that security teams most often ask about. Apart from the two certifications above, it's our own mapping and not a claim of certification.

| Standard | Control | How the design addresses it |
|:---|:---|:---|
| [NCSC Cloud Security Principles](https://www.ncsc.gov.uk/collection/cloud/the-cloud-security-principles/principle-3-separation-between-customers) | Principle 3: Separation between customers | Separate databases, search indexes and file storage, reached only through an instance context |
| ISO/IEC 27001:2022, Annex A | 5.15 Access control<br>8.3 Information access restriction | Access depends on both the instance and the user's rights |
| ISO/IEC 27001:2022, Annex A | 8.2 Privileged access rights | Separate administrative credentials, used only by management tools |
| ISO/IEC 27017 | Segregation in virtual computing environments (8.35 in the 2026 edition, CLD.9.5.1 in the 2015 edition) | Each customer's data is separated from other customers' in every layer |
| [CSA Cloud Controls Matrix v4](https://cloudsecurityalliance.org/research/cloud-controls-matrix) | IVS-06 Segmentation and Segregation | Customer access is separated by instance, and restricted from other customers |
| [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) | AC-4 Information Flow Enforcement | The instance context decides where a request can read or write |
| NIST SP 800-53 Rev. 5 | AC-6 Least Privilege | Separate read-only, read/write and administration accounts for each database |
| NIST SP 800-53 Rev. 5 | SC-4 Information in Shared System Resources | Reused database connections sign in again for each instance, and cache entries are kept per instance |

## Common Questions

### Is my data in the same database as other customers' data?

No. Each customer has their own database. Several databases can be hosted on the same server, but each one can only be used by its own instance's accounts.

### Can a user on another customer's instance see my data?

No. Their session is only valid on their own instance, and that instance's accounts have no rights to your database or search indexes.

### Is my data encrypted with its own key?

Data is encrypted at rest with AES-256, using keys that belong to each server and not to each customer. Encryption protects against physical access to the storage. Isolation between customers comes from the controls described in this paper. See [data encryption](/hornbill-cloud/data-storage#data-encryption).

### Can other customers see my logs?

No. Customers can only see logs for their own instance. Logs from shared infrastructure aren't available to customers. See [customer access to logs](/hornbill-cloud/iso/operations#customer-access-to-logs).

### How are backups protected?

Nightly backups are held in individual encrypted archives. See [backups](/hornbill-cloud/iso/operations#backups).

### Where is my data stored?

It stays in the region your instance belongs to. See [Multi-Region Deployment Strategy](/esp-fundamentals/in-the-cloud/multi-region).

### Is the isolation independently tested?

External security companies test our services at least once a year, and the results are available on request. See [our security FAQs](/hornbill-cloud/faqs).
