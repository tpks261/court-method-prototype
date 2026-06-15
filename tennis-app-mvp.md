# MVP Scope: Premium Tennis Learning and Feedback App

## Product Core

The app helps tennis players improve through premium learning content and fast personal feedback from an experienced coach. The first version should prove whether users are willing to pay monthly for structured tennis education and buy personal video feedback when they need specific technical guidance.

## Version 1

Version 1 consists of an iOS app for players and a simple web admin panel for the coach/admin.

### Player App

- Create an account and log in.
- Set up a player profile with level, primary goal, and focus areas.
- Access a premium learning library with videos and short articles.
- Browse content by technique: serve, forehand, backhand, volley, footwork, and tactics.
- Buy a monthly subscription for access to premium content.
- Buy personal feedback as an add-on per submitted video.
- Record or upload a tennis video.
- Submit the video to the coach with a short message and selected focus area.
- View coach feedback as text and/or video.
- Track submission status: submitted, under review, feedback ready.

### Coach/Admin Web Panel

- Log in as coach/admin.
- View a list of submitted videos.
- Filter submissions by status, date, and user.
- Watch the player's submitted video.
- Write short written feedback.
- Upload or record a feedback video.
- Mark feedback as complete and notify the player.
- Create, edit, and publish learning videos and articles.

## Payment Model

The app starts with a simple payment model:

- A monthly subscription gives access to premium videos and articles.
- Personal feedback is purchased as an extra add-on per submitted video.
- Expected response time for personal feedback: within 24 hours.
- Version 1 supports one coach behind the scenes.
- The product should be designed so it can later support multiple coaches.

On iOS, subscriptions and digital add-ons should generally be handled through Apple In-App Purchases. RevenueCat is recommended for managing subscriptions and purchases in a way that can later expand to Android.

## What the MVP Intentionally Excludes

- Android app at launch.
- Live chat.
- Live video calls.
- Booking of in-person training sessions.
- AI technique analysis.
- Community or group forum.
- Advanced video editing with drawing tools.
- Complex course engine with badges, streaks, and gamification.
- Multiple coaches visible to users in version 1.

## Recommended Tech Stack

- App: React Native with Expo, because iOS can launch first and Android can be added later.
- Backend: Supabase or Firebase for users, data, access control, and notifications.
- Video: Mux or Cloudflare Stream for upload, encoding, streaming, and thumbnails.
- Payments: RevenueCat on top of Apple In-App Purchases.
- Web admin: Next.js or a similar lightweight web app.

## MVP Success Criteria

- Users can complete the full flow from account creation to subscription.
- Users can access premium learning content without technical friction.
- Users can purchase feedback and submit a video.
- The coach can review a submission and send feedback within 24 hours.
- The app can measure how many users subscribe, purchase feedback, and return after receiving feedback.

## Initial Roadmap

1. Product design and clickable prototype.
2. iOS app with login, player profile, and learning library.
3. Subscription setup through RevenueCat and Apple In-App Purchases.
4. Video upload and feedback flow.
5. Web admin panel for the coach.
6. Beta test with a small group of players.
7. Adjust pricing, feedback flow, and content based on real usage.

## Strategic Principle

The first version should not be a large tennis platform. It should feel premium, simple, and personal. The most important goal is to prove that players will pay for high-quality tennis content and fast, specific feedback from a skilled coach.
