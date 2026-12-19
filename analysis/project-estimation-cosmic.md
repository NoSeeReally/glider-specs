# Project Estimation (COSMIC)

TITLE: Development of a responsive web-based cooking community using recipe-sharing and social discovery for home cooks and cooking enthusiasts
TEAM: Cookmunity

## Estimate

```
# Project Estimation (Target)
Development of a responsive web-based cooking community using recipe-sharing and social discovery for home cooks and cooking enthusiasts

## Data List
Data Group
Accounts and roles
Public profiles
Platform settings
Cooking posts and images
Structured recipes
Cooked It! attempts
Community interactions
Content reports
Moderation activity
Account deletion requests
Community and privacy guidance
Google Sign-In identity

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate account,,,,
    Authenticate account: Sign in with Google,Web: Start Google sign-in,Front-end (Web),Guest or Contributor selects Google sign-in,Guest or Contributor
            ,Back-end: Authenticate Google result,Back-end,Google Sign-In service returns an authentication result,Google Sign-In service
    Authenticate account: Create contributor account on first sign-in,Back-end: Create contributor account,Back-end,Google Sign-In service confirms a first sign-in,Google Sign-In service
    Authenticate account: Sign out securely,Web: End contributor session,Front-end (Web),Contributor selects sign out,Contributor
Manage accounts and roles,,,,
    Manage accounts and roles: Manage user accounts,Web: Manage user account,Front-end (Web),Administrator submits a user-account change,Administrator
            ,Back-end: Manage user account,Back-end,Front-end (Web) sends the request for manage user account,Administrator
    Manage accounts and roles: Assign moderator access,Web: Assign moderator access,Front-end (Web),Administrator submits a moderator-role assignment,Administrator
            ,Back-end: Assign moderator access,Back-end,Front-end (Web) sends the request for assign moderator access,Administrator
    Manage accounts and roles: Manage platform settings,Web: Manage platform settings,Front-end (Web),Administrator submits a platform-setting change,Administrator
            ,Back-end: Manage platform settings,Back-end,Front-end (Web) sends the request for manage platform settings,Administrator
    Manage accounts and roles: Review moderation activity,Web: Review moderation activity,Front-end (Web),Administrator requests moderation activity,Administrator
            ,Back-end: Review moderation activity,Back-end,Front-end (Web) sends the request for review moderation activity,Administrator
Manage public profiles,,,,
    Manage public profiles: View public profiles,Web: View public profile,Front-end (Web),Guest requests a public profile,Guest
            ,Back-end: View public profile,Back-end,Front-end (Web) sends the request for view public profile,Guest
    Manage public profiles: Manage own profile,Web: Update own profile,Front-end (Web),Contributor submits a change to their profile,Contributor
            ,Back-end: Update own profile,Back-end,Front-end (Web) sends the request for update own profile,Contributor
Discover public content,,,,
    Discover public content: Browse recent public content,Web: Browse recent public content,Front-end (Web),Guest requests recent public content,Guest
            ,Back-end: Browse recent public content,Back-end,Front-end (Web) sends the request for browse recent public content,Guest
    Discover public content: Search public recipes,Web: Search public recipes,Front-end (Web),Guest submits a recipe search,Guest
            ,Back-end: Search public recipes,Back-end,Front-end (Web) sends the request for search public recipes,Guest
    Discover public content: View followed-cook content,Web: View followed-cook content,Front-end (Web),Contributor requests the followed-cook feed,Contributor
            ,Back-end: View followed-cook content,Back-end,Front-end (Web) sends the request for view followed-cook content,Contributor
Publish cooking posts,Web: Publish public cooking post,Front-end (Web),Contributor submits a cooking post,Contributor
        ,Back-end: Publish public cooking post,Back-end,Front-end (Web) sends the request for publish public cooking post,Contributor
    Publish cooking posts: Upload supported images,Web: Upload supported images,Front-end (Web),Contributor submits supported images for a post,Contributor
            ,Back-end: Upload supported images,Back-end,Front-end (Web) sends the request for upload supported images,Contributor
    Publish cooking posts: Add a structured recipe,Web: Add structured recipe,Front-end (Web),Contributor submits a recipe for a cooking post,Contributor
            ,Back-end: Add structured recipe,Back-end,Front-end (Web) sends the request for add structured recipe,Contributor
    Publish cooking posts: Edit or delete own posts and recipes,Web: Update own cooking post,Front-end (Web),Contributor submits changes to their own post,Contributor
            ,Back-end: Update own cooking post,Back-end,Front-end (Web) sends the request for update own cooking post,Contributor
            ,Web: Delete own cooking post,Front-end (Web),Contributor requests deletion of their own post,Contributor
            ,Back-end: Delete own cooking post,Back-end,Front-end (Web) sends the request for delete own cooking post,Contributor
            ,Web: Update own structured recipe,Front-end (Web),Contributor submits changes to their own recipe,Contributor
            ,Back-end: Update own structured recipe,Back-end,Front-end (Web) sends the request for update own structured recipe,Contributor
            ,Web: Delete own structured recipe,Front-end (Web),Contributor requests deletion of their own recipe,Contributor
            ,Back-end: Delete own structured recipe,Back-end,Front-end (Web) sends the request for delete own structured recipe,Contributor
Publish and explore cooking attempts,,,,
    Publish and explore cooking attempts: Publish a linked attempt,Web: Publish linked cooking attempt,Front-end (Web),Contributor submits an attempt for an existing recipe,Contributor
            ,Back-end: Publish linked cooking attempt,Back-end,Front-end (Web) sends the request for publish linked cooking attempt,Contributor
    Publish and explore cooking attempts: View source and attempt links,Web: View source and attempt links,Front-end (Web),Guest requests a source recipe or its attempts,Guest
            ,Back-end: View source and attempt links,Back-end,Front-end (Web) sends the request for view source and attempt links,Guest
    Publish and explore cooking attempts: Preserve creator attribution,Web: View creator attribution,Front-end (Web),Guest requests an attempt's source attribution,Guest
            ,Back-end: View creator attribution,Back-end,Front-end (Web) sends the request for view creator attribution,Guest
Interact with the community,,,,
    "Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Follow a cook,Front-end (Web),Contributor follows a cook,Contributor
            ,Back-end: Follow a cook,Back-end,Front-end (Web) sends the request for follow a cook,Contributor
            ,Web: Unfollow a cook,Front-end (Web),Contributor unfollows a cook,Contributor
            ,Back-end: Unfollow a cook,Back-end,Front-end (Web) sends the request for unfollow a cook,Contributor
            ,Web: Like a post,Front-end (Web),Contributor likes a post,Contributor
            ,Back-end: Like a post,Back-end,Front-end (Web) sends the request for like a post,Contributor
            ,Web: Unlike a post,Front-end (Web),Contributor unlikes a post,Contributor
            ,Back-end: Unlike a post,Back-end,Front-end (Web) sends the request for unlike a post,Contributor
            ,Web: Comment on a post,Front-end (Web),Contributor submits a comment on a post,Contributor
            ,Back-end: Comment on a post,Back-end,Front-end (Web) sends the request for comment on a post,Contributor
            ,Web: Save a recipe,Front-end (Web),Contributor saves a recipe,Contributor
            ,Back-end: Save a recipe,Back-end,Front-end (Web) sends the request for save a recipe,Contributor
            ,Web: Remove a saved recipe,Front-end (Web),Contributor removes a saved recipe,Contributor
            ,Back-end: Remove a saved recipe,Back-end,Front-end (Web) sends the request for remove a saved recipe,Contributor
    Interact with the community: Report content,Web: Report user content,Front-end (Web),Contributor submits a content report,Contributor
            ,Back-end: Report user content,Back-end,Front-end (Web) sends the request for report user content,Contributor
    "Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Web: View rating context,Front-end (Web),Guest requests an attempt's rating or comments,Guest
            ,Back-end: View rating context,Back-end,Front-end (Web) sends the request for view rating context,Guest
Moderate content,,,,
    Moderate content: Review reports and status,Web: View report queue and status,Front-end (Web),Moderator requests the report queue,Moderator
            ,Back-end: View report queue and status,Back-end,Front-end (Web) sends the request for view report queue and status,Moderator
            ,Web: Update report review status,Front-end (Web),Moderator submits a report-status change,Moderator
            ,Back-end: Update report review status,Back-end,Front-end (Web) sends the request for update report review status,Moderator
    Moderate content: Hide violating content,Web: Hide violating post,Front-end (Web),Moderator hides a reported post,Moderator
            ,Back-end: Hide violating post,Back-end,Front-end (Web) sends the request for hide violating post,Moderator
            ,Web: Hide violating recipe,Front-end (Web),Moderator hides a reported recipe,Moderator
            ,Back-end: Hide violating recipe,Back-end,Front-end (Web) sends the request for hide violating recipe,Moderator
            ,Web: Hide violating comment,Front-end (Web),Moderator hides a reported comment,Moderator
            ,Back-end: Hide violating comment,Back-end,Front-end (Web) sends the request for hide violating comment,Moderator
            ,Web: Hide violating attempt,Front-end (Web),Moderator hides a reported attempt,Moderator
            ,Back-end: Hide violating attempt,Back-end,Front-end (Web) sends the request for hide violating attempt,Moderator
    "Moderate content: View community rules: The rules cover spam, harassment, unsafe or misleading cooking claims, unverified health or dietary claims, and image misuse, and users can use the appeal/contact path.",Web: View community rules and appeal/contact path,Front-end (Web),Contributor requests community rules or the appeal/contact path,Contributor
            ,Back-end: View community rules and appeal/contact path,Back-end,Front-end (Web) sends the request for view community rules and appeal/contact path,Contributor
    Moderate content: Escalate account-level cases,Web: Escalate account-level case,Front-end (Web),Moderator submits an account-level case for escalation,Moderator
            ,Back-end: Escalate account-level case,Back-end,Front-end (Web) sends the request for escalate account-level case,Moderator
Request account deletion,Web: Submit account deletion request,Front-end (Web),Contributor submits an account deletion request,Contributor
        ,Back-end: Submit account deletion request,Back-end,Front-end (Web) sends the request for submit account deletion request,Contributor
    Request account deletion: View the privacy notice,Web: View privacy notice,Front-end (Web),Contributor requests the privacy notice,Contributor
            ,Back-end: View privacy notice,Back-end,Front-end (Web) sends the request for view privacy notice,Contributor

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate account: Sign in with Google,Web: Start Google sign-in,Entry,Google Sign-In identity
Authenticate account: Sign in with Google,Web: Start Google sign-in,Exit,Google Sign-In identity
Authenticate account: Sign in with Google,Back-end: Authenticate Google result,Entry,Google Sign-In identity
Authenticate account: Sign in with Google,Back-end: Authenticate Google result,Read,Accounts and roles
Authenticate account: Sign in with Google,Back-end: Authenticate Google result,Exit,Accounts and roles
Authenticate account: Create contributor account on first sign-in,Back-end: Create contributor account,Entry,Google Sign-In identity
Authenticate account: Create contributor account on first sign-in,Back-end: Create contributor account,Write,Accounts and roles
Authenticate account: Sign out securely,Web: End contributor session,Entry,Accounts and roles
Authenticate account: Sign out securely,Web: End contributor session,Exit,Accounts and roles
Manage accounts and roles: Manage user accounts,Web: Manage user account,Entry,Accounts and roles
Manage accounts and roles: Manage user accounts,Web: Manage user account,Exit,Accounts and roles
Manage accounts and roles: Manage user accounts,Back-end: Manage user account,Entry,Accounts and roles
Manage accounts and roles: Manage user accounts,Back-end: Manage user account,Read,Accounts and roles
Manage accounts and roles: Manage user accounts,Back-end: Manage user account,Write,Accounts and roles
Manage accounts and roles: Assign moderator access,Web: Assign moderator access,Entry,Accounts and roles
Manage accounts and roles: Assign moderator access,Web: Assign moderator access,Exit,Accounts and roles
Manage accounts and roles: Assign moderator access,Back-end: Assign moderator access,Entry,Accounts and roles
Manage accounts and roles: Assign moderator access,Back-end: Assign moderator access,Read,Accounts and roles
Manage accounts and roles: Assign moderator access,Back-end: Assign moderator access,Write,Accounts and roles
Manage accounts and roles: Manage platform settings,Web: Manage platform settings,Entry,Platform settings
Manage accounts and roles: Manage platform settings,Web: Manage platform settings,Exit,Platform settings
Manage accounts and roles: Manage platform settings,Back-end: Manage platform settings,Entry,Platform settings
Manage accounts and roles: Manage platform settings,Back-end: Manage platform settings,Read,Platform settings
Manage accounts and roles: Manage platform settings,Back-end: Manage platform settings,Write,Platform settings
Manage accounts and roles: Review moderation activity,Web: Review moderation activity,Entry,Moderation activity
Manage accounts and roles: Review moderation activity,Web: Review moderation activity,Exit,Moderation activity
Manage accounts and roles: Review moderation activity,Back-end: Review moderation activity,Entry,Moderation activity
Manage accounts and roles: Review moderation activity,Back-end: Review moderation activity,Read,Moderation activity
Manage accounts and roles: Review moderation activity,Back-end: Review moderation activity,Exit,Moderation activity
Manage public profiles: View public profiles,Web: View public profile,Entry,Public profiles
Manage public profiles: View public profiles,Web: View public profile,Exit,Public profiles
Manage public profiles: View public profiles,Back-end: View public profile,Entry,Public profiles
Manage public profiles: View public profiles,Back-end: View public profile,Read,Public profiles
Manage public profiles: View public profiles,Back-end: View public profile,Exit,Public profiles
Manage public profiles: Manage own profile,Web: Update own profile,Entry,Public profiles
Manage public profiles: Manage own profile,Web: Update own profile,Exit,Public profiles
Manage public profiles: Manage own profile,Back-end: Update own profile,Entry,Public profiles
Manage public profiles: Manage own profile,Back-end: Update own profile,Read,Public profiles
Manage public profiles: Manage own profile,Back-end: Update own profile,Write,Public profiles
Discover public content: Browse recent public content,Web: Browse recent public content,Entry,Cooking posts and images
Discover public content: Browse recent public content,Web: Browse recent public content,Exit,Cooking posts and images
Discover public content: Browse recent public content,Web: Browse recent public content,Exit,Public profiles
Discover public content: Browse recent public content,Web: Browse recent public content,Exit,Structured recipes
Discover public content: Browse recent public content,Web: Browse recent public content,Exit,Cooked It! attempts
Discover public content: Browse recent public content,Back-end: Browse recent public content,Entry,Cooking posts and images
Discover public content: Browse recent public content,Back-end: Browse recent public content,Read,Cooking posts and images
Discover public content: Browse recent public content,Back-end: Browse recent public content,Read,Public profiles
Discover public content: Browse recent public content,Back-end: Browse recent public content,Read,Structured recipes
Discover public content: Browse recent public content,Back-end: Browse recent public content,Read,Cooked It! attempts
Discover public content: Browse recent public content,Back-end: Browse recent public content,Exit,Cooking posts and images
Discover public content: Browse recent public content,Back-end: Browse recent public content,Exit,Public profiles
Discover public content: Browse recent public content,Back-end: Browse recent public content,Exit,Structured recipes
Discover public content: Browse recent public content,Back-end: Browse recent public content,Exit,Cooked It! attempts
Discover public content: Search public recipes,Web: Search public recipes,Entry,Structured recipes
Discover public content: Search public recipes,Web: Search public recipes,Exit,Structured recipes
Discover public content: Search public recipes,Back-end: Search public recipes,Entry,Structured recipes
Discover public content: Search public recipes,Back-end: Search public recipes,Read,Structured recipes
Discover public content: Search public recipes,Back-end: Search public recipes,Exit,Structured recipes
Discover public content: View followed-cook content,Web: View followed-cook content,Entry,Community interactions
Discover public content: View followed-cook content,Web: View followed-cook content,Exit,Community interactions
Discover public content: View followed-cook content,Web: View followed-cook content,Exit,Public profiles
Discover public content: View followed-cook content,Web: View followed-cook content,Exit,Cooking posts and images
Discover public content: View followed-cook content,Web: View followed-cook content,Exit,Structured recipes
Discover public content: View followed-cook content,Web: View followed-cook content,Exit,Cooked It! attempts
Discover public content: View followed-cook content,Back-end: View followed-cook content,Entry,Community interactions
Discover public content: View followed-cook content,Back-end: View followed-cook content,Read,Community interactions
Discover public content: View followed-cook content,Back-end: View followed-cook content,Read,Public profiles
Discover public content: View followed-cook content,Back-end: View followed-cook content,Read,Cooking posts and images
Discover public content: View followed-cook content,Back-end: View followed-cook content,Read,Structured recipes
Discover public content: View followed-cook content,Back-end: View followed-cook content,Read,Cooked It! attempts
Discover public content: View followed-cook content,Back-end: View followed-cook content,Exit,Community interactions
Discover public content: View followed-cook content,Back-end: View followed-cook content,Exit,Public profiles
Discover public content: View followed-cook content,Back-end: View followed-cook content,Exit,Cooking posts and images
Discover public content: View followed-cook content,Back-end: View followed-cook content,Exit,Structured recipes
Discover public content: View followed-cook content,Back-end: View followed-cook content,Exit,Cooked It! attempts
Publish cooking posts,Web: Publish public cooking post,Entry,Cooking posts and images
Publish cooking posts,Web: Publish public cooking post,Exit,Cooking posts and images
Publish cooking posts,Back-end: Publish public cooking post,Entry,Cooking posts and images
Publish cooking posts,Back-end: Publish public cooking post,Write,Cooking posts and images
Publish cooking posts: Upload supported images,Web: Upload supported images,Entry,Cooking posts and images
Publish cooking posts: Upload supported images,Web: Upload supported images,Exit,Cooking posts and images
Publish cooking posts: Upload supported images,Back-end: Upload supported images,Entry,Cooking posts and images
Publish cooking posts: Upload supported images,Back-end: Upload supported images,Write,Cooking posts and images
Publish cooking posts: Add a structured recipe,Web: Add structured recipe,Entry,Structured recipes
Publish cooking posts: Add a structured recipe,Web: Add structured recipe,Exit,Structured recipes
Publish cooking posts: Add a structured recipe,Back-end: Add structured recipe,Entry,Structured recipes
Publish cooking posts: Add a structured recipe,Back-end: Add structured recipe,Read,Cooking posts and images
Publish cooking posts: Add a structured recipe,Back-end: Add structured recipe,Write,Structured recipes
Publish cooking posts: Add a structured recipe,Back-end: Add structured recipe,Write,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Web: Update own cooking post,Entry,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Web: Update own cooking post,Exit,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Update own cooking post,Entry,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Update own cooking post,Read,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Update own cooking post,Write,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Web: Delete own cooking post,Entry,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Web: Delete own cooking post,Exit,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Delete own cooking post,Entry,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Delete own cooking post,Read,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Delete own cooking post,Write,Cooking posts and images
Publish cooking posts: Edit or delete own posts and recipes,Web: Update own structured recipe,Entry,Structured recipes
Publish cooking posts: Edit or delete own posts and recipes,Web: Update own structured recipe,Exit,Structured recipes
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Update own structured recipe,Entry,Structured recipes
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Update own structured recipe,Read,Structured recipes
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Update own structured recipe,Write,Structured recipes
Publish cooking posts: Edit or delete own posts and recipes,Web: Delete own structured recipe,Entry,Structured recipes
Publish cooking posts: Edit or delete own posts and recipes,Web: Delete own structured recipe,Exit,Structured recipes
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Delete own structured recipe,Entry,Structured recipes
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Delete own structured recipe,Read,Structured recipes
Publish cooking posts: Edit or delete own posts and recipes,Back-end: Delete own structured recipe,Write,Structured recipes
Publish and explore cooking attempts: Publish a linked attempt,Web: Publish linked cooking attempt,Entry,Cooked It! attempts
Publish and explore cooking attempts: Publish a linked attempt,Web: Publish linked cooking attempt,Entry,Cooking posts and images
Publish and explore cooking attempts: Publish a linked attempt,Web: Publish linked cooking attempt,Exit,Cooked It! attempts
Publish and explore cooking attempts: Publish a linked attempt,Back-end: Publish linked cooking attempt,Entry,Cooked It! attempts
Publish and explore cooking attempts: Publish a linked attempt,Back-end: Publish linked cooking attempt,Entry,Cooking posts and images
Publish and explore cooking attempts: Publish a linked attempt,Back-end: Publish linked cooking attempt,Read,Structured recipes
Publish and explore cooking attempts: Publish a linked attempt,Back-end: Publish linked cooking attempt,Write,Cooked It! attempts
Publish and explore cooking attempts: Publish a linked attempt,Back-end: Publish linked cooking attempt,Write,Cooking posts and images
Publish and explore cooking attempts: View source and attempt links,Web: View source and attempt links,Entry,Cooked It! attempts
Publish and explore cooking attempts: View source and attempt links,Web: View source and attempt links,Exit,Cooked It! attempts
Publish and explore cooking attempts: View source and attempt links,Web: View source and attempt links,Exit,Structured recipes
Publish and explore cooking attempts: View source and attempt links,Back-end: View source and attempt links,Entry,Cooked It! attempts
Publish and explore cooking attempts: View source and attempt links,Back-end: View source and attempt links,Read,Cooked It! attempts
Publish and explore cooking attempts: View source and attempt links,Back-end: View source and attempt links,Read,Structured recipes
Publish and explore cooking attempts: View source and attempt links,Back-end: View source and attempt links,Exit,Cooked It! attempts
Publish and explore cooking attempts: View source and attempt links,Back-end: View source and attempt links,Exit,Structured recipes
Publish and explore cooking attempts: Preserve creator attribution,Web: View creator attribution,Entry,Cooked It! attempts
Publish and explore cooking attempts: Preserve creator attribution,Web: View creator attribution,Exit,Cooked It! attempts
Publish and explore cooking attempts: Preserve creator attribution,Web: View creator attribution,Exit,Public profiles
Publish and explore cooking attempts: Preserve creator attribution,Back-end: View creator attribution,Entry,Cooked It! attempts
Publish and explore cooking attempts: Preserve creator attribution,Back-end: View creator attribution,Read,Cooked It! attempts
Publish and explore cooking attempts: Preserve creator attribution,Back-end: View creator attribution,Read,Structured recipes
Publish and explore cooking attempts: Preserve creator attribution,Back-end: View creator attribution,Read,Public profiles
Publish and explore cooking attempts: Preserve creator attribution,Back-end: View creator attribution,Read,Accounts and roles
Publish and explore cooking attempts: Preserve creator attribution,Back-end: View creator attribution,Exit,Cooked It! attempts
Publish and explore cooking attempts: Preserve creator attribution,Back-end: View creator attribution,Exit,Public profiles
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Follow a cook,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Follow a cook,Exit,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Follow a cook,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Follow a cook,Read,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Follow a cook,Write,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Unfollow a cook,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Unfollow a cook,Exit,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Unfollow a cook,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Unfollow a cook,Read,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Unfollow a cook,Write,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Like a post,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Like a post,Exit,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Like a post,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Like a post,Read,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Like a post,Write,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Unlike a post,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Unlike a post,Exit,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Unlike a post,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Unlike a post,Read,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Unlike a post,Write,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Comment on a post,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Comment on a post,Exit,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Comment on a post,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Comment on a post,Read,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Comment on a post,Write,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Save a recipe,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Save a recipe,Exit,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Save a recipe,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Save a recipe,Read,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Save a recipe,Write,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Remove a saved recipe,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Web: Remove a saved recipe,Exit,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Remove a saved recipe,Entry,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Remove a saved recipe,Read,Community interactions
"Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",Back-end: Remove a saved recipe,Write,Community interactions
Interact with the community: Report content,Web: Report user content,Entry,Content reports
Interact with the community: Report content,Web: Report user content,Exit,Content reports
Interact with the community: Report content,Back-end: Report user content,Entry,Content reports
Interact with the community: Report content,Back-end: Report user content,Read,Accounts and roles
Interact with the community: Report content,Back-end: Report user content,Read,Cooking posts and images
Interact with the community: Report content,Back-end: Report user content,Read,Structured recipes
Interact with the community: Report content,Back-end: Report user content,Read,Cooked It! attempts
Interact with the community: Report content,Back-end: Report user content,Read,Community interactions
Interact with the community: Report content,Back-end: Report user content,Write,Content reports
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Web: View rating context,Entry,Cooked It! attempts
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Web: View rating context,Exit,Cooked It! attempts
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Web: View rating context,Exit,Community interactions
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Web: View rating context,Exit,Community and privacy guidance
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Back-end: View rating context,Entry,Cooked It! attempts
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Back-end: View rating context,Read,Cooked It! attempts
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Back-end: View rating context,Read,Community interactions
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Back-end: View rating context,Read,Community and privacy guidance
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Back-end: View rating context,Exit,Cooked It! attempts
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Back-end: View rating context,Exit,Community interactions
"Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",Back-end: View rating context,Exit,Community and privacy guidance
Moderate content: Review reports and status,Web: View report queue and status,Entry,Content reports
Moderate content: Review reports and status,Web: View report queue and status,Exit,Content reports
Moderate content: Review reports and status,Back-end: View report queue and status,Entry,Content reports
Moderate content: Review reports and status,Back-end: View report queue and status,Read,Content reports
Moderate content: Review reports and status,Back-end: View report queue and status,Exit,Content reports
Moderate content: Review reports and status,Web: Update report review status,Entry,Content reports
Moderate content: Review reports and status,Web: Update report review status,Exit,Content reports
Moderate content: Review reports and status,Back-end: Update report review status,Entry,Content reports
Moderate content: Review reports and status,Back-end: Update report review status,Read,Content reports
Moderate content: Review reports and status,Back-end: Update report review status,Write,Content reports
Moderate content: Hide violating content,Web: Hide violating post,Entry,Cooking posts and images
Moderate content: Hide violating content,Web: Hide violating post,Exit,Moderation activity
Moderate content: Hide violating content,Back-end: Hide violating post,Entry,Cooking posts and images
Moderate content: Hide violating content,Back-end: Hide violating post,Read,Content reports
Moderate content: Hide violating content,Back-end: Hide violating post,Read,Cooking posts and images
Moderate content: Hide violating content,Back-end: Hide violating post,Write,Cooking posts and images
Moderate content: Hide violating content,Back-end: Hide violating post,Write,Moderation activity
Moderate content: Hide violating content,Web: Hide violating recipe,Entry,Structured recipes
Moderate content: Hide violating content,Web: Hide violating recipe,Exit,Moderation activity
Moderate content: Hide violating content,Back-end: Hide violating recipe,Entry,Structured recipes
Moderate content: Hide violating content,Back-end: Hide violating recipe,Read,Content reports
Moderate content: Hide violating content,Back-end: Hide violating recipe,Read,Structured recipes
Moderate content: Hide violating content,Back-end: Hide violating recipe,Write,Structured recipes
Moderate content: Hide violating content,Back-end: Hide violating recipe,Write,Moderation activity
Moderate content: Hide violating content,Web: Hide violating comment,Entry,Community interactions
Moderate content: Hide violating content,Web: Hide violating comment,Exit,Moderation activity
Moderate content: Hide violating content,Back-end: Hide violating comment,Entry,Community interactions
Moderate content: Hide violating content,Back-end: Hide violating comment,Read,Content reports
Moderate content: Hide violating content,Back-end: Hide violating comment,Read,Community interactions
Moderate content: Hide violating content,Back-end: Hide violating comment,Write,Community interactions
Moderate content: Hide violating content,Back-end: Hide violating comment,Write,Moderation activity
Moderate content: Hide violating content,Web: Hide violating attempt,Entry,Cooked It! attempts
Moderate content: Hide violating content,Web: Hide violating attempt,Exit,Moderation activity
Moderate content: Hide violating content,Back-end: Hide violating attempt,Entry,Cooked It! attempts
Moderate content: Hide violating content,Back-end: Hide violating attempt,Read,Content reports
Moderate content: Hide violating content,Back-end: Hide violating attempt,Read,Cooked It! attempts
Moderate content: Hide violating content,Back-end: Hide violating attempt,Write,Cooked It! attempts
Moderate content: Hide violating content,Back-end: Hide violating attempt,Write,Moderation activity
"Moderate content: View community rules: The rules cover spam, harassment, unsafe or misleading cooking claims, unverified health or dietary claims, and image misuse, and users can use the appeal/contact path.",Web: View community rules and appeal/contact path,Entry,Community and privacy guidance
"Moderate content: View community rules: The rules cover spam, harassment, unsafe or misleading cooking claims, unverified health or dietary claims, and image misuse, and users can use the appeal/contact path.",Web: View community rules and appeal/contact path,Exit,Community and privacy guidance
"Moderate content: View community rules: The rules cover spam, harassment, unsafe or misleading cooking claims, unverified health or dietary claims, and image misuse, and users can use the appeal/contact path.",Back-end: View community rules and appeal/contact path,Entry,Community and privacy guidance
"Moderate content: View community rules: The rules cover spam, harassment, unsafe or misleading cooking claims, unverified health or dietary claims, and image misuse, and users can use the appeal/contact path.",Back-end: View community rules and appeal/contact path,Read,Community and privacy guidance
"Moderate content: View community rules: The rules cover spam, harassment, unsafe or misleading cooking claims, unverified health or dietary claims, and image misuse, and users can use the appeal/contact path.",Back-end: View community rules and appeal/contact path,Exit,Community and privacy guidance
Moderate content: Escalate account-level cases,Web: Escalate account-level case,Entry,Content reports
Moderate content: Escalate account-level cases,Web: Escalate account-level case,Exit,Moderation activity
Moderate content: Escalate account-level cases,Back-end: Escalate account-level case,Entry,Content reports
Moderate content: Escalate account-level cases,Back-end: Escalate account-level case,Read,Content reports
Moderate content: Escalate account-level cases,Back-end: Escalate account-level case,Read,Accounts and roles
Moderate content: Escalate account-level cases,Back-end: Escalate account-level case,Write,Moderation activity
Request account deletion,Web: Submit account deletion request,Entry,Account deletion requests
Request account deletion,Web: Submit account deletion request,Exit,Account deletion requests
Request account deletion,Back-end: Submit account deletion request,Entry,Account deletion requests
Request account deletion,Back-end: Submit account deletion request,Read,Accounts and roles
Request account deletion,Back-end: Submit account deletion request,Write,Account deletion requests
Request account deletion: View the privacy notice,Web: View privacy notice,Entry,Community and privacy guidance
Request account deletion: View the privacy notice,Web: View privacy notice,Exit,Community and privacy guidance
Request account deletion: View the privacy notice,Back-end: View privacy notice,Entry,Community and privacy guidance
Request account deletion: View the privacy notice,Back-end: View privacy notice,Read,Community and privacy guidance
Request account deletion: View the privacy notice,Back-end: View privacy notice,Exit,Community and privacy guidance
```
