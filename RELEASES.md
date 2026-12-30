<!-- RELEASES.md -->

# Release Policy

ActiveAdmin React uses capability-gated Semantic Versioning. There are no calendar
commitments: quality gates, Rodeo dogfooding, community feedback, and ActiveAdmin 4
maturity determine when a release is ready.

## Pre-1.0 versions

Development uses ordinary `0.MINOR.PATCH` versions. The first integrated dogfooding
prerelease was `0.1.0.alpha1`; subsequent ordinary pre-1.0 development does not use
`alpha`, `beta`, or `rc` suffixes.

- Increment MINOR and reset PATCH to zero for new capabilities, meaningful API evolution,
  and documented breaking changes while the public API remains unstable under Semantic
  Versioning's `0.y.z` rules.
- Increment PATCH within the current MINOR line for fixes and small backward-compatible
  improvements.

## Choosing changes from real-world use

Start using the gem in Rodeo and Showcase as soon as the relevant feature is
available. Use the problems those applications encounter to guide improvements.

- Before implementing a change, open a focused issue with a concrete example
  from a host application, a community report, or an upstream change. Describe
  the current workaround, who would benefit, and how to verify the fix.
- Keep application-specific UI and business rules in the host. Add a shared
  component, asset adapter, testing helper, or Arbre shortcut when the issue
  demonstrates a reusable need. For example, document a host's Vite setup
  before introducing an adapter to handle repeated configuration across hosts.
- Keep instrumentation independent of any monitoring vendor. Introduce a
  framework-neutral API only when a concrete use case requires it.
- Track ActiveAdmin 4 and Arbre releases. Propose broadly useful fixes upstream
  and expand compatibility when a release or a consumer demonstrates the need.
- Document new components and adapters and test them in a host application.
  Apply the pre-1.0 version rules above and explain any breaking change and
  migration steps in the release notes.

## Major-release stabilization

Reserve `alphaN`, `betaN`, and `rcN` suffixes for an explicitly authorized major-release
stabilization train. For the eventual path to `1.0.0`, begin that train only when Rodeo
dogfooding indicates that the Ruby API, JavaScript adapter protocol, security guidance,
packaging, and compatibility policy are ready to stabilize. Prerelease numbers start at
1 and have no leading zeroes. Publish `1.0.0` only after the authorized stabilization
phases are complete and only release-blocking defects remain.

Authorization of a major-release train includes reviewed updates to the tag guard,
workflow trigger, and protected `release` environment. The current executable policy
admits ordinary `v0.MINOR.PATCH` tags and the previously authorized future
`v1.0.0.rcN` shape; it does not admit suffixed `0.x` tags.

The stable release guarantees an Arbre-native mounting API, deterministic React lifecycle,
documented React and ActiveAdmin compatibility, Action Cable-friendly asynchronous
integration, engine contribution contracts, CSP/CSRF guidance, and semantic versioning for
public APIs.

## Release mechanics

1. Merge the entire reviewed stack into `master`.
2. Ensure CI is green at the exact release commit.
3. Update `ActiveAdmin::React::VERSION` and release notes.
4. Tag an ordinary pre-1.0 release as exactly `v0.MINOR.PATCH`. Use `.alphaN`, `.betaN`,
   or `.rcN` only for an explicitly authorized major-release stabilization train. Numeric
   components and prerelease counters have no leading zeroes.
5. Let GitHub Actions publish through RubyGems Trusted Publishing and the `release`
   environment.
6. Verify the gem is installable and its provenance is visible on RubyGems.org.
7. Create or complete the corresponding GitHub Release.

Never publish from an unreviewed working tree or store a long-lived RubyGems API key when
Trusted Publishing is available.

## RubyGems propagation

After publication, the read-only **Verify RubyGems propagation** job checks the
tagged version using a pinned commit of [scarver2/rubygems-await](https://github.com/scarver2/rubygems-await/commit/19d4b44ffc88a781c6fa82a9cac3a42e7b9a534b).
If this check fails, confirm the version on RubyGems and rerun only the failed
job. Leave the tag and the successful publish job intact.

The fork addresses [Bundler 4.1 compatibility](https://github.com/segiddins/rubygems-await/issues/223).
Once an upstream gem containing the fix is released, verify it against an
already published version on Ruby 4.1. Then remove the `await_release` job and
the `await-release: false` override together, and update the workflow specs.

—
Stan Carver II
Made in Texas 🤠
https://stancarver.com
