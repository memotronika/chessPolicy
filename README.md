# Blunderia — Privacy Policy

_Last updated: 26.11.2026

Blunderia ("the app") is developed by Anton Angel ("we").
This policy explains what data the app handles and why.

## Summary

- No ads, no tracking, no analytics SDKs.
- The app works without an account. In guest mode your progress stays on your device, apart from the anonymous data described below.
- We never sell or share your data with third parties for marketing.

## Data we process

### Account (optional)

The app signs you in anonymously through Firebase Authentication (Google) so that progress can be stored in the cloud. This creates a random user ID and nothing else.

If you choose **Sign in with Apple**, we receive your Apple user ID, and your name and email only if you agree to share them. Apple may give us a private relay email instead of your real one. We use this only to link your progress across devices.

### Progress sync

When you are signed in, the following is stored in Google Firebase Cloud Firestore under your user ID:

- puzzle progress (puzzle rating and solved puzzles);
- the list of chess accounts you follow (Lichess / Chess.com usernames and whether one of them is you).

### Game analysis cache

Engine analysis reports of public games (game ID, moves, evaluations) are stored in a shared cache so the same game is not analysed twice. These reports contain only public game data and are not linked to your account.

### Puzzle reports

If you report a broken puzzle, we store the puzzle ID and the reason you picked. The report is anonymous.

### Chess platforms

When you follow an account or import a game by link, the app requests public data (profile, avatar, games) directly from Lichess (lichess.org) or Chess.com. These services receive your device's IP address as with any web request and are governed by their own privacy policies.

### Data kept only on your device

Bot games, game history, openings repertoire, settings and app preferences are stored locally and are not uploaded.

## Third-party services

- Google Firebase (Authentication, Cloud Firestore) — https://firebase.google.com/support/privacy
- Lichess — https://lichess.org/privacy
- Chess.com — https://www.chess.com/legal/privacy

## Retention and deletion

Cloud data is kept while your account exists. To delete your account and all cloud data, email us at memotronika@gmail.com
 from the email linked to your Apple ID, or include your user ID — we will delete it within 30 days. Deleting the app removes all local data.

## Children

The app is not directed at children under 13 and does not knowingly collect their personal data.

## Changes

We will update this page if the policy changes. The date at the top shows the latest version.

## Contact

memotronika@gmail.com
