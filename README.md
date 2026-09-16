<p align="center">
  <strong>PIXO</strong>
</p>

# PIXO

PIXO is a branded fork/adaptation of the open-source [Mural](https://github.com/Chuloo/mural) language-learning application.

> **Branding:** The application name for this fork is **PIXO**. The official PIXO logo supplied by the project owner should be used for the app icon, splash/launch branding, repository artwork, and product-facing identity where technically appropriate.

## Upstream project

- Original project: **Mural**
- Upstream repository: https://github.com/Chuloo/mural
- Original author/copyright: **Hackmamba**
- Upstream license: **MIT License**
- PIXO repository owner: **Syed Sadhik** (`syedsadhik16`)

PIXO keeps the upstream attribution and MIT license notices required by the original project. PIXO branding does not remove or replace the upstream copyright notice.

## What PIXO is

PIXO is based on Mural's native language-learning application architecture. The upstream project provides native iPhone and Android clients focused on conversation-based language learning, adaptive practice, local learning records, voice and written conversation, and bring-your-own OpenAI API access.

The PIXO fork will preserve the working application architecture while replacing product-facing Mural branding with PIXO branding.

## Platforms

- iOS / iPhone
- Android

The upstream iOS client is built with SwiftUI. The upstream Android client is built with Jetpack Compose.

## Planned PIXO rebrand checklist

- [ ] Import the complete upstream Mural source tree
- [ ] Preserve upstream Git history where possible
- [ ] Change product-facing application name from `Mural` to `PIXO`
- [ ] Apply the official PIXO logo
- [ ] Update iOS display name, app assets and splash/launch branding
- [ ] Update Android app label, launcher assets and splash branding
- [ ] Review bundle/application identifiers before release
- [ ] Replace Mural-specific website/product links with PIXO-owned destinations where appropriate
- [ ] Keep technical identifiers unchanged where renaming would unnecessarily break compatibility, unless intentionally migrated
- [ ] Run iOS and Android build/test suites after rebranding
- [ ] Verify microphone, live conversation, text conversation, onboarding, settings and local learning data flows
- [ ] Complete release signing and store configuration separately

## Building

Until the source import and PIXO-specific build instructions are completed, use the upstream Mural documentation as the technical reference:

- iPhone guide: https://github.com/Chuloo/mural/blob/main/docs/run-on-iphone.md
- Android guide: https://github.com/Chuloo/mural/blob/main/docs/run-on-android.md
- Build and test guide: https://github.com/Chuloo/mural/blob/main/docs/build-and-test.md

## Fork / attribution

This repository is intended to be a PIXO-branded fork/adaptation of Mural. See [`UPSTREAM.md`](UPSTREAM.md) for the upstream relationship and [`LICENSE`](LICENSE) for the license that must remain with substantial portions copied from Mural.

## Security

Do not commit OpenAI API keys, Apple signing credentials, Android signing keys, payment secrets, service-account credentials, database secrets, or other production secrets to this repository.

## License

The upstream Mural project is distributed under the MIT License. The original copyright and permission notice are retained in this repository.

See [`LICENSE`](LICENSE).
