This page describes the procedure for making a new `dune-tms` release.

The basic release process is:

**prepare → tag a release candidate → validate → tag the final release → publish the GitHub release**

Release candidates and final releases should always be made from `main`.

## 1. Prepare the release

Before creating a release candidate, make sure `main` contains everything intended for the release and is in a clean, working state.

In particular:

- Make sure all intended pull requests have been merged.
- Check that CI/tests on `main` are passing.
- Check `CHANGELOG.md`.

### Check the changelog carefully

`CHANGELOG.md` should normally be updated as changes are merged into `main`, but this is easy to forget.

**Do not assume the changelog is complete just because it has been updated recently.**

Before making a release, compare the changes since the previous release with the changelog and make sure all significant user-facing changes are represented. In particular, look for:

- new features;
- bug fixes;
- changes to reconstruction or output;
- configuration changes;
- changes that may affect existing workflows or productions;
- breaking or otherwise important behavioral changes.

If anything is missing, update the changelog and merge that change **before creating the release candidate**.

## 2. Choose the version

Choose the version number for the new release, for example:

```text
v0.6.0
```

Release candidates are numbered sequentially:

```text
v0.6.0-rc1
v0.6.0-rc2
...
```

Use the same version/tag naming convention as recent releases.

### Updating the config file

The version number is metadata in the output file. Make sure you update `config/TMS_Default_Config.toml` with the version number. Eg. 

```toml
[Meta]
  [Meta.Version]
    Major = 1
    Minor = 1
    Patch = 0
```

## 3. Tag the release candidate

Update your local repository and make sure you are tagging the intended commit on `main`:

```bash
git checkout main
git pull
git status
git log -1
```

Create the first release-candidate tag:

```bash
git tag v0.6.0-rc1
git push origin v0.6.0-rc1
```

If another release candidate is required, increment the RC number (`-rc2`, `-rc3`, etc.).

Record the commit hash being tested. This makes it easy to verify later that the final release corresponds exactly to the validated code.

## 4. Validate the release candidate

Run the final validation using the **release-candidate tag**, rather than an arbitrary checkout of `main`.

The exact validation depends on the release, but at minimum confirm that:

- the project builds successfully in the supported environment(s);
- the standard reconstruction/workflow runs successfully;
- expected output is produced and can be read;
- automated tests/CI pass;
- important changes introduced since the previous release behave as expected;
- no release-blocking regressions are known.

For substantial releases, it is useful to explicitly test the major new features or fixes listed in the changelog rather than relying only on a generic smoke test.

### If validation fails

Do **not** move an existing RC tag to a new commit.

Instead:

1. fix the problem on the normal development branch and merge the fix into `main`;
2. update the changelog if appropriate;
3. create a new release candidate from the corrected `main`;
4. increment the RC number, e.g. `v0.6.0-rc2`;
5. repeat validation.

This keeps RC tags immutable and makes it clear exactly what was tested.

## 5. Tag the final release

Once an RC passes validation, the final release should point to **the same commit that was validated**.

Before tagging, verify this explicitly. For example:

```bash
git rev-parse v0.6.0-rc1
git rev-parse main
```

If `main` has moved since the RC was created, that is not necessarily a problem: tag the **validated RC commit**, not newer unvalidated changes.

Create the final tag from the validated RC:

```bash
git tag v0.6.0 v0.6.0-rc1
git push origin v0.6.0
```

Check that the two tags resolve to the same commit:

```bash
git rev-parse v0.6.0-rc1
git rev-parse v0.6.0
```

They should match.

## 6. Create the GitHub release

Go to the repository's **Releases** page and select **Draft a new release**.

For the release:

1. Select the final tag (`v0.6.0`, not the RC tag).
2. Give the release an appropriate title, normally matching the version.
3. Use GitHub's generated release notes as a starting point if useful.
4. Review the generated notes rather than publishing them blindly.
5. Make sure important changes from `CHANGELOG.md` are represented.
6. Add any important upgrade notes, known issues, compatibility information, or special instructions that users need.
7. Make sure the release is **not** marked as a pre-release.
8. Publish the release.

Release page:

https://github.com/DUNE/dune-tms/releases

## 7. Post-release checks

After publishing, do a quick sanity check:

- the final tag exists and points to the expected commit;
- the GitHub release is associated with the final tag;
- the release is not accidentally marked as a pre-release;
- the release notes look correct;
- `CHANGELOG.md` contains the released changes;
- any downstream users or production workflows that need the new version are notified or updated.

## Release checklist

Before considering the release complete:

- [ ] Intended changes are merged into `main`
- [ ] CI/tests on `main` pass
- [ ] `CHANGELOG.md` has been checked against changes since the previous release
- [ ] Missing changelog entries have been added
- [ ] Version number updated in `config/TMS_Default_Config.toml`
- [ ] Release candidate tag (`vX.Y.Z-rcN`) has been created
- [ ] Release candidate has passed final validation
- [ ] Any RC fixes went through `main` and a new RC was created
- [ ] Final tag (`vX.Y.Z`) points to the **same commit as the validated RC**
- [ ] Final tag has been pushed
- [ ] GitHub release has been drafted from the final tag
- [ ] Release notes have been reviewed
- [ ] Release has been published and is not marked as a pre-release
- [ ] Published release and tags have been sanity-checked

**The most important rule:** the final release tag should identify exactly the code that passed release-candidate validation. Do not add last-minute changes between validation and the final tag.