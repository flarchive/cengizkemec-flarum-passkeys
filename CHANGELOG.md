# Changelog

All notable changes to this project will be documented in this file.

## [1.2.1] - 2026-12-22

- Replaced the remaining browser `window.confirm()` credential deletion prompt with Flarum 2.1's `app.confirm()` dialog.
- Rebuilt the committed frontend assets.

## [1.2.0] - 2026-12-22

- Added Flarum 2.1 support and bumped `flarum/core` to `^2.1.0`.
- Added the `php` `^8.3` requirement explicitly to `composer.json`.
- Updated the frontend build toolchain (`flarum-webpack-config` 3.1, `webpack-cli` 7).
- Synchronized the composer and npm package versions with the release tag.

## [1.1.2] - 2026-11-01

- Documentation and metadata updates for Flarum Discuss / Extiverse approval.
- Added clear Links section to README (GitHub, Packagist, License).
- Version bump for new release.

## [1.1.1] - 2026-10-23

Re-published the fixed v1.1.0 code under a new version number because Packagist had cached the old (broken) v1.1.0 commit reference (18cab85). Code is identical to the intended v1.1.0 (string-based extend, LogInButtons, base64 public key storage, passkey sign-up).

## [1.1.0] - 2026-10-23

- Added passkey-based account creation from the sign-up modal.
- Added an admin setting to enable or disable passkey sign-up.
- Passkey sign-up can optionally use the password entered in the form; otherwise a random password is generated so the account can be recovered through the password reset flow.
- Credentials now store the WebAuthn user handle, which allows passkey sign-up before a user ID exists. Existing credentials keep working through the legacy handle.

## [1.0.0] - 2026-10-22

First stable release.

- Production-ready passkey registration and usernameless login.
- Verified WebAuthn registration and assertion flows, including invalid signature and user-handle rejection.
- Credential management, admin settings, locales, and compiled frontend assets.
- Published on Packagist with automatic GitHub updates.

## [0.1.0] - 2026-10-22

Initial public release.

- Passkey registration with resident-key and user-verification requirements.
- Usernameless passkey login with discoverable credentials.
- Credential listing and deletion from account settings.
- Admin settings for enable/disable, RP ID, RP name, and origin.
- One-time session challenges with a five-minute expiry.
- English and Turkish translations.
- Flarum 2.0 compatibility and compiled frontend assets.
