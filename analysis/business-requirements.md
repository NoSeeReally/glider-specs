# Business Requirements

TITLE: Development of a responsive web-based cooking community using recipe-sharing and social discovery for home cooks and cooking enthusiasts
TEAM: Cookmunity

## Requirements

```
# Requirements Determination

## User Requirements

1. The users can create a contributor account on their first Google sign-in, sign in with Google, and securely sign out.
2. The app will allow administrators to manage user accounts and roles, assign moderator access, manage platform settings, and review moderation activity.
3. The users can create and manage a public profile with a unique username, profile photo, and short biography.
4. The users can browse recent public posts, profiles, recipes, and attempts, search public recipes by title or ingredient, and contributors can view content from followed cooks.
5. The users can publish, edit, and delete public cooking posts with captions and supported images, optionally including one structured recipe.
6. The users can publish a Cooked It! attempt linked to an existing recipe, with an optional photo, rating, notes, and changes made.
7. The users can follow cooks, like and comment on posts, save recipes, and report user content.
8. The app will allow moderators to review reports and hide content that violates community rules.
9. The users can request account deletion, and the app will follow documented retention and deletion behavior.
---
-1. The app will make core browse, recipe-reading, sign-in, publishing, and Cooked It! flows responsive and accessible on desktop and Android-sized browsers, with readable instructions, clear small-screen actions, labels, keyboard access, readable contrast, and feedback for errors and loading.
-2. The app will minimize personal data collection, protect secrets, enforce least privilege, and obtain appropriate review of Philippine Data Privacy Act obligations before public launch.
-3. The app will handle failed reads, writes, and uploads without losing user-entered work where practical; authorized operators will manage infrastructure, storage, security configuration, and backups outside normal app permissions, with restore procedures documented and tested before public launch.
-4. The app will defer a native Android application, private profiles and messaging, video, and livestreaming beyond the MVP.
-5. The app will defer meal planning, grocery lists, nutrition tracking, and AI-generated recipes beyond the MVP.
-6. The app will defer recommendation or personalization algorithms and detailed analytics dashboards beyond the MVP.
-7. The app will offer a recurring paid subscription only after MVP validation; this post-MVP feature supports the subscription inflow modeled in the feasibility analysis.
-8. The app will use stakeholder-approved image limits, username rules, report-resolution states, and account-deletion and retention details.

## Functional Requirements

1. Authentication: The system shall allow the users to create a contributor account on first Google sign-in, sign in with Google, and securely sign out.
2. User Management: The system shall allow the users to manage user accounts, assign moderator access, manage platform settings, and review moderation activity only when the server confirms administrator access.
3. Public Profiles: The system shall allow the users to set and manage only their own unique username, profile photo, and short biography, and view public profiles.
4. Recipe Discovery: The system shall allow the users to browse recent public posts, profiles, recipes, and attempts and search public recipes by title or ingredient; contributors can view followed cooks with recent public recipes as the empty-feed fallback.
5. Cooking Posts: The system shall allow the users to publish, edit, and delete their own captioned cooking posts with supported images, with or without one structured recipe, after server-side ownership checks.
5. Structured Recipes: The system shall allow the users to provide a recipe title, ingredients with quantities and units where applicable, ordered instructions, servings, preparation time, and cooking time, validate required fields and values before publishing, and edit or delete only their own recipes.
5. Image Handling: The system shall allow the users to upload only supported images within stakeholder-approved limits to their own content and store them safely after ownership checks.
6. Cooked It! Attempts: The system shall allow the users to publish an attempt linked to an existing recipe with an optional photo, rating, notes, and changes, and show links between the source and its attempts.
6. Attribution: The system shall allow the users to see the original creator attribution on an attempt, including when its source recipe has been deleted.
7. Community Interactions: The system shall allow the users to follow or unfollow cooks, like or unlike posts, comment on posts, save or remove saved recipes, and report content when authenticated as contributors.
7. Interaction Integrity: The system shall allow the users to see interactions attributed to their acting accounts and prevent duplicate follows, likes, and saves for the same account and target.
7. Rating Context: The system shall allow the users to see that ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.
8. Moderation: The system shall allow the users to review reports, track their review status, and hide violating posts, recipes, comments, and attempts only when authorized as moderators, recording each action with its actor, target, action, and time.
8. Community Safety: The system shall allow the users to view community rules covering spam, harassment, unsafe cooking claims, unverified health or dietary claims, and image misuse, and use an appeal or contact path; moderators can escalate account-level cases to administrators.
9. Account Deletion: The system shall allow the users to view the privacy notice and request account deletion, while applying the documented retention and deletion behavior.
```
