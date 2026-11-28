# Platform Factory

A design for organising a company's developer platform across git repos by
one rule: a change stays in the team's repo unless someone outside the team
must approve it, and every review rule is backed by an admission rule in the
cluster. A reference build on Google Cloud (GKE, Argo CD, Config Connector,
Kyverno) tests it as a pre-registered experiment: claims are written down
before each milestone and graded in public after it, misses included. It is
for platform engineers and architects designing a platform that several teams
ship through. It is not a product to install.

Designed by **Ronak Patel**
([ORCID 0009-0002-3753-2193](https://orcid.org/0009-0002-3753-2193),
[thecloudgeek LLC](https://github.com/thecloudgeek)). Built, tested and
graded with AI coding agents under his direction; M4's human reviewer is his
own second account ([how](#how-this-was-built)).

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22848132.svg)](https://doi.org/10.5281/zenodo.22848132)

## Status, 2026-11-28

| Milestone | When | Built | Grades |
|---|---|---|---|
| [M1 Spine](docs/build-log/m1-spine.md) | closed 2026-08-28 | Terraform layer 0, GKE, Argo CD; rebuilt between sessions | 3 HELD, 2 deferred |
| [M2 Paved road](docs/build-log/m2-paved-road.md) | closed 2026-09-17 | A tenant from one file; a database declared beside the Deployment | 2 HELD, 3 ADJUSTED, 1 not attempted |
| [M2b Engine swap](docs/build-log/m2b-engine-swap.md) | closed 2026-10-31 | Config Connector in place of Crossplane | 6 HELD, 1 ADJUSTED, 1 not run |
| [M3 Approval boundary](docs/build-log/m3-approval-boundary.md) | closed 2026-11-03 | A routes repo with security review, Kyverno admission rules, GKE Gateways | 2 HELD, 5 ADJUSTED, 1 PARTIAL, 1 NOT REACHED |
| M4 Factory slice ([ADR-0024](docs/adr/0024-the-ladder-on-one-ci-only-change-class.md)) | pre-registered 2026-11-11, tag `m4-preregistered` | An AI agent earning merge rights for one change class. Controls built and probed; agent run not started | 8 claims, ungraded |

Of 34 claims, 24 are graded: 13 HELD (five scoped in the register), 9
ADJUSTED (held only after a design change), 1 PARTIAL, 1 NOT REACHED, none
WRONG. The other ten are M4's eight, C-25 (its subject was removed by
ADR-0017) and C-32 (its test did not run)
([scoreboard](docs/build-log/claims-register.md#scoreboard),
[glossary](docs/GLOSSARY.md)).

**New here?** Take the [reading path](#a-reading-path),
[try it without a cloud account](docs/TRY-IT.md), or
[say where it is wrong](#feedback).

## How this was built

One maintainer, with AI coding agents: Claude Code sessions, under his
direction, wrote much of the code and the documents (the design docs, the
ADRs and the claims register among them), ran the tests and graded the
claims. The build logs call such a session "the maintainer's delegate". On
2026-11-28, 258 of 273 non-merge commits on the default branches of the org's
14 repos carried a `Co-Authored-By` trailer naming a Claude model (counted
with `git log --format=%B`). The sessions use the maintainer's GitHub account,
so the history does not separate his acts from theirs. A separate model
instance re-checked M3's grades. M4's "listed human" reviewer is the
maintainer's second account, not a second person.

So nothing here shows separated duties or independent review. Where one
person on both sides of a rule limits what a test can show, the highest grade
it could get (a ceiling) was fixed before the run
([ADR-0020](docs/adr/0020-a-failed-test-is-graded-without-abandoning-the-design.md)).
Five of M3's nine grades sit at their ceiling, and seven of M4's eight claims
have a ceiling.

## The pattern in five sentences

1. **Git is the source of truth; Kubernetes is the control plane.** Terraform
   bootstraps what the control plane cannot create, at a declared boundary.
2. **The repo boundary is the approval boundary.** A change leaves the team's
   repo only when its approver is someone else.
3. **Developers declare intent in their own repo.** A `claims.yaml` beside
   the service's code asks for a database; the platform renders it into
   Config Connector resources through its own Helm charts, and a closed schema
   and admission policy hold the guardrails (ADR-0017).
4. **The edge is config, not tickets.** A route's folder in `edge-config`
   decides its review (security approves `external/`), and Kyverno refuses
   edge objects from tenant namespaces.
5. **Knowledge is treated like code.** Built so far: one release-pinned skill
   and a check that flags it stale. The question bank is designed, not built.

## What "pre-registered" means here

Claims enter the append-only [register](docs/build-log/claims-register.md)
before a milestone's first build command, with one exception: C-23 was added
on 2026-08-06, five days into M1, and graded at M1's close. What you can check
without trusting the author:

- **M3, to the minute, by GitHub's clock.** The readiness note merged at
  2026-10-27 20:30Z (concept #39), and the first M3 pull request,
  edge-config#6, was opened at 20:52Z. The
  [GitHub release](https://github.com/platform-factory/platform-factory-concept/releases/tag/m3-preregistered)
  and the Software Heritage save request came later, at 2026-10-29 05:31Z:
  seven minutes before that pull request merged and ten before the first test
  pull request (the entry's
  [Archive](docs/build-log/m3-approval-boundary.md#archive)).
- **M4, to the minute.** The readiness note merged at 2026-11-12 01:22Z
  (2026-11-11 in the register's dating; concept #45), and its
  [GitHub release](https://github.com/platform-factory/platform-factory-concept/releases/tag/m4-preregistered)
  was published at 01:23Z. The first M4 repo, `m4-probe`, was created on
  GitHub at 06:13Z. As the note says, a prototype of the test queue ran
  locally before the tag. The note puts the Software Heritage identifiers at
  the head of M4's entry, which is not written yet.
- **M2b, to the day:** GitHub dates its claims' pull requests 2026-09-23 and
  2026-09-24; its first build commits are dated 2026-09-27.
- **M1 and M2, not from outside:** the first 22 claims are dated 2026-07-31,
  but the earliest third-party copy is from 2026-09-19, after both closed
  ([#33](https://github.com/platform-factory/platform-factory-concept/issues/33)).

## What this does not show

As of 2026-11-28:

- **Separated duties.** One person holds every role. Outside M4's throwaway
  test repo (`m4-probe`), only `edge-config`'s `external/**` and `.github/**`
  and `factory-controls`' `classes/**` require an approval, and the same
  person gives it.
- **A portable engine.** It is GCP-only. ADR-0017 argues the arrangement would
  carry to another cloud; nothing here tests that.
- **A running system.** The cluster is torn down between sessions on purpose.
- **Hostile-tenant isolation.** Tenants are separated against accidents, not
  attackers ([tenant model](docs/design/platform-pattern.md#the-tenant-model)).
- **M4's result.** The agent has not run.
- **Raw evidence.** M2b's and M3's raw files hold IAM policies and are not
  published; the entries quote what they use.

## The repos

| Repo | Holds | State |
|---|---|---|
| [platform-factory-concept](https://github.com/platform-factory/platform-factory-concept) | Design, 24 ADRs, register, build logs | built |
| [platform-bootstrap](https://github.com/platform-factory/platform-bootstrap) | Terraform layer 0, rebuild script | built |
| [platform-config](https://github.com/platform-factory/platform-config) | Argo CD app-of-apps, platform charts | built |
| [platform-roles](https://github.com/platform-factory/platform-roles) | The engine's custom roles | built |
| [systems](https://github.com/platform-factory/systems) | One file per tenant | built |
| [edge-config](https://github.com/platform-factory/edge-config) | Every route | built |
| [svc-hello](https://github.com/platform-factory/svc-hello) | Example service; M4's target | built |
| [svc-ledger](https://github.com/platform-factory/svc-ledger) | Second tenant | placeholder tenant |
| [svc-onboard](https://github.com/platform-factory/svc-onboard) | Third tenant, offboarded | placeholder tenant |
| [template-service](https://github.com/platform-factory/template-service) | Service template | scaffold |
| [platform-knowledge](https://github.com/platform-factory/platform-knowledge) | Knowledge as code: one skill | scaffold, one skill built |
| [factory-controls](https://github.com/platform-factory/factory-controls) | M4's controls | built, not switched on |
| [m4-probe](https://github.com/platform-factory/m4-probe) | M4's throwaway test repo | probe |
| [.github](https://github.com/platform-factory/.github) | Org profile, ruleset records | org files |

## A reading path

About 37 minutes:
[glossary](docs/GLOSSARY.md) (5),
[the platform pattern](docs/design/platform-pattern.md) (9),
[ADR-0001](docs/adr/0001-repo-boundary-is-approval-boundary.md) and
[ADR-0008](docs/adr/0008-build-phase-is-a-preregistered-experiment.md) (3),
[ADR-0020](docs/adr/0020-a-failed-test-is-graded-without-abandoning-the-design.md) (6),
[the scoreboard](docs/build-log/claims-register.md#scoreboard) (5),
[M3's grades](docs/build-log/m3-approval-boundary.md) and
[Surprises](docs/build-log/m3-approval-boundary.md#surprises) (6),
[ADR-0007](docs/adr/0007-autonomy-ladder.md), the ladder M4 tests (3).
The rest is reference.

## Try it without a cloud account

[docs/TRY-IT.md](docs/TRY-IT.md) runs the repos' checks offline and shows what
one tenant file renders to. A full GCP build is estimated at about $0.50 an
hour while the cluster is up (ADR-0009). The figure has not been measured:
C-32's test did not run.

## Feedback

Use [Discussions](https://github.com/platform-factory/platform-factory-concept/discussions).
Three questions worth answering:

1. Take a change your team shipped last month: which repo would the rule put
   it in, and where does the rule give the wrong answer?
2. Which grade is too generous, and what test would you have registered?
3. Would your security team accept a folder plus an admission rule in place of
   a ticket?

Defects are issues on the repo concerned, with one exception: until M4
closes, `svc-hello`, `factory-controls`, `platform-knowledge` and `m4-probe`
take no outside issues, comments or pull requests, so that nothing from
outside changes the run being measured. Put anything about them in
Discussions. Security reports go privately
([SECURITY.md](https://github.com/platform-factory/.github/blob/main/SECURITY.md)).
See [CONTRIBUTING.md](https://github.com/platform-factory/.github/blob/main/CONTRIBUTING.md).

## Citing and archives

Cite [10.5281/zenodo.22848132](https://doi.org/10.5281/zenodo.22848132)
([CITATION.cff](CITATION.cff)). Zenodo holds one version, `m2-close`
(2026-09-19); the four later releases are not on Zenodo.
[Software Heritage](https://archive.softwareheritage.org/) also archives this
repo; the M3 entry records the save made at `m3-preregistered`.

Until 2026-09-19 this repo was `github.com/thecloudgeek/platform-factory`.
Its commit dates survived the move; its commit ids were rewritten before it
([#33](https://github.com/platform-factory/platform-factory-concept/issues/33)).

## Provenance

A from-scratch, generic pattern: no client or employer code, config, or data.
It is not written for any one industry.

## License

Apache-2.0; keep the attribution in [NOTICE](NOTICE).
