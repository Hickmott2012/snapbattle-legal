# Privacy Policy — Snap Battle

**Status:** Public draft. This is not legal advice and has not been reviewed by a lawyer. Last updated: November 30, 2026.

Snap Battle ("the app") is a competitive photography game for Android. This draft describes the kinds of information the current app and its Azure backend handle, based on the product as built (accounts, photos, matches, friends, notifications).

## Information the app uses

- **Account information.** Email address, password (stored by the service, not shown to other players), display name, and optional profile photo or avatar.
- **Challenge photos.** Photos you take or submit in a match are uploaded so the service can score the round, show them to other players in that match (after the rules of that round allow it), and keep match results.
- **Match and play data.** Which matches you join, invitations, scores, votes, streaks, badges, and similar gameplay records.
- **Friends and messages.** Friend relationships, match chat or timeline events, and direct messages you send in the app.
- **Device notifications.** A device token so the app can send push notifications (for example, when a round starts or a match is complete). You can turn notification types off in the app.
- **Technical logs.** Routine service logs and crash/diagnostic information used to operate and fix the app.

The app needs a camera permission to take challenge photos, and a network connection to play online matches.

## How that information is used

- To create and sign you in to your account
- To run matches, score submissions, and show results to the people in the match
- To provide friends, invitations, and messaging
- To send the notifications you have allowed
- To keep the service secure and in working order

## Who can see your photos and profile

Other players in a match can see submissions and results according to the rules of that match (for example, photos may appear only after a round is scored). People you play with or add as friends may see your display name, avatar, and relevant play stats. The draft product includes privacy settings in the app; use them to review who can see your challenges and stats.

This draft does not claim that photos are used to train public AI models or that they are sold to advertisers. If that ever changes, this policy should be updated before that happens.

## Where it is stored

The current backend runs on Microsoft Azure (including a Function App and storage in the United States). Push notification delivery uses Firebase Cloud Messaging. Information is transmitted over HTTPS.

## Retention and deletion

Gameplay and account data are kept while your account is active so matches and history can work. You can delete your account from the app; after that, the service should remove or de-identify personal account data that is no longer needed, except where a short retention period is required for security or legal reasons. Photos that were part of a completed match may remain in that match's history for other players until that data is removed through normal retention or a deletion request.

## Children

Snap Battle is not directed at children under 13 (or the minimum age in your country). Do not create an account for a child under that age.

## Your choices

- Edit your profile and privacy settings in the app
- Turn notification categories off in notification settings
- Sign out or delete your account in the app
- Contact the developer to ask questions or request a copy or deletion of your personal information

## Contact

For privacy questions about Snap Battle, contact the developer through the public GitHub profile: [github.com/Hickmott2012](https://github.com/Hickmott2012). You can also open an issue on this repository: [Hickmott2012/snapbattle-legal](https://github.com/Hickmott2012/snapbattle-legal).

## Changes

If this policy changes in a way that affects how personal information is used, the dated copy at the public URL should be updated. Material changes should be announced in the app or store listing when required.
