
> Explains Kubernetes Enhancement Proposals, their structure, lifecycle, examples like dry run and bound service account tokens, and how SIGs manage feature design and graduation

  

As Kubernetes adoption grows, contributors continuously suggest improvements. Kubernetes Enhancement Proposals (KEPs) collect, document, discuss, and manage these ideas in a consistent way — and they track progression through release stages (Alpha → Beta → GA). KEPs are the canonical source for motivation, design, test plans, and graduation criteria for significant changes to Kubernetes.

  

![A presentation slide titled "Standard Procedures" on a dark blue background with four rounded white bars. The bars list steps: "Collect and document ideas," "Identify why they are needed," "Discuss and implement ideas," and "Ensure they go through release cycles: Alpha, Beta, and GA."](https://mintcdn.com/kodekloud-c4ac6d9a/UK3oaG81L_yXeDcP/images/Kubernetes-and-Cloud-Native-Associate-KCNA/Cloud-Native-Architecture/Kubernetes-Enhancement-Proposals/standard-procedures-collect-identify-discuss-release.jpg?fit=max\&auto=format\&n=UK3oaG81L_yXeDcP\&q=85\&s=eeb4e2600e38759e2bf0d776f46fe830)

  

Why consult a KEP?

  

* To learn the rationale behind a change (e.g., why service account tokens moved from automatic Secrets to on-demand tokens).

* To see design decisions, implementation plans, testing strategies, and graduation criteria.

* To find the authoritative record of how a change should behave across versions.

  

If you have an idea for a new feature, an API change, or a security hardening, write a KEP to explain the proposal and invite feedback. The KEP process provides a structured workflow so SIGs (Special Interest Groups) and the community can track development, discuss trade-offs, and ensure consistent implementation.

  

Why KEPs instead of GitHub issues?

  

* KEPs provide a structured, reviewable format that SIGs can approve or reject consistently.

* They support long-lived documentation (goals, non-goals, test plans, graduation criteria) that is hard to maintain in issues.

* Issues are flat and easily proliferate; KEPs give structure for tracking multi-release work and formalizing SIG intent.

  

KEPs are not a replacement for issues or pull requests; they complement them. Use a KEP when a proposal needs design, rationale, test plans, and defined graduation criteria beyond a simple issue.

  

## KEP structure and naming

  

Every KEP follows a naming convention and must be well-documented. Typical KEP sections include:

  

| Section | Purpose |

| - | - |

| Summary | One-paragraph description of intent and impact |

| Goals and non-goals | What the KEP aims to achieve and what it intentionally does not address |

| User stories and use cases | Concrete scenarios illustrating value and behavior |

| Risks and mitigations | Security, compatibility, rollout risks and how to reduce them |

| Design and implementation details | API shape, behavior, data models, performance considerations |

| Test plans | Integration/unit tests, upgrade tests, and test grid requirements |

| Graduation criteria | Feature gates, version milestones, and what constitutes GA |

  

KEPs are organized under SIG directories. SIGs focus on areas like applications, cluster lifecycle, networking, storage, and security. Each SIG maintains a KEP directory where proposals relevant to that SIG are stored and managed.

  

![A dark-themed README/documentation page about certificate signing requests and design details is displayed, with numbered "Story" steps and notes. On the left there's a small inset video or webcam of a man gesturing.](https://mintcdn.com/kodekloud-c4ac6d9a/UK3oaG81L_yXeDcP/images/Kubernetes-and-Cloud-Native-Associate-KCNA/Cloud-Native-Architecture/Kubernetes-Enhancement-Proposals/dark-readme-csr-design-story-webcam.jpg?fit=max\&auto=format\&n=UK3oaG81L_yXeDcP\&q=85\&s=bd09fbc10e9eaf775a02de68af31469e)

  

SIG members vote on whether to accept KEPs. Accepted KEPs then progress through implementation and the defined graduation path (alpha → beta → GA) across releases.

  

## Example: Kubernetes Dry-Run KEP

  

The dry-run feature began as a KEP. It specifies:

  

* Which API verbs and endpoints support dry-run.

* How kubectl should expose the CLI behavior.

* A test plan and graduation criteria.

  

Example test files and code paths referenced by the KEP:

  

```text theme={null}

✓ test/integration/dryrun/dryrun_test.go

✓ pkg/registry/core/service/storage/rest_test.go

✓ staging/src/k8s.io/kubectl/pkg/util/openapi/dryrun_test.go

✓ staging/src/k8s.io/apiserver/pkg/registry/generic/registry/dryrun_test.go

✓ staging/src/k8s.io/apiserver/pkg/endpoints/apiserver_test.go

  

--server-dry-run

--dry-run=true

--dry-run=server

```

  

A simplified Go function from the KEP that parses the `--dry-run` flag:

  

```go theme={null}

func ParseDryRun(dryRunFlag string) (DryRunEnum, error) {

if dryRunFlag == "" {

klog.Warning("The unset value for --dry-run is deprecated and a value will be required in a future version. Must be \"none\"")

// this warning will eventually become a fatal error

}

b, err := strconv.ParseBool(dryRunFlag)

if err != nil { // The flag is not a boolean

switch dryRunFlag {

case "client":

return DryRunClient, nil

case "server":

return DryRunServer, nil

case "none":

return DryRunNone, nil

default:

return DryRunNone, fmt.Errorf("Invalid dry-run value (%v). Must be \"none\", \"server\", or \"client\"", dryRunFlag)

}

}

if b { // flag was a boolean, true indicates client-side dry-run

return DryRunClient, nil

}

return DryRunNone, nil

}

```

  

Note: The KEP documents that an empty `--dry-run` value is deprecated and will require an explicit value in a future release. Pay attention to deprecation warnings and upgrade guidance in the KEP.

  

## Example: Bound Service Account Tokens (KEP 1205)

  

KEP 1205 introduced bound service account tokens and the TokenRequest API to address several security issues:

  

* Non-audience-bound JWTs could be replayed in other contexts.

* Automatically provisioning service account tokens created many Secrets and increased attack surface.

* Long-lived tokens were hard to rotate; stolen tokens could provide prolonged access.

  

The proposal added an on-demand TokenRequest API that issues short-lived, audience-bound tokens. The KEP includes API types, example usage, test plans, and graduation criteria.

  

![A dark-themed GitHub repository page open to a "Kubernetes Dry-run" README with a table of contents. A small inset video of a man speaking appears on the left.](https://mintcdn.com/kodekloud-c4ac6d9a/UK3oaG81L_yXeDcP/images/Kubernetes-and-Cloud-Native-Associate-KCNA/Cloud-Native-Architecture/Kubernetes-Enhancement-Proposals/github-dark-kubernetes-dryrun-readme-video.jpg?fit=max\&auto=format\&n=UK3oaG81L_yXeDcP\&q=85\&s=5a45125f44ba47985df4d0de72cc4ba1)

  

Sample API type excerpts from the TokenRequest KEP:

  

```go theme={null}

type TokenRequest struct {

    Spec   TokenRequestSpec

    Status TokenRequestStatus

}

  

type TokenRequestSpec struct {

    // Audiences are the intended audiences of the token. A token issued

    // for multiple audiences may be used to authenticate against any of

    // the audiences listed. This implies a high degree of trust between

    // the target audiences.

    Audiences []string

  

    // ValidityDuration is the requested duration of validity of the

    // token. The token issuer may return a token with a different validity duration

    // so a client needs to check the 'expiration' field in a response.

    ValidityDuration metav1.Duration

  

    // BoundObjectRef is a reference to an object that the token will be bound to.

    // The token will only be valid for as long as the bound object exists.

    BoundObjectRef *BoundObjectReference

}

  

type BoundObjectReference struct {

    // Kind of the referent. Valid kinds are 'Pod' and 'Secret'.

    // (Other fields omitted for brevity)

}

```

  

The TokenRequest API followed a staged rollout: alpha in v1.10, beta in v1.12, and GA in v1.20 (as the KEP specified).

  

Graduation checklist excerpts from the KEP (feature gates, flags, and client requirements):

  

```text theme={null}

BoundServiceAccountVolume=true

TokenRequest=true

--service-account-issuer

--service-account-signing-key-file

--service-account-key-file

--api-audiences (default to --service-account-issuer)

TokenRequestProjection=true

Go: >= v0.15.7

Python: >= v12.0.0

Java: >= v9.0.0

Javascript: >= v0.10.3

Ruby: master branch

Haskell: v0.3.0.0

```

  

![A dark-themed webpage or document about Kubernetes and JSON Web Tokens with headings like "Summary", "Background", and "Design Details." On the left is a small rounded video overlay showing a bearded man speaking.](https://mintcdn.com/kodekloud-c4ac6d9a/UK3oaG81L_yXeDcP/images/Kubernetes-and-Cloud-Native-Associate-KCNA/Cloud-Native-Architecture/Kubernetes-Enhancement-Proposals/kubernetes-jwt-dark-webpage-video.jpg?fit=max\&auto=format\&n=UK3oaG81L_yXeDcP\&q=85\&s=ae9b04dc7181f54b2918216eae6af51e)

  

## KEP lifecycle

  

KEPs are explicitly tracked through defined lifecycle stages so the community knows the current state and expectations.

  

| Stage | Meaning |

| - | - |

| Provisional | Proposal is authored and the owning SIG accepts that the work should be done |

| Implementable | Approvers have approved the KEP for implementation |

| Implemented | Implementation is completed and merged |

| Deferred | The KEP is not currently being worked on |

| Rejected | Approvers decided not to proceed |

| Withdrawn | Author has withdrawn the KEP |

| Replaced | The KEP has been superseded by another KEP |

  

Each KEP should document the criteria for moving between stages (for example, tests required to move from alpha to beta, or graduation criteria to reach GA).

  

## Resources and further reading

  

* KEP repository: [https://github.com/kubernetes/enhancements](https://github.com/kubernetes/enhancements)

* Kubernetes documentation: [https://kubernetes.io/docs/](https://kubernetes.io/docs/)

* TokenRequest KEP (KEP 1205): [https://github.com/kubernetes/enhancements/tree/master/keps/sig-auth/1205-bound-service-account-tokens](https://github.com/kubernetes/enhancements/tree/master/keps/sig-auth/1205-bound-service-account-tokens)

  

By following KEPs, contributors and users can track the motivation, architectural decisions, test coverage, and version milestones for feature work across the Kubernetes project.