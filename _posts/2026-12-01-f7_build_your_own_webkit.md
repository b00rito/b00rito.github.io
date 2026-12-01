---
title: "Build your own WebKit"
date: 2026-12-01 01:54:00
categories: [WebKit]
tags: [webkit, safari, ios, macos, javascriptcore, build, xcode, arm64e,
      browser-security]
description: >-
    WebKit, Inside Out: how to build JavaScriptCore and WebKit from source
    on macOS, what happens during the build and how to handle an older Mac,
    a release tag on the public SDK, arm64e and iOS.
series: "WebKit, Inside Out"
part: F7
---

Safari is closed source, but we don't need it. We can build the WebKit
frameworks, JavaScriptCore, WebCore and WebKit and then run JSC on its own,
or start MiniBrowser or even the installed Safari on top of our build.

Building the latest WebKit is fairly easy on an up-to-date Mac with the
newest Xcode. In this post we start there and then go through the harder
cases, such as building on a Mac that is older than the SDK the build
needs, or building a release tag that Apple built with its internal SDK and
that the public SDK can't always build as-is.

Everything in this post comes from the macOS Safari 18.5 WebKit release tag
[`WebKit-7621.2.5.11.8`](https://github.com/WebKit/WebKit/tree/WebKit-7621.2.5.11.8),
built on macOS 14.7.1 with Xcode 16.2 and every WebKit file named here
can be read at that tag. Paths are relative to the top of the WebKit
repository.

## Getting the source

WebKit is one large git repository. A full clone, with the whole history
and the release tags, is what lets us switch between versions:

```sh
git clone https://github.com/WebKit/WebKit.git ~/WebKit
cd ~/WebKit
git checkout WebKit-7621.2.5.11.8          # the Safari 18.5 tag
```

On our test Mac the clone's history takes about 13 GB (`~/WebKit/.git`) and
the checked-out source about 5.4 GB more. A full clone is the safest
choice. A full build needs every directory under `Source/`, so a checkout
that leaves some of them out won't do.

The tools for this series are in a companion repository, webkit_playground,
which we clone next to WebKit for convenience:

```sh
git clone https://github.com/b00rito/webkit_playground ~/webkit_playground
```

## The short version: one script

webkit_playground has a setup-and-build script,
`build_tools/webkit_setup_build.sh` [1]. We run it from the top of a WebKit
checkout. Some examples:

```sh
~/webkit_playground/build_tools/webkit_setup_build.sh jsc  --run                        # Debug JavaScriptCore + smoke test
~/webkit_playground/build_tools/webkit_setup_build.sh full --run                        # Debug full WebKit, then launch MiniBrowser
~/webkit_playground/build_tools/webkit_setup_build.sh full --release
~/webkit_playground/build_tools/webkit_setup_build.sh full --ref WebKit-7621.2.5.11.8   # build a specific tag (clean tree required)
~/webkit_playground/build_tools/webkit_setup_build.sh full --dry-run                    # checks only; prints the build command
```

Before building, it checks the setup and stops with a message if
something's wrong.

When the Mac is older than the SDK, it retargets the build and applies the
libpas build fixes where needed, so the result can run. Every step can also
be done by hand, as shown below, and `--help` lists all of its options.

The safest first step is a dry run. It runs every check and prints the
build command it would use, but doesn't build or change anything. This is
the real output on an older Mac:

```text
$ ~/webkit_playground/build_tools/webkit_setup_build.sh jsc --dry-run
[*] Checking the setup
	[+] Checkout: ~/WebKit (22c049414bba WebKit-7621.2.5.11.8)
	[*] Host: macOS 14.7.1, 10 cores, 16 GB RAM
	[-] xcode-select points at the Command Line Tools; using /Applications/Xcode.app for this run (permanently: sudo xcode-select -s /Applications/Xcode.app)
	[+] Xcode 16.2, macOS SDK 15.2
	[-] Unsetting SDKROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk for this build
	[-] This Mac (macOS 14.7.1) is older than the SDK (15.2): targeting macOS 14.7
	[+] Disk: 34 GB free (want >= 15 GB)
[*] Preparing the checkout
	[*] Would patch Source/bmalloc/libpas/src/libpas/pas_lock.h (MAX_ALLOWED -> MIN_REQUIRED) for macOS 14.7
[*] Building jsc (debug, arm64)
	[*] Command: Tools/Scripts/build-jsc --debug ARGS=MACOSX_DEPLOYMENT_TARGET=14.7
[*] Dry run: nothing built
```

`xcode-select` pointed at the Command Line Tools, so it used the Xcode in
`/Applications` for this run. The shell exported an `SDKROOT`, so it unset
it. This Mac runs an older macOS than the SDK, so it builds for macOS 14.7.
And because of that, the checkout needs the libpas build fix, so a real run
applies it to `pas_lock.h` before building.

Without `--dry-run`, the same command runs the build. The script keeps the
terminal quiet and only shows errors and the last lines of the build.
Everything else that WebKit's build prints goes to a log file in
`WebKitBuild/`, for example `WebKitBuild/setup-build-jsc-debug-arm64.log`,
that can grow quite big.

When the build succeeds, its last lines say so. The terminal shows the two
key lines and the end of the log looks like this:

```text
** BUILD SUCCEEDED ** [934.555 sec]

====================================================================
 JavaScriptCore is now built (15m:39s).
====================================================================
```

The `--run` option adds one step after a successful build. For `jsc`, it
is a quick test that the new shell actually works. The script runs the
freshly built `jsc` with a one-line program, `print("jsc " + (6*7))` and
checks that it prints `jsc 42`. If it does, the script reports
`[+] Smoke test passed: jsc 42`. For `full`, `--run` starts MiniBrowser on
the new build instead.

Tested both builds on an Apple-silicon Mac running macOS 14.7.1 with Xcode
16.2 and macOS 15.2 SDK. The JSC build finishes and passes its smoke test:

```sh
~/webkit_playground/build_tools/webkit_setup_build.sh jsc --run
```

The full build of the macOS Safari 18.5 tag also needs the compatibility
patches and fewer parallel compile jobs than the Mac has cores:

```sh
~/webkit_playground/build_tools/webkit_setup_build.sh full --jobs 6 --compat-patches ~/webkit_playground/build_tools/compat_patches/WebKit-7621.2.5.11.8
```

It builds as well. MiniBrowser then launches with
`Tools/Scripts/run-minibrowser --debug` and its WebContent process loads
WebCore, JavaScriptCore and WebKit from the build.

## What happens during a build

The script only prepares the checkout and then calls one of WebKit's own
build scripts, so the build itself is WebKit's.

`Tools/Scripts/build-jsc` runs `make` in `Source/JavaScriptCore` with
`SCHEME="Everything up to JavaScriptCore"` and `make` hands that scheme to
`xcodebuild` on `WebKit.xcworkspace`
(`Tools/Scripts/webkitperl/BuildSubproject.pm`). The scheme builds
JavaScriptCore and its dependencies like bmalloc and libpas. The JSC log
shows the main steps:

1. **Derived sources.** Scripts generate C++ code, such as bytecode tables.
2. **Unified sources.** Several `.cpp` files are merged into each bundle.
3. **Compile and link.** The framework, `jsc` and test programs.
4. **Copy `jsc`** into the framework's `Helpers/`, as macOS does.
5. **Sign** ad hoc ("Sign to Run Locally"), enough to run on this Mac.

On the other hand, `Tools/Scripts/build-webkit` builds the Xcode scheme
"Everything up to WebKit + Tools". Besides JavaScriptCore, it builds the
libraries used by the rest of WebKit, such as ANGLE (WebGL) and libwebrtc,
then WebGPU, WebCore, WebInspectorUI, WebKitLegacy and WebKit, then
MiniBrowser and finally the test tools. The list is in
`Tools/Scripts/build-webkit`.

Everything goes into `WebKitBuild/` in the checkout. Each project gets a
folder of intermediate files, such as `WebKitBuild/JavaScriptCore.build`,
and the finished products go into `WebKitBuild/Debug` (or `Release`). Our
JSC build takes 2.6 GB for the products and 2.5 GB for the JavaScriptCore
intermediates. The full Debug build of the 18.5 tag took 37 GB in total.

Running the same command again is an incremental build. It will only
recompile what changed. With nothing changed, our JSC rebuild finished in
about 10 seconds.

For a clean rebuild, we can use `build-webkit --clean`, which deletes the
build directory for a fresh start. After switching to another tag over an
existing build, an incremental build can fail with confusing errors from
stale files. Deleting `WebKitBuild/[Debug/Release]` and building again
fixes that. Switching between a JSC-only build and a full build in the same
checkout also recompiles all of JSC, because on an older Mac the full build
adds warning flags that the JSC-only build doesn't use.

## By hand: JavaScriptCore

The quickest useful build. A Debug build from scratch took between 8 and 16
minutes on a 10-core Apple-silicon Mac. By hand, from the top of the
checkout:

```sh
env -u SDKROOT DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
    Tools/Scripts/build-jsc --debug            # or --release
DYLD_FRAMEWORK_PATH=WebKitBuild/Debug WebKitBuild/Debug/jsc test.js
Tools/Scripts/run-javascriptcore-tests --debug   # JSC's own test suites
```

`DEVELOPER_DIR` is only needed when `xcode-select -p` prints
`/Library/Developer/CommandLineTools` and `env -u SDKROOT` only when the
shell exports `SDKROOT`. `DYLD_FRAMEWORK_PATH` makes `jsc` load the
freshly built `JavaScriptCore.framework` instead of the one in macOS.

On a Mac older than the SDK, the build targets the SDK's macOS version by
default, so binaries built with the macOS 15.2 SDK won't start on macOS 14.
dyld reports a missing symbol such as `_os_unfair_lock_lock_with_flags`. To
target an older macOS, we pass a deployment target:

```sh
Tools/Scripts/build-jsc --debug ARGS=MACOSX_DEPLOYMENT_TARGET=14.7   # the Mac's version
```

`build-jsc` builds through `make` and any `KEY=VALUE` we give it becomes a
`make` variable. `ARGS` is the variable WebKit's Makefile forwards to
`xcodebuild`, so the setting has to go inside `ARGS=`. We check the result
with `vtool`, which should report the version we asked for:

```sh
vtool -show-build WebKitBuild/Debug/JavaScriptCore.framework/Versions/A/JavaScriptCore | grep minos
```

For JavaScriptCore alone, a `.0` target such as `14.0` also works, but full
WebKit needs the exact version.

On the 18.5 tag, retargeting also needs a one-line fix in libpas first.
`pas_lock.h` chooses a lock API by SDK version instead of deployment
target, so without the fix the build stops with
"'os_unfair_lock_lock_with_flags' is only available on macOS 15.0 or
newer":

```sh
sed -i '' 's/(PAS_PLATFORM(MAC) \&\& __MAC_OS_X_VERSION_MAX_ALLOWED >= 150000)/(PAS_PLATFORM(MAC) \&\& __MAC_OS_X_VERSION_MIN_REQUIRED >= 150000)/' \
    Source/bmalloc/libpas/src/libpas/pas_lock.h
```

## By hand: full WebKit

On a Mac at least as new as the SDK, with the latest source:

```sh
Tools/Scripts/build-webkit --debug -jobs 6      # or --release; -jobs 6 on 16 GB
Tools/Scripts/run-minibrowser --debug           # WebKit's minimal test browser
Tools/Scripts/run-safari --debug                # the installed Safari, on top of our build
Tools/Scripts/run-webkit-tests --debug          # LayoutTests
```

Per WebKit's `ReadMe.md`, `run-safari` sets `DYLD_FRAMEWORK_PATH` to the
build products and launches `/Applications/Safari.app`, so Safari uses our
WebKit instead of the system's.

`build-webkit` hands `KEY=VALUE` arguments (and `-jobs N`) straight to
`xcodebuild`, so no `ARGS=` is needed. On a Mac older than the SDK or for a
release tag that the public SDK can't build as-is, plain `build-webkit`
fails. The next section goes through each of those errors and its fix.

We can also use Xcode to build instead. We open `WebKit.xcworkspace` and
build the "Everything up to WebKit + Tools" scheme, with File > Workspace
Settings > Advanced set to a custom location relative to the workspace,
`WebKitBuild`, so the command-line scripts can find the products.

## The hard cases: an older Mac and the public SDK

Building a release tag with the public SDK, on a Mac older than that SDK,
is the hardest combination. Each problem below stopped a real build attempt
while testing these instructions.

| Problem | Symptom | Fix |
|---|---|---|
| Binaries target macOS 15.2 | dyld: `newer than running OS` | `MACOSX_DEPLOYMENT_TARGET=14.7` |
| libpas lock API needs macOS 15 | `os_unfair_lock_lock_with_flags is only available on macOS 15.0` | `pas_lock.h` fix |
| macOS 15 APIs in WebKit's code | `-Werror,-Wunguarded-availability-new` | Errors downgraded to warnings |
| APIs missing from the public SDK | `'AVAudioSession' is unavailable` | `compat_patches/` [1] |
| 16 GB of RAM | Heavy swapping | `--jobs 6` |

The script applies every fix in the table. On a Mac running a macOS at
least as new as Xcode's SDK, the first three rows don't apply at all.
Whether the patches are still needed depends on the tag and the SDK. A few
of the fixes need more detail:

- **The deployment target has to be this Mac's exact version.** A `.0`
  target isn't enough, because `14.0` failed in WebGPU on
  `IOSurfaceSetOwnershipIdentity`, which needs macOS 14.4.
- **The availability errors** come from WebKit's own code, for example
  `'NSWritingToolsBehavior' is only available on macOS 15.0 or newer`.

### Why the compatibility patches

Apple builds its release tags with its internal SDK. The public macOS 15.2
SDK that comes with Xcode 16.2 marks a few APIs as unavailable on macOS
(`API_UNAVAILABLE(macos)`), but the 18.5 tag uses them on macOS anyway.
With the public SDK each of those uses is a compile error. Each patch in
`build_tools/compat_patches/WebKit-7621.2.5.11.8/` [1] turns one of them
off, only on macOS and only when Apple's internal SDK isn't there, so
builds with the internal SDK are unchanged:

| Patch | File | What it turns off on macOS |
|---|---|---|
| `PlatformHave.patch` | `Source/WTF/wtf/PlatformHave.h` | `HAVE(AVAUDIOSESSION)` and `HAVE(AVAUDIOSESSION_SMARTROUTING)`, unless the private `<AudioSession/AVAudioSession.h>` header exists |
| `CoreLocationGeolocationProvider.patch` | WebCore | The "authorized when in use" location case |
| `LocalSampleBufferDisplayLayer.patch` | WebCore | Logging of the video performance metrics |
| `MediaPlayerPrivateAVFoundationObjC.patch` | WebCore | The video playback-quality metrics |
| `VideoMediaSampleRenderer.patch` | WebCore | The same metrics, in four places |

Each patch marks its change with a `local build-compat` comment, so
`git grep -i 'local build-compat'` finds them all in a patched checkout.

The patches are only needed for the full build. `PlatformHave.patch`
changes a WTF header, which the JavaScriptCore build compiles too, but the
two macros it guards are only used in `Source/WebCore`. A clean
JavaScriptCore build of the tag, with none of the patches applied, finished
without errors. The libpas fix is different, because it is needed for both
builds whenever the build targets a macOS older than 15.

### All together

```sh
~/webkit_playground/build_tools/webkit_setup_build.sh full --jobs 6 --compat-patches ~/webkit_playground/build_tools/compat_patches/WebKit-7621.2.5.11.8
# by hand:
git apply ~/webkit_playground/build_tools/compat_patches/WebKit-7621.2.5.11.8/*.patch
Tools/Scripts/build-webkit --debug -jobs 6 MACOSX_DEPLOYMENT_TARGET=14.7 \
    WK_SANITIZER_WARNING_CFLAGS="-Wno-error=unguarded-availability-new -Wno-error=unguarded-availability"
```

On the test Mac, a full Debug build from scratch with `--jobs 6` took about
1 hour and 12 minutes. The result is a 37 GB `WebKitBuild/` with arm64
frameworks reporting `minos 14.7`, plus MiniBrowser and the test tools. The
compatibility patches turn off a few macOS features in this local build,
such as `AVAudioSession` audio routing, video playback-quality statistics
(which read as 0) and the "when in use" location authorization case.
JavaScriptCore, the IPC layer and the sandbox are unaffected.

## arm64 vs arm64e

Apple's own builds of WebKit for iPhones and Apple-silicon Macs are arm64e,
arm64 with pointer authentication (PAC) [2][3]. Return addresses and many
code and data pointers are cryptographically signed, which is one of the
main hurdles between a memory-safety bug and code execution.

With the public SDK, WebKit's scripts build plain arm64 by default on Apple
silicon, because `webkitdirs.pm` only defaults to arm64e for Apple-internal
SDKs. We can ask for arm64e explicitly, but the two build scripts take it
differently. `build-jsc` goes through `make`, whose `Makefile.shared` reads
an `ARCHS` variable, while `build-webkit` takes an option:

```sh
Tools/Scripts/build-jsc --debug ARCHS=arm64e
Tools/Scripts/build-webkit --debug --architecture arm64e
```

Building arm64e is the easy part, running it is harder. macOS only runs
third-party arm64e binaries with the `-arm64e_preview_abi` boot argument,
which in turn requires disabling System Integrity Protection from Recovery
[4]. That setup belongs on a dedicated test machine only. Everything in
this post was built and run as arm64, which keeps it easy to follow along.
For reproducing a bug, arm64 is usually enough anyway. A bug's root cause
doesn't depend on PAC and what PAC changes is how hard the bug is to
exploit.

## iOS

On iOS, a practical option is the Simulator. WebKit's `ReadMe.md` documents
this path:

```sh
Tools/Scripts/build-webkit --debug --ios-simulator
Tools/Scripts/run-safari --debug --ios-simulator                        # Simulator Safari on our build
Tools/Scripts/run-webkit-app --debug --iphone-simulator <app-path>      # e.g. MobileMiniBrowser
```

`build-jsc` goes through the same option parsing, so `build-jsc --debug
--ios-simulator` should produce a Simulator `jsc`, but we haven't tried it
here. Simulator builds run on the Mac's CPU as arm64, so they have no PAC.

A build for a real device is possible too, with `build-webkit --debug
--ios-device`, but it can't run in Safari. On a stock iPhone, WebKit is a
system framework, so it can't be replaced and apps can't bring their own
copy. A device build is useful for checking that code compiles for iOS, not
for running a modified WebKit. A jailbreak removes some of these limits.
Projects such as CyberKit run their own WebKit build on jailbroken iPhones,
but as separate test browsers, "rather than attempting to replace the
system implementation of WebKit" [5], so Safari keeps using the system's
copy.

The cheapest way to compare iOS versions is to run test pages in Simulator
runtimes of different iOS versions. That only works when Apple publishes a
runtime for the exact release we care about, and security-only updates
usually don't get one.

## References

- [[1] webkit_playground, `build_tools/` (`webkit_setup_build.sh`, `compat_patches/`)](https://github.com/b00rito/webkit_playground/tree/main/build_tools)
- [[2] Apple, Preparing your app to work with pointer authentication](https://developer.apple.com/documentation/security/preparing-your-app-to-work-with-pointer-authentication)
- [[3] Clang, Pointer Authentication](https://clang.llvm.org/docs/PointerAuthentication.html)
- [[4] Apple Developer Forums attachment on experimenting with arm64e (`sudo nvram boot-args=-arm64e_preview_abi`)](https://developer.apple.com/forums/content/attachment/f532edd1-c991-4ee9-a08e-99028d509fec)
- [[5] CyberKit wiki](https://github.com/UInt2048/CyberKit/wiki)

EOF
