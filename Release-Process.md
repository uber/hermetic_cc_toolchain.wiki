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

1. Pick last night's Zig version from [ziglang.org/download](https://ziglang.org/download). E.g. `V=0.11.0-dev.1796+c9e02d3e6`.
2. Edit `_VERSION`, `_HOST_PLATFORM_SHA256` in [`toolchain/defs.bzl`](https://github.com/uber/bazel-zig-cc/blob/v1.0.1/toolchain/defs.bzl#L27-L35).
3. Run all the tests (or push to a branch, so CI can do it for you).
4. Test your project with the new SDK. If you work at Uber, that means testing the entirety of Go Monorepo (of course, including the magic value in `rules/go/test.bzl`).

Now that you have done your due diligence to make sure it does not regress, keep going:

5. Create a [mirror request](https://github.com/bazelbuild/bazel/issues/new/choose). Previous example: [bazelbuild/bazel#17635](https://github.com/bazelbuild/bazel/issues/17635). I've been using this to get the relevant links:

```
V=0.11.0-dev.1796+c9e02d3e6
for x in linux,tar.xz macos,tar.xz windows,zip ; do
  for a in x86_64 aarch64; do
    echo https://ziglang.org/builds/zig-${x%,*}-$a-$V.${x#*,};
  done;
done
```
6. Once the mirroring is complete, submit the PR to change the version and the hashes in bazel-zig-cc. Note the test you have done in the PR.
7. Proceed with cutting the release below.


## 2. Run the releaser tool

```
bazel run //tools/releaser -tag v<version>
```

Releaser will:

1. Create an archive `bazel-zig-cc-v<version>.tar.gz` in the top level of the repository.
2. Suggest a "release boilerplate". Save the output of the command somewhere.

## 3. Push the tag

```
git push origin v<version>
```

This will upload the tag to github, but not yet create the release.

## 4. Create a new release in github

1. Open https://github.com/uber/bazel-zig-cc/releases/new
2. Select the tag you have just pushed.
3. Populate the release title and notes, upload the release archive `bazel-zig-cc-v<version>.tar.gz` that was created in step 2. Note that, especially for major releases, you *must* explain what the backwards-incompatible changes are. Please be good to the user. Please make them the upgrade of bazel-zig-cc the morning's nuisance rather than something they spend a full day on due to our lack of our diligence when populating the release notes.

4. Create a mirror request to mirror the new release archive to Bazel mirror at https://github.com/bazelbuild/bazel/issues/new/choose.
5. TBD: whether to update README or leave it as-is is up to whoever does the first release to github. @motiejus is in favor.