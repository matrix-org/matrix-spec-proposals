# MSC4598: Short-term protocol coverage metric

While Complement is worked on to give [MSC4572](https://github.com/matrix-org/matrix-spec-proposals/pull/4572)
the platform it needs to be properly evaluated, there's a need for a shorter-term
solution for measuring protocol coverage in a project. This proposal sketches out
a temporary solution to be used until MSC4572 is more ready for real-world testing.

It is expected that MSC4572 will be adapted based on the learnings of implementing
this proposal in practice.

Like MSC4572, this proposal only applies to server projects for now.


## Proposal

Instead of relying solely on automated test suites, the coverage metric uses human
judgement with guidelines to ensure relative consistency. This can result in one
of five categories of coverage:

* **Not measured** - This is the default state for a project, indicating that
  either coverage was not tested or cannot be tested. Coverage of the protocol
  is unknown.

* **Unsupported** - The project is in development and not recommended for regular
  client use. It may not be possible to use a client with the server.

* **Good** - Encountering missing behaviour is likely, but doesn't completely ruin
  the user's experience of Matrix. Those with high tolerance for bugs would feel
  comfortable running this project.

* **Great** - Users aren't likely to notice which features the project is missing,
  but still might run into a couple snags in their usage. Individual, family, or
  small public server operators would get the most value out of a project in this
  category, especially because they might not need "enterprise" features.

* **Excellent** - The project has a track record of near-perfect compliance with
  the specification, and demonstrates they address discrepancies quickly. Virtually
  any client can connect to the server with no issue.

Projects can move up or down the categories list. To ensure Foundation resources
are not over-spent, projects are only evaluated twice a year at most. Typically,
projects are evaluated in May, December, and when they are first submitted to the
website repo. Foundation staff MAY evaluate projects more often at their discretion
(for example, if a project has been working really hard at getting a 1.0 out, the
Foundation might run the evaluation in an effort to help bump the score up a bit).

There is a notable gap between "great" and "excellent" projects in the above
categories. This is intentional - projects are generally required to implement
the full specification, but doing so is a feat which can take years of effort.
That time commitment can be a challenge for volunteer-run projects, and might
not even be desirable if the project's focus isn't "enterprise" compliance
checkboxes being ticked.

Similarly, some projects might not be interested in having large user bases and
want to remain in the "good" category to appeal to hobbyists. It's acceptable
and welcome for a project to plateau development in any of these categories.
There is zero expectation that every project strives for "excellent" or even
leaves "unsupported" if they don't want to.

When projects are updating or adding themselves to [the website repo](https://github.com/matrix-org/matrix.org),
they MUST self-evaluate against the guidelines below, unless they aren't changing
their validated category. Standards Development (which encompasses the SCT) will
validate the self-evaluation against the same guidelines. Note that running the
project is not a requirement for evaluation, though it may be helpful in some
cases. Standards Development generally will not run a project to evaluate it and
instead use other signals like bug reports, user reviews, etc to make the
determination.

The following guidelines are not meant to be evaluated strictly. It is possible
for a project to "fail" some of the items but still retain the category. The
guidelines instead describe the approximate shape of a project which fits in the
category.

**Unsupported**

* Connecting a client requires manually injecting an access token or credentials
  into the client.

* The project is more than 18 months (~6 releases) behind on spec release support.

* Numerous compatibility issues are identified and unfixed in the project's issue
  tracker.

* The project self-proclaims this category.

* Federation support is missing or broken to the point of not being able to
  participate in a private encrypted room.

* The project does not have a security policy, or fails to coordinate security
  releases affecting other projects

* Any of the following are missing or materially not working for a length of time:

  1. Policy servers (communicating with the room's policy server, not being one)
  2. Server ACLs
  3. Reporting content and users

  The above demonstrate that a project is considering user safety as an important
  part of its design, and is implementing the protocol safely. Without these
  foundational safety features, the project is likely to be banned from use in
  public rooms by communities on Matrix. This trend of demonstrated safety and
  security continues through the other categories.

**Good**

* At least one representative client (see later in this proposal) can log in,
  create a federated encrypted DM, and send both text and media messages which
  can be decrypted by the remote party.

* Any of the following are missing or materially not working for a length of time:

  1. MatrixRTC-powered Calls/VoIP
  2. Typing notifications
  3. Read receipts
  4. Server-side search
  5. Secret storage / key backup
  6. Push notifications
  7. History visibility
  8. Appservices
  9. Ignoring users and invite controls
  10. Event relationships (including threads)

* Many compatibility issues are identified and unfixed in the project's issue
  tracker. The project is making progress towards fixing them, considering their
  development team size and capacity.

* Federation works, but sometimes hits edge cases.

* The project engages with the Foundation's Security team's efforts to improve
  the security of the protocol, including participating in coordinated releases.

  * Interpretation note: Projects are not required to discover security issues
    and do not need to find a coordination room to say hello in. If there's no
    prior or ongoing engagement, evaluators would rely on the *belief* that a
    project would participate if they could. For example, by having a Security
    Disclosure Policy in place.

* Relies on unstable functionality in order to operate.

**Great**

* A representative client from each platform can:

  1. Log in
  2. Create a federated encrypted DM, and send both text and media messages which
     can be decrypted by the remote party.
  3. Browse the room directory of a remote server, and join one of those rooms.
  4. Receive and accept/decline invites.
  5. Restore from key backup.
  6. Verify another new device on the user's account.
  7. Change profile information.
  8. [Attach an email address to their account.](https://spec.matrix.org/v1.19/client-server-api/#adding-account-administrative-contact-information)
  9. Start a call in a room.
  10. Join an already-started call in a room.
  11. Leave a room.
  12. Ban a user from a room.
  13. Report an event to the local homeserver administrator.

* Few compatibility issues are recorded in the project's issue tracker. There's
  evidence that this is because they've been addressed already.

* The project has a reputation within the Foundation's Trust & Safety (T&S) team
  for working correctly in public rooms. Or rather, the project is not known to
  cause frequent issues.

* The project is less than or equal to 4 releases behind on spec release support.
  This is approximately 1 year. Note: a project is unsupported based on time, but
  a project is great based on release count. This is to account for spec releases
  being harder to implement when they could be anywhere between 1 and 6 months
  apart.

**Excellent**

* All functionality of the protocol is implemented. This includes honouring all
  `SHOULD`s in the spec, or clearly documenting why (with appropriate justification)
  the exception was made. `MAY` conditions are not required to be implemented.

  * Author's note: many areas of the spec will need clarification PRs to make
    this kind of condition possible. In the meantime, projects are evaluated as
    close as possible to the intent of the spec. It's expected that the evaluator
    will document why a project is (not) excellent to ensure fairness to other
    projects.

* A compliance suite developed by the Foundation is used and has an appropriately
  high pass rate.

* The project's issue tracker is regularly triaged. Fixes/PRs for spec compliance
  issues are opened, reviewed, and merged quickly.

* All representative clients can be used with the project to their fullest (stable)
  potential. Unstable functionality in clients is not considered in this criteria.

* The project's developers contribute to the specification by authoring MSCs and
  implementing proposals not written by their team. Implementations can be reviewing
  contributed PRs and merging them. MSCs the project's developers write are often
  accepted into the protocol. The project writes (or solicits writing of) spec
  PRs for accepted MSCs they authored.

It is expected that a project aiming for "excellent" will take considerable time
to evaluate, especially by Standards Development.

### Representative clients

Unfortunately, testing that individual endpoints return "the right thing" isn't
as helpful as full integration tests. Users expect their clients to work and be
compatible with their servers, and clients are complex pieces of software which
might get the right thing given to them, but in a way which is unexpected and
non-compliant. Further, popular clients are more likely to be used by an end
user, which raises expectations that those clients work.

Standards Development can adjust which clients are considered "representative"
at any time. While some alignment with the [Featured Clients](https://matrix.org/ecosystem/clients/)
is expected, the list is intended to be a representative sample of the technologies
behind an average public server's typical clients (rust-sdk, Electron, native-to-OS,
etc). To start, the following platforms and clients are used to evaluate a project's
compliance:

**Web**

* Element Web
* Cinny

**Desktop**

* Element Desktop
* Nheko
* Fractal

**Android**

* Element X Android
* FluffyChat

**iOS**

* Element X iOS
* FluffyChat

Evaluators MUST NOT consider client-side bugs or non-compliance as server-side
lack of spec coverage.

### Current evaluations

As of December 4th, 2026, the currently-listed projects received a very cursory
evaluation on where they might fit under the above criteria. Final placement may
differ when landing on the website.

* Synapse - Great, bordering Excellent. While [spec compliance PRs](https://github.com/element-hq/synapse/pulls?q=is%3Apr+state%3Aopen+label%3AA-Spec-Compliance)
  are reviewed with a decently quick turnaround, [spec compliance issues](https://github.com/element-hq/synapse/issues?q=is%3Aissue+state%3Aopen+label%3AA-Spec-Compliance+sort%3Aupdated-asc)
  remain the backlog for a long time without updates. There's also a belief that
  `SHOULD` conditions might not be followed in all cases, and documentation is
  lacking - this would need validation ahead of a formal decision.

* Synapse Pro - Great, bordering Excellent. Having the same core codebase as
  Synapse means the project is evaluated similarly.

* continuwuity - Great, possibly Good. The project does have
[some spec support checkboxes are unchecked](https://forgejo.ellis.link/continuwuation/continuwuity/issues/880),
  but those checkboxes are for relatively unused features. The project doesn't
  appear to rely on unstable functionality. Representative client testing would
  be the determining factor.

* Tuwunel - Unsupported. The project at a minimum does not support policy servers
  completely according to [its own tracker](https://github.com/matrix-construct/tuwunel/blob/b8901152479bea0a4f33fac67d715fea52bca2d0/docs/development/compliance/msc.md?plain=1#L68),
  and [disables support by default](https://matrix-construct.github.io/tuwunel/moderation.html#per-room-policy-delegation-msc4284).

* Conduit - Not Measured. The project's demo homeserver was not operational at
  the time of the test.

* Zendrite - Good, possibly Great. A final determination would come down to
  representative client testing.

* Dendrite - Unsupported. The project self-describes itself as in security
  maintenance mode, and its [README](https://github.com/element-hq/dendrite/blob/main/README.md)
  is inconsistent about whether it should be used.

* Venator - Unsupported. The project self-describes this category.

* Telodendria - Unsupported. The project self-describes this category.


## Potential issues

* Ideally, the Foundation would have reference clients or some other validation
  program than popularity to act as representative clients. Until such a mechanism
  exists though, we need to prevent purpose-built and experimental clients being
  used as rationale for passing a server project evaluation.

* No projects appear to qualify for "Excellent" right now. This is not-great from
  a protocol advertising perspective, but can be explained with copy on the website.
  Namely, a tooltip saying "excellent" is a step before formal certification and
  has a tough set of criteria.

* By putting a human in the loop, projects are subject to bias from whoever does
  the evaluation. To avoid projects having over-/under-inflated categorization,
  and to remove some bias due to evaluation fatigue or past experiences, it's
  recommended that projects are internally evaluated in two ways:

  1. Multiple people in Standards Development independently evaluate the project
     and reach a consensus (by whatever definition) on the final categorization.

     Those same people should be asked to evaluate the remainder of the projects
     in the queue to ensure each project is evaluated as similarly as possible.

  2. Evaluators should always aim to put the project in the highest possible
     category (Excellent) based on available evidence.


## Alternatives

None functionally relevant.


## Unstable prefix

Not required.


## Dependencies

None.
