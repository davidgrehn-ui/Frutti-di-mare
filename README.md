# Frutti di Mare

Survive to the end and become a lobster dinner! A 16-bit seabed runner: start as a shrimp, evolve into a crab, sea urchin, spiny lobster and lobster, then ride the ending from fishing boat to restaurant table.

**Play:** https://davidgrehn-ui.github.io/frutti-di-mare/

- Phone: tap to jump (hold to glide), Duck button to duck. Best in landscape. Add to Home Screen for full-screen play.
- Computer: Space / ↑ to jump, ↓ to duck, P pause, M sound.

## Shared high scores (optional)
Scores are kept per device until a Firebase Firestore project is connected:
1. Create a project at https://console.firebase.google.com and add a Firestore database.
2. Allow reading and creating documents in the `scores` collection in the Firestore rules.
3. Put the project's `projectId` and web `apiKey` into `const FB={...}` in `index.html`.
