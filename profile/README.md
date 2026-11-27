# OTADart

**Ship signed over-the-air updates to Flutter apps.**

OTADart is in beta for Android and iOS. It packages Dart code and assets such as images and fonts into a signed patch that activates on the next app launch. Send a fix to a small beta cohort, promote it when it’s ready, or roll back if there’s a problem.

[Try the quick start](https://otadart.dev/#/docs/quick-start) · [Visit OTADart](https://otadart.dev/) · [View the Flutter SDK](https://github.com/otadart/otadart)

## What we tested on real phones

We added a new photo through a patch. It appeared on an iPhone 17 Pro and a Samsung Galaxy A15 the next time each app opened.

- **Signed patches.** The app verifies each patch against the public key bundled with the release.
- **Staged rollouts.** Start with a percentage of your beta track, then promote the patch to stable.
- **Recovery.** A failed patched launch can fall back to the last working version.

Try it on a test app first. Changes to native code still go through a normal app store release.

Building with Flutter? [Tell us what you’d want to test first](https://otadart.dev/#/support).
