<a id="releases-python"></a>
# Releases (Python)

This guide provides Python-specific release commands and workflows.
For language-neutral release principles, see the
[release guide](releases.md).

The project follows [semantic versioning](https://semver.org/) for releases.

<a id="release-process"></a>
## Release Process

<a id="alpha-checkpoint"></a>
### Alpha Checkpoint

For automated alpha checkpoint releases on the primary development branch
(`master`):

1.  **Pre-Release Quality Check**: Run local quality assurance to catch
    issues early:

        git status && git pull origin master
        hatch --env develop run linters
        hatch --env develop run testers
        hatch --env develop run docsgen

    Also, ensure that at least one news fragment exists under
    `.auxiliary/data/towncrier`.

2.  **Changelog Generation**: Run Towncrier to update the changelog with
    the current version:

        hatch --env develop run towncrier build --keep --version $(hatch version)
        git commit -am "Update changelog for v$(hatch version) release."

3.  **Quality Assurance Phase**: Push commits and monitor the QA workflow:

        git push origin master

    Wait ~10 seconds for GitHub to trigger the workflow, then identify
    the correct run with `gh run list --workflow=qa --limit=5` —
    compare run creation time against your push time (`date --utc`)
    and monitor only a run created AFTER the push:

        gh run watch <qa-run-id> --compact --interval 30 --exit-status

    On nonzero exit, fetch failed logs (`gh run view <qa-run-id>
    --log-failed`) and stop for human direction if the workflow failed.

4.  **Alpha Release Deployment**: Only after QA passes, tag and push:

        git tag -m "Alpha checkpoint v$(hatch version)." v$(hatch version)
        git push --tags

    Monitor the release workflow the same way (`gh run list
    --workflow=release ...`, `gh run watch ... --exit-status`),
    again verifying the run postdates the tag push.

5.  **Post-Release Cleanup**: Clean up news fragments and bump to the
    next alpha:

        git rm .auxiliary/data/towncrier/*.rst
        git commit -m "Clean up news fragments."
        hatch version alpha
        git commit -am "Start of development for release $(hatch version)."
        git push origin master

<a id="pre-release-quality-check"></a>
### Pre-Release Quality Check

Run local quality assurance before any release process:

    git status && git pull origin master
    hatch --env develop run make-all

Also, ensure that at least one news fragment exists under `.auxiliary/data/towncrier`.

<a id="initial-release-candidate"></a>
### Initial Release Candidate

1.  **Branch Setup**: Checkout `master` branch and ensure it's up to date:

        git checkout master
        git pull origin master

2.  **Create Release Branch**: Checkout new release branch:

        git checkout -b release-<major>.<minor>

3.  **Version Bump**: Bump alpha to release candidate and commit:

        hatch version rc
        git commit -am "Version: $(hatch version)"

4.  **Push Branch and Quality Assurance**: Record the branch and commit, push, and monitor only the QA push run for that exact commit:

        branch="release-<major>.<minor>"
        sha="$(git rev-parse HEAD)"
        git push -u origin "$branch"

    Wait ~10 seconds for GitHub to trigger the workflow, then positively
    select the QA push run for that branch and commit (time is only a
    secondary check, never identity):

        gh run list --workflow=qa --branch "$branch" --event push --commit "$sha" --limit 5 --json databaseId,headSha,headBranch,event,status,conclusion,url

    Stop for human direction on a missing or ambiguous match, a query
    error, or any run whose head SHA, branch, or event does not match
    the pushed commit. Watch the selected run:

        gh run watch <qa-run-id> --compact --interval 30 --exit-status

    Then verify the watched run explicitly before proceeding:

        gh run view <qa-run-id> --json status,conclusion,headSha,headBranch,event

    Require status completed and conclusion success with head SHA, branch,
    and push event matching the pushed commit. On nonzero exit, a failed
    verification, or a mismatched run, fetch failed logs (`gh run view
    <qa-run-id> --log-failed`) and stop for human direction.

5.  **Tag Release Candidate**: Only after QA passes, record the tag, create it on the verified commit, verify it, and push only its full ref:

        tag="v$(hatch version)"
        git tag -m "Release candidate v$(hatch version)." "$tag" "$sha"

    If tag creation fails (for example, the tag already exists on an
    older commit), stop for human direction. Do not run the push line.
    An existing tag is reused only on explicit direction, and only after
    verifying it already resolves to the QA-verified SHA. Establish the
    tag target before pushing:

        test "$(git rev-parse "$tag^{commit}")" = "$sha"

    If the tag does not resolve to the QA-verified SHA, stop for human
    direction. Push only the intended tag ref:

        git push origin "refs/tags/$tag"

    If the push fails, stop for human direction before advancing.

6.  **Setup Next Development Cycle**: Return to `master` and prepare for next version:

        git checkout master
        hatch version minor,alpha
        next_release="$(hatch version | sed 's/a[0-9]*$//')"
        git commit -am "Start of development for release ${next_release}."
        git tag -m "Start of development for release ${next_release}." "i${next_release}"
        git push origin master --tags

<a id="final-release"></a>
### Final Release

1.  **Branch Setup**: Checkout and update the release branch:

        git checkout release-<major>.<minor>
        git pull origin release-<major>.<minor>

2.  **Version Finalization**: Bump release candidate to final release:

        hatch version release
        git commit -am "Version: $(hatch version)"

3.  **Changelog Generation**: Run Towncrier to build final changelog:

        hatch --env develop run towncrier build --keep --version $(hatch version)
        git commit -am "Update changelog for v$(hatch version)."

4.  **Push Branch and Quality Assurance**: Record the branch and commit, push, and monitor only the QA push run for that exact commit:

        branch="release-<major>.<minor>"
        sha="$(git rev-parse HEAD)"
        git push origin "$branch"

    Wait ~10 seconds for GitHub to trigger the workflow, then positively
    select the QA push run for that branch and commit (time is only a
    secondary check, never identity):

        gh run list --workflow=qa --branch "$branch" --event push --commit "$sha" --limit 5 --json databaseId,headSha,headBranch,event,status,conclusion,url

    Stop for human direction on a missing or ambiguous match, a query
    error, or any run whose head SHA, branch, or event does not match
    the pushed commit. Watch the selected run:

        gh run watch <qa-run-id> --compact --interval 30 --exit-status

    Then verify the watched run explicitly before proceeding:

        gh run view <qa-run-id> --json status,conclusion,headSha,headBranch,event

    Require status completed and conclusion success with head SHA, branch,
    and push event matching the pushed commit. On nonzero exit, a failed
    verification, or a mismatched run, fetch failed logs (`gh run view
    <qa-run-id> --log-failed`) and stop for human direction.

5.  **Release Tag**: Only after QA passes, record the tag, create it on the verified commit, verify it, and push only its full ref:

        tag="v$(hatch version)"
        git tag -m "<description>" "$tag" "$sha"

    If tag creation fails (for example, the tag already exists on an
    older commit), stop for human direction. Do not run the push line.
    An existing tag is reused only on explicit direction, and only after
    verifying it already resolves to the QA-verified SHA. Establish the
    tag target before pushing:

        test "$(git rev-parse "$tag^{commit}")" = "$sha"

    If the tag does not resolve to the QA-verified SHA, stop for human
    direction. Push only the intended tag ref:

        git push origin "refs/tags/$tag"

    If the push fails, stop for human direction before monitoring or
    advancing.

6.  **Monitor Release**: Identify the release workflow run for the exact pushed tag ref and require its successful completion before cleanup:

        gh run list --workflow=release --branch "$tag" --event push --commit "$sha" --limit 5 --json databaseId,headSha,headBranch,event,status,conclusion,displayTitle,url

    Stop for human direction on a missing or ambiguous match or a query
    error. A run matching only SHA and push event is not sufficient: two
    tags can point at the same commit, so an older tag's green run must
    never authorize this cleanup. Watch the selected run:

        gh run watch <release-run-id> --compact --interval 30 --exit-status

    Then verify the tag identity explicitly from the run itself:

        gh run view <release-run-id> --json status,conclusion,headSha,headBranch,event,displayTitle

    Require status completed and conclusion success with head SHA and push
    event matching the tagged commit, plus positive tag evidence: headBranch
    equals the pushed tag (tag-triggered push runs carry the tag name
    there; displayTitle is shown as a cross-check, never as sole identity).
    If the tag identity cannot be verified from the run, stop for human
    direction. On nonzero exit, a failed verification, or a mismatched run,
    fetch failed logs and stop for human direction. Do not proceed to
    cleanup until the intended tag's release run has succeeded.

7.  **Post-Release Cleanup**: Clean up news fragments and push:

        git rm .auxiliary/data/towncrier/*.rst
        git commit -m "Clean up news fragments."
        git push origin release-<major>.<minor>

8.  **Master Integration**: Cherry-pick release commits back to `master`:

        git checkout master
        git pull origin master
        git cherry-pick <changelog-commit-hash>
        git cherry-pick <cleanup-commit-hash>
        git push origin master

    Use `git log --oneline` on the release branch to identify commit hashes.

<a id="postrelease-patch"></a>
### Postrelease Patch

1.  **Branch Setup**: Checkout and update the release branch:

        git checkout release-<major>.<minor>
        git pull origin release-<major>.<minor>

2.  **Patch Development**: Develop and test patch against branch. Add Towncrier entry and commit changes.

3.  **Pre-Patch Validation**: Run quality checks to catch issues early:

        hatch --env develop run linters

    **Important**: Fix any linting errors before proceeding.

4.  **Version Bump**: Bump to patch version and commit:

        hatch version patch
        git commit -am "Version: $(hatch version)"

5.  **Changelog Generation**: Run Towncrier to build patch changelog:

        hatch --env develop run towncrier build --keep --version $(hatch version)
        git commit -am "Update changelog for v$(hatch version)."

6.  **Push Branch and Quality Assurance**: Record the branch and commit, push, and monitor only the QA push run for that exact commit:

        branch="release-<major>.<minor>"
        sha="$(git rev-parse HEAD)"
        git push origin "$branch"

    Wait ~10 seconds for GitHub to trigger the workflow, then positively
    select the QA push run for that branch and commit (time is only a
    secondary check, never identity):

        gh run list --workflow=qa --branch "$branch" --event push --commit "$sha" --limit 5 --json databaseId,headSha,headBranch,event,status,conclusion,url

    Stop for human direction on a missing or ambiguous match, a query
    error, or any run whose head SHA, branch, or event does not match
    the pushed commit. Watch the selected run:

        gh run watch <qa-run-id> --compact --interval 30 --exit-status

    Then verify the watched run explicitly before proceeding:

        gh run view <qa-run-id> --json status,conclusion,headSha,headBranch,event

    Require status completed and conclusion success with head SHA, branch,
    and push event matching the pushed commit. On nonzero exit, a failed
    verification, or a mismatched run, fetch failed logs (`gh run view
    <qa-run-id> --log-failed`) and stop for human direction.

7.  **Patch Tag**: Only after QA passes, record the tag, create it on the verified commit, verify it, and push only its full ref:

        tag="v$(hatch version)"
        git tag -m "<description>" "$tag" "$sha"

    If tag creation fails (for example, the tag already exists on an
    older commit), stop for human direction. Do not run the push line.
    An existing tag is reused only on explicit direction, and only after
    verifying it already resolves to the QA-verified SHA. Establish the
    tag target before pushing:

        test "$(git rev-parse "$tag^{commit}")" = "$sha"

    If the tag does not resolve to the QA-verified SHA, stop for human
    direction. Push only the intended tag ref:

        git push origin "refs/tags/$tag"

    If the push fails, stop for human direction before monitoring or
    advancing.

8.  **Monitor Release**: Identify the release workflow run for the exact pushed tag ref and require its successful completion before cleanup:

        gh run list --workflow=release --branch "$tag" --event push --commit "$sha" --limit 5 --json databaseId,headSha,headBranch,event,status,conclusion,displayTitle,url

    Stop for human direction on a missing or ambiguous match or a query
    error. A run matching only SHA and push event is not sufficient: two
    tags can point at the same commit, so an older tag's green run must
    never authorize this cleanup. Watch the selected run:

        gh run watch <release-run-id> --compact --interval 30 --exit-status

    Then verify the tag identity explicitly from the run itself:

        gh run view <release-run-id> --json status,conclusion,headSha,headBranch,event,displayTitle

    Require status completed and conclusion success with head SHA and push
    event matching the tagged commit, plus positive tag evidence: headBranch
    equals the pushed tag (tag-triggered push runs carry the tag name
    there; displayTitle is shown as a cross-check, never as sole identity).
    If the tag identity cannot be verified from the run, stop for human
    direction. On nonzero exit, a failed verification, or a mismatched run,
    fetch failed logs and stop for human direction. Do not proceed to
    cleanup until the intended tag's release run has succeeded.

9.  **Post-Release Cleanup**: Clean up news fragments and push:

        git rm .auxiliary/data/towncrier/*.rst
        git commit -m "Clean up news fragments."
        git push origin release-<major>.<minor>

10. **Master Integration**: Cherry-pick patch commits back to `master`:

        git checkout master
        git pull origin master
        git cherry-pick <patch-commit-hash>
        git cherry-pick <changelog-commit-hash>
        git cherry-pick <cleanup-commit-hash>
        git push origin master

    Use `git log --oneline` on the release branch to identify commit hashes. Resolve any conflicts as necessary during cherry-picking.

<a id="changelog-entries"></a>
## Changelog Entries

The project uses [Towncrier](https://towncrier.readthedocs.io/en/stable/) to manage its changelog. When making changes that should be noted in the changelog, add a file ("fragment") to the `.auxiliary/data/towncrier` directory with of `<issue_number>.<type>.rst`, for changes with a Github issue, or `+<title>.<type>.rst`, for changes without an associated issue number.

The entries will be collected and organized when a release is made, as described in the release process sections above.

<a id="available-types"></a>
### Available Types

- `enhance`: features and other improvements (documentation, platform support, etc...)
- `notify`: deprecations and other notices
- `remove`: removals of feature or platform support
- `repair`: bug fixes

<a id="format"></a>
### Format

The file should contain a concise description of the change written in present tense. For example:

``` rst
Add support for immutable module reclassification.
```

The description should:

- Start with a capital letter.
- End with a period.
- For multi-component or multi-faceted projects, a topic followed by colon may be used to introduce the content. (E.g., "Github Actions: ", "Copier Template: ").
- Use present tense verbs in the imperative/subjunctive mood (e.g., "Add", "Fix", "Update") or simple noun phrases (e.g., "Support for \<x\>") in the introductory sentence.
- If explanatory content is necessary, then it may be provided in the indicative mood using whatever verb tense is most natural to provide historical context or other rationale.
- Focus on the what and why, not the how.
- Be understandable by users, not just developers.
- Acknowledge contributors.

<a id="examples"></a>
### Examples

Enhance:  
``` rst
Improve release process documentation with Towncrier details.
```

Enhance:  
``` rst
Add recursive module reclassification support.
```

Enhance:  
``` rst
Support for Python 3.13.
```

Notice:  
``` rst
Deprecate ``OvergeneralException``. Package now raises more specific
exceptions.
```

Remove:  
``` rst
Remove deprecated ``make_immutable`` function.
```

Repair:  
``` rst
Fix attribute visibility in immutable modules.
```
