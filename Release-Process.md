# Major, minor or patch releases?

bazel-zig-cc being post-v1 means that _it is used at large-scale in production_, but not a specific backwards-compatibility promise.

The release criteria is as follows:

* **Major** releases are for any backwards-incompatible changes.
* **Minor** releases are for new features (workarounds for upstream count as features, not bug fixes).
* **Patch** releases are for bug fixes in bazel-zig-cc and upgrades of Zig SDK.

We do not promise to keep backwards compatibility, but we will warn about it by cutting a new major version. We do not intend to maintain past major versions unless there are exceptional circumstances.

Note that it is a good tone to cut a new release when Zig SDK is upgraded in bazel-zig-cc, but by no means promised or required.

# Cutting the release

## 1. Upgrade the Zig SDK

If Zig SDK has not been updated in a while (we try to update it at least every 2 months or so), here is how to do it:

1. Pick the last version from @marler8997's [unofficial releases](https://github.com/marler8997/zig-unofficial-releases). E.g. `V=0.11.0-dev.1796+c9e02d3e6`. We are using Jonathan's releases, because he publishes them to mirror.bazel.build when cutting the "release" and we do not need to do that work. If you need a later version than Jonathan has published, wait (preferable) or request the Bazel mirror yourself (not preferable, exercise to the reader).
2. Edit `_VERSION`, `_HOST_PLATFORM_SHA256` in [`toolchain/defs.bzl`](https://github.com/uber/hermetic_cc_toolchain/blob/v1.0.1/toolchain/defs.bzl#L27-L35).
3. Run all the tests (or push to a branch, so CI can do it for you).
4. Test your project with the new SDK. If you work at Uber, test the world with the new SDK.
6. Once mirroring is complete, submit the PR to change the version and the hashes in `hermetic_cc_toolchain`. Note the test you have done in the PR.
7. Proceed with cutting the release below.


## 2. Run the releaser tool

```
bazel run //tools/releaser -- -tag v<version>
```

Releaser will:

1. Create an archive `hermetic_cc_toolchain-v<version>.tar.gz` in the top level of the repository.
2. Suggest a "release boilerplate". Save the output of the command somewhere.

## 3. Push the tag

```
git push origin v<version>
```

This will upload the tag to github, but not yet create the release.

## 4. Create a new release in github

1. Open https://github.com/uber/hermetic_cc_toolchain/releases/new
2. Select the tag you have just pushed.
3. Populate the release title and notes, upload the release archive `hermetic_cc_toolchain-v<version>.tar.gz` that was created in step 2. Note that, especially for major releases, you *must* explain what the backwards-incompatible changes are. Please be good to the user. Please make them the upgrade of hermetic_Cc_toolchain the morning's nuisance rather than something they spend a full day on due to our lack of our diligence when populating the release notes.
4. Create a mirror request to mirror the new release archive to Bazel mirror at https://github.com/bazelbuild/bazel/issues/new/choose.
5. TBD: whether to update README or leave it as-is is up to whoever does the first release to github. @motiejus is in favor.