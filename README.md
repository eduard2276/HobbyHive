# HobbyHive

HobbyHive is a mobile app for finding people to play sports with. If you need two more players for a basketball game, you can post the time, location, and preferred skill level. Other players can join the game or message you directly from the post.

The app supports football, basketball, tennis, table tennis, gym workouts, and cycling. You can edit the list in [sports.js](app/constants/sports.js).

## Features

| Screen | What you can do |
| --- | --- |
| **Sign Up / Login** | Create an account or sign in with your email and password. After registration, the app takes you to the profile editor. |
| **Profile** | Update your photo, name, location, nationality, phone number, bio, and hobbies. |
| **Publish** | Choose a sport, the number of open spots, your skill level, and the preferred skill level for participants. Add a location, date, start and end times, and any extra details. |
| **Search** | Browse other people's posts and see how many spots are left. Open a post to message the organizer or tap **Apply** to join. |
| **My Posts** | Edit or delete your posts, view participants, message them, or remove them from an activity. |
| **Applied Posts** | Review activities you've joined, contact the organizer, or tap **Cancel** to withdraw. |
| **Messages** | Open one-on-one conversations and exchange messages in real time. |

## Getting started

HobbyHive uses **Expo SDK 48**, **React Native 0.71.7**, **React 18**, **Expo Router 1**, and **Firebase 9**. You'll need Git, Node.js, and npm. Dependency installation was verified with Node.js 24.22.3 and npm 11.19.1.

```sh
git clone https://github.com/eduard2276/HobbyHive.git
cd HobbyHive
npm ci
```

### Configure Firebase

The app connects directly to the Firebase project specified in [app/hook/firebase.js](app/hook/firebase.js). Use a separate development project to keep test data isolated.

1. In the Firebase console, register a web app to get the JavaScript SDK configuration.
2. Enable **Email/Password** sign-in under **Authentication**, create a **Realtime Database** instance, and set up **Cloud Storage**.
3. In your local copy of `app/hook/firebase.js`, replace `firebaseConfig` with your project's configuration. Include the `databaseURL` from Realtime Database and the `storageBucket` from Storage.
4. Set up security rules before using real data. The repository does not include Firebase rules. Pay particular attention to who can read conversations and update activity sign-ups.

### Run the app

Run the following command to start the Expo development server.

```sh
npm start
```

You can also launch a specific platform directly.

| Command | Environment |
| --- | --- |
| `npm run android` | Running Android emulator or device connected via ADB |
| `npm run ios` | iOS Simulator on macOS with Xcode |
| `npm run web` | Web browser using Metro |

For a quick browser check, run `npm run web` and open the URL printed by Expo. From the welcome screen, select **Sign Up** to open the **Create Account** form or **Login** to open the **Welcome back.** form.

SDK 48 requires a compatible client. For Android, check the [available Expo Go versions](https://expo.dev/go). Expo reports a dependency warning because it expects React Native `0.71.14` and the project pins `0.71.7`.

## Manual test with two accounts

1. Create two test accounts in the same Firebase project. Add a profile photo to each account because several screens request the image directly from Storage.
2. With the first account, publish an activity with two open spots. Check that it appears under **My Posts**. **Search** hides your own posts.
3. With the second account, open the activity in **Search**, tap **Apply**, and check **Applied Posts**. Send the organizer a message.
4. With the first account, check the participant list and the conversation in **Messages**. Switch back to the second account and tap **Cancel**. Confirm that the second account disappears from the organizer's participant list.

## Code and data

- [app/(Screens)](app/%28Screens%29/) contains the authentication screens and main app flows. [app/index.js](app/index.js) renders the welcome screen.
- [app/components](app/components/) contains forms, activity cards, navigation controls, and profile components.
- [firebaseUtils.js](app/utils/firebaseUtils.js) manages Realtime Database operations. Each post is stored at both `posts/{postId}` and `users/{uid}/posts/{postId}`. Joining an activity updates the user's `postsApplied` and the post's `appliedUsers`. Conversations use the `chats` and `messages` paths.
- [firestoreUtils.js](app/utils/firestoreUtils.js) uploads and retrieves profile photos from **Cloud Storage** at `{uid}.jpg`.

## Known limitations

- **Search** hides your own posts and activities with no open spots. The search field and filter controls do not yet narrow the results.
- **GPT chat** relies on the retired `text-davinci-003` model in [queryApi.js](app/utils/queryApi.js). To restore this feature, move the API call to a server and use a supported model. Revoke any previously exposed API key and keep its replacement on the server.
- The project has no `npm test` script. Use the two-account walkthrough above to check the main workflow manually.
