# Use Case Model

TITLE: Development of a responsive web-based cooking community using recipe-sharing and social discovery for home cooks and cooking enthusiasts
TEAM: Cookmunity

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate account
    a. Sign in with Google
    b. Create contributor account on first sign-in
    c. Sign out securely
B. Manage accounts and roles
    d. Manage user accounts
    e. Assign moderator access
    f. Manage platform settings
    g. Review moderation activity
C. Manage public profiles
    h. View public profiles
    i. Manage own profile
D. Discover public content
    j. Browse recent public content
    k. Search public recipes
    l. View followed-cook content
E. Publish cooking posts
    m. Upload supported images
    n. Add a structured recipe
    o. Edit or delete own posts and recipes
F. Publish and explore cooking attempts
    p. Publish a linked attempt
    q. View source and attempt links
    r. Preserve creator attribution
G. Interact with the community
    s. Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.
    t. Report content
    u. View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.
H. Moderate content
    v. Review reports and status
    w. Hide violating content
    x. View community rules: The rules cover spam, harassment, unsafe or misleading cooking claims, unverified health or dietary claims, and image misuse, and users can use the appeal/contact path.
    y. Escalate account-level cases
I. Request account deletion
    z. View the privacy notice

## Actors
1. Guest
2. Contributor
3. Moderator
4. Administrator
5. Google Sign-In service

## Generalizations

## Communications
1 -> {A, C, D, F}
2 -> {A, C, D, E, F, G, H, I}
3 -> {A, D, E, F, G, H, I}
A <- {4, 5}
B <- 4
H <- 4

## Relationships
A -> a
b <- A
c <- A
B -> d
e <- B
f <- B
g <- B
C -> h
i <- C
D -> j
k <- D
l <- D
E -> m
n <- E
o <- E
F -> p
q <- F
r <- F
G -> s
t <- G
u <- G
H -> v
w <- H
x <- H
y <- H
I -> z

## Specifications
A:
- pre-condition: The user has access to a Google account.
- post-condition: The user is signed in after authentication, and the session ends after sign-out.
- exception: If Google authentication fails, then show an error on the sign-in page.
B:
- pre-condition: The administrator has authenticated and the server confirms administrator access.
- post-condition: The requested account, role, setting, or moderation activity is updated or displayed.
- exception: If administrator access is not confirmed, then show an access error on the management page.
C:
- pre-condition: The user can access public profiles, and a contributor is authenticated to manage their own profile.
- post-condition: The requested public profile is displayed or the contributor's own profile is updated.
- exception: If a username is not unique or profile data is invalid, then show a validation error on the profile form.
D:
- pre-condition: The user can access public content, and a contributor is authenticated to view followed-cook content.
- post-condition: The requested public content, search results, or followed-cook content is displayed.
- exception: If a content search fails, then show an error on the search results view.
E:
- pre-condition: The contributor is authenticated, and any post or recipe being changed belongs to them.
- post-condition: The cooking post is published with supported images and any valid structured recipe, or the contributor's own content is changed or deleted.
- exception: If an image, recipe value, or content ownership is invalid, then show an error on the post form.
F:
- pre-condition: The user can view public recipes and attempts, and a contributor is authenticated to publish an attempt linked to an existing source recipe.
- post-condition: The attempt is linked to its source, and its creator attribution remains available if the source is deleted.
- exception: If the source recipe is unavailable before publication, then show an error on the attempt form.
G:
- pre-condition: The contributor is authenticated and the target content is public.
- post-condition: The interaction is attributed to the acting account without duplicate follows, likes, or saves.
- exception: If the target content is unavailable, then show an error on the content view.
H:
- pre-condition: The moderator is authenticated and authorized to review reports.
- post-condition: The report status and any moderation action are recorded with the actor, target, action, and time.
- exception: If moderator access is not confirmed, then show an access error on the moderation view.
I:
- pre-condition: The account owner is authenticated to request deletion.
- post-condition: The deletion request is handled according to the documented retention and deletion behavior.
- exception: If the deletion request cannot be submitted, then show an error on the account deletion view.

## Basic flow
A:
1. The guest or contributor selects Google sign-in. -> The system redirects the user to the Google Sign-In service.
2. The Google Sign-In service authenticates the account. -> The system receives the authentication result.
3. The guest completes first sign-in, or the contributor completes a later sign-in. -> The system creates an account if needed and starts the contributor session.
4. The contributor selects sign out. -> The system ends the session.
B:
1. The administrator opens account management. -> The system confirms administrator access and displays user accounts.
2. The administrator updates an account or assigns moderator access. -> The system applies the authorized change.
3. The administrator manages platform settings. -> The system applies the authorized setting.
4. The administrator opens moderation activity. -> The system displays the recorded activity.
C:
1. The guest opens a public profile. -> The system displays the profile.
2. The contributor edits their own username, profile photo, or biography. -> The system validates the username and saves the profile.
D:
1. The guest opens public discovery. -> The system displays recent public posts, profiles, recipes, and attempts.
2. The guest searches recipes by title or ingredient. -> The system displays matching public recipes.
3. The contributor opens the followed-cook feed. -> The system displays followed-cook content or recent public recipes when the feed is empty.
E:
1. The contributor creates a captioned post and uploads supported images. -> The system validates and safely stores the images after checking ownership.
2. The contributor optionally adds a structured recipe. -> The system validates its title, ingredients and applicable quantities and units, ordered instructions, servings, preparation time, and cooking time.
3. The contributor publishes the post. -> The system makes the cooking post public.
4. The contributor edits or deletes their own post or recipe. -> The system checks ownership and applies the change.
F:
1. The contributor selects an existing recipe and starts a Cooked It! attempt. -> The system opens the attempt form.
2. The contributor adds an optional photo, rating, notes, and changes, then publishes. -> The system links the attempt to the source recipe.
3. The guest or contributor opens the source recipe or an attempt. -> The system displays their links, the original creator attribution, and whether the source is unavailable.
G:
1. The contributor follows or unfollows a cook, likes or unlikes a post, comments on a post, or saves or removes a recipe. -> The system attributes the action to the account and prevents duplicate follows, likes, and saves.
2. The contributor reports user content. -> The system records the report.
3. The contributor views ratings and comments. -> The system identifies them as opinions, not guarantees of cooking results, food safety, or nutritional accuracy.
H:
1. The moderator opens the report queue. -> The system displays reports and their review status.
2. The moderator reviews a report and hides violating content when appropriate. -> The system records the action with its actor, target, action, and time.
3. The moderator escalates an account-level case. -> The system makes the case available for administrator review.
4. The contributor opens the community rules or appeal/contact path. -> The system displays the relevant guidance.
I:
1. The contributor opens the privacy notice. -> The system displays the notice.
2. The contributor submits an account deletion request. -> The system handles the request according to documented retention and deletion behavior.
```
