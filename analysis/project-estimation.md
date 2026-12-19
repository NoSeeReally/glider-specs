# Project Estimation (IFPUG-FPA)

TITLE: Development of a responsive web-based cooking community using recipe-sharing and social discovery for home cooks and cooking enthusiasts
TEAM: Cookmunity

## Estimate

```
# Project Estimation (Target)
Development of a responsive web-based cooking community using recipe-sharing and social discovery for home cooks and cooking enthusiasts

## Data List
Data Group,Function Code,DET,RET
Accounts and roles,ILF,2,2
Public profiles,ILF,3,1
Platform settings,ILF,0,0
Cooking posts and images,ILF,2,2
Structured recipes,ILF,9,3
Cooked It! attempts,ILF,6,1
Community interactions,ILF,3,4
Content reports,ILF,3,1
Moderation activity,ILF,4,1
Account deletion requests,ILF,2,1
Community and privacy guidance,ILF,3,2
Google Sign-In identity,EIF,0,0

## Process List
Process,Function Code,DET,FTR
Authenticate account,EI,3,2
    Authenticate account: Sign in with Google,EI,1,2
    Authenticate account: Create contributor account on first sign-in,EI,2,2
    Authenticate account: Sign out securely,EI,1,1
Manage accounts and roles,EI,6,3
    Manage accounts and roles: Manage user accounts,EI,1,1
    Manage accounts and roles: Assign moderator access,EI,2,1
    Manage accounts and roles: Manage platform settings,EI,0,1
    Manage accounts and roles: Review moderation activity,EQ,4,1
Manage public profiles,EI,3,2
    Manage public profiles: View public profiles,EQ,3,2
    Manage public profiles: Manage own profile,EI,3,2
Discover public content,EQ,21,6
    Discover public content: Browse recent public content,EQ,20,4
    Discover public content: Search public recipes,EQ,2,1
    Discover public content: View followed-cook content,EQ,21,6
Publish cooking posts,EI,13,3
    Publish cooking posts: Upload supported images,EI,1,2
    Publish cooking posts: Add a structured recipe,EI,9,3
    Publish cooking posts: Edit or delete own posts and recipes,EI,13,3
Publish and explore cooking attempts,EI,6,5
    Publish and explore cooking attempts: Publish a linked attempt,EI,6,4
    Publish and explore cooking attempts: View source and attempt links,EQ,2,2
    Publish and explore cooking attempts: Preserve creator attribution,EQ,2,4
Interact with the community,EI,4,6
    "Interact with the community: Follow, like, comment, and save: The system attributes actions to the acting account and prevents duplicate follows, likes, and saves.",EI,3,5
    Interact with the community: Report content,EI,3,6
    "Interact with the community: View rating context: Ratings and comments are opinions, not guarantees of cooking results, food safety, or nutritional accuracy.",EQ,3,3
Moderate content,EI,8,8
    Moderate content: Review reports and status,EQ,3,6
    Moderate content: Hide violating content,EI,4,7
    "Moderate content: View community rules: The rules cover spam, harassment, unsafe or misleading cooking claims, unverified health or dietary claims, and image misuse, and users can use the appeal/contact path.",EQ,3,1
    Moderate content: Escalate account-level cases,EI,3,3
Request account deletion,EI,2,3
    Request account deletion: View the privacy notice,EQ,1,1
```
