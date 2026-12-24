# Security policy

This policy covers the **Notavia client SDKs** in this repository and the
packages published from them. For the hosted Notavia service and everything else
we ship, see [Report a vulnerability](https://saas-infrastructure.com/security).

## Reporting a vulnerability

Email **security@saas-infrastructure.com**.

Include the affected package and version, a concise impact description,
reproducible steps, and any supporting evidence you can share lawfully. **If you
have seen anyone using the flaw, put that first.**

Please do **not** include unnecessary personal data, access other users' data,
disrupt any service, perform denial-of-service testing, or publicly disclose an
unresolved issue in a way that increases harm.

Do not open a public GitHub issue for a suspected vulnerability.

### What you can expect

| Step | Our target | Counted from |
|---|---|---|
| We confirm we have your report | 3 business days | The report reaching us |
| We tell you the result of our assessment | 7 days | The report reaching us |
| Fix or mitigation, **Critical** | 7 days | The flaw being confirmed |
| Fix or mitigation, **High** | 30 days | The flaw being confirmed |
| Fix or mitigation, **Medium** | 90 days | The flaw being confirmed |
| Fix, **Low** | The next release that ships anyway | No fixed date |

**These are targets, not guarantees, and they are not part of any contract.** We
are a small team with no on-call rota. Business days are Monday to Friday; all
other periods are calendar days. If a flaw is already being used in attacks, we
work on it as soon as we can, ahead of this table.

We set the severity. We start from the CVSS score and adjust it for what the flaw
gives an attacker. A fix or mitigation means one you can get, not that every
application using the SDK has it.

**No paid bug-bounty program is offered.**

The same targets apply to the hosted service. If this file and
[the reporting page](https://saas-infrastructure.com/security) ever disagree, the
page governs.

## Supported versions

The SDKs are released in **lockstep**: every SDK carries the same version and a
release publishes all of them together.

| Version line | Supported |
|---|---|
| 1.0.x | Yes — current |
| < 1.0 | No — pre-release previews, superseded |

Only the **latest released version** receives security fixes. There are no
long-term-support branches, and no backports to earlier minors. If you are on an
older version, the upgrade path is to the latest release.

This is a small-team policy stated honestly rather than an enterprise support
matrix we could not honour.

## Security updates

A security fix ships as a normal patch release across all SDKs. Because releases
are lockstep, a fix in one language advances the version of all of them; an SDK
with no code change in a security release is a version bump only.

Where a vulnerability is in a dependency rather than our own code, the fix is a
dependency bump and ships the same way.

Once a fix is out and users have had a fair chance to install it, we aim to
publish what was wrong, which versions were affected and what to do. We will try
to agree the date with you, and we credit you if you want.

## Scope

**In scope** — anything in this repository and the packages built from it:
credential handling, token minting helpers, TLS and certificate handling, request
signing, webhook signature verification, input validation, and any path where an
SDK could leak an API key or a recipient's data.

**Out of scope** — the hosted Notavia service and its API (report those to the
same address, as described on the reporting page), the public marketing site, and
third-party registries.

## A note on API keys

The SDKs never persist credentials. An API key you pass to an SDK is held in
memory for the lifetime of the client and sent only to the base URL you
configure. The exception is a client's own debug mode, which is off by default and
can print request headers, including the key: do not turn it on in production. If
you find any other code path in this repository that writes a credential to disk,
to a log, or to a host other than the configured base URL, that is a
vulnerability under this policy and we want to hear about it.

## Licence and the hosted service

These SDKs are MIT-licensed. **The MIT licence covers the client code only. It
is not a licence to the hosted Notavia service, and it does not replace or
modify the Terms of Service, Data Processing Agreement, or any order form that
governs your use of the service.** See `LICENSE`.
