# Daymark — Master Plan

> A private, calm, modern personal space for notes, diary entries, thoughts, memories, and everyday writing.

## 1. Product Vision

**Daymark** is a personal web application for capturing and revisiting notes, diary entries, ideas, memories, and everyday thoughts.

The application should feel:

* Private
* Calm
* Fast
* Minimal
* Modern
* Personal
* Writing-focused
* Browser-first
* Fully usable on mobile

Daymark should **not** feel like an enterprise dashboard, project-management application, or generic CRUD system.

Opening Daymark should feel like opening a personal notebook.

The primary experience is:

> Open → write → save automatically → leave.

Organization and discovery should exist without getting in the way of writing.

---

# 2. Core Principles

## 2.1 Writing Comes First

Creating a note or diary entry should require almost no friction.

Users should never have to fill unnecessary forms before writing.

## 2.2 Calm Interface

Avoid:

* Excessive cards
* Large dashboards
* Heavy gradients
* Too many borders
* Visual clutter
* Unnecessary statistics
* Excessive configuration

Prefer:

* Generous whitespace
* Excellent typography
* Subtle separators
* Soft surfaces
* Small animations
* Clear hierarchy
* Focused editor experience

## 2.3 Private by Default

Daymark is primarily a private application.

There should be no public profile, social feed, followers, or public content by default.

## 2.4 Browser First

Desktop/laptop browsers are the primary experience.

The application must nevertheless remain fully usable on:

* Phones
* Tablets
* Touch devices

Responsive behavior should be intentionally designed rather than treated as an afterthought.

## 2.5 Simple Architecture

Do not introduce infrastructure unless there is a clear reason.

Initial infrastructure:

* Next.js
* Firebase Authentication
* Firestore
* Vercel

Additional services can be introduced later if justified.

---

# 3. Technology Stack

## Application

* Next.js
* TypeScript
* App Router
* React Server Components where appropriate

## Architecture

Use a **Next.js + BFF architecture**.

The browser should communicate primarily with the Daymark application rather than becoming tightly coupled to Firestore.

```text
Browser
   │
   ▼
Next.js Application
   │
   ├── UI / React Components
   ├── Server Components
   ├── Server Actions
   └── BFF / Route Handlers
             │
             ├── Authentication
             ├── Validation
             ├── Authorization
             └── Domain Services
                       │
                       ▼
                 Firebase Admin
                       │
                       ▼
                   Firestore
```

Keep domain and persistence logic outside React components.

---

# 4. Firebase

Firebase provides the initial backend infrastructure.

Use:

* Firebase Authentication
* Firestore
* Firebase Admin SDK

Firebase Storage is **not required for the MVP**, but the architecture should allow it to be introduced later for attachments.

---

# 5. Authentication

Use Firebase Authentication.

Initial authentication should support:

* Email/password
* Email verification
* Secure logout
* Password reset

Google authentication can be added if straightforward but is not required for the first milestone.

Protected application routes must require authentication.

Recommended flow:

```text
/login
   ↓
Firebase authentication
   ↓
Server establishes authenticated session
   ↓
/app/today
```

The server must never trust a user ID supplied directly by the browser.

All user-owned resources must derive ownership from the authenticated identity.

---

# 6. Application Structure

Primary navigation:

```text
Daymark

Today
Notes
Diary
Calendar

────────

Favorites
Archive

────────

Settings
```

Search should remain globally accessible.

Desktop navigation can use a compact sidebar.

Mobile navigation should use an appropriate responsive pattern such as a drawer or simplified navigation.

---

# 7. Today

`Today` is the heart of Daymark.

After authentication, the user should normally land on:

```text
/app/today
```

The page should immediately communicate the current day.

Example:

```text
Tuesday
11 August

Good afternoon.

┌─────────────────────────────────────────┐
│ What's on your mind?                    │
│                                         │
│ Start writing...                        │
└─────────────────────────────────────────┘

TODAY

Diary
You haven't written today.
Write today's entry →

RECENT NOTES

Redis migration notes
Ideas for weekend project
Book notes

ON THIS DAY

11 August 2025
...
```

Do not make this look like an analytics dashboard.

It is a personal starting surface.

---

# 8. Quick Capture

Quick Capture is an important Daymark interaction.

The user should be able to rapidly create content without navigating through multiple pages.

Potential shortcut:

```text
⌘ + K
```

or

```text
Ctrl + K
```

The command interface can provide:

```text
New note
Write today's diary
Search
Go to Notes
Go to Diary
Go to Calendar
```

A dedicated quick-note shortcut can eventually be added.

---

# 9. Notes

Notes are free-form pieces of information.

Examples:

* Ideas
* Technical notes
* Personal thoughts
* Lists
* References
* Plans
* Things to remember

A note should support:

```text
title
content
tags
favorite
pinned
archived
createdAt
updatedAt
```

The title may be optional during initial creation.

If no title exists, Daymark may derive a display title from the first meaningful line.

---

# 10. Notes Experience

Primary route:

```text
/app/notes
```

Provide:

* Recent notes
* All notes
* Pinned notes
* Tag filtering
* Sorting
* Search
* Favorite toggle
* Archive action

Do not make users manually save constantly.

Editing should support autosave.

Display a subtle status:

```text
Saving…
```

then:

```text
Saved
```

The indicator should never dominate the interface.

---

# 11. Diary

Diary entries differ from normal notes.

A diary entry represents a specific day.

Primary routes:

```text
/app/diary
/app/diary/[date]
```

Example:

```text
/app/diary/2026-08-11
```

The diary should encourage writing without forcing structure.

Basic entry:

```text
Tuesday
11 August 2026

How was your day?

[ Editor ]
```

Optional metadata:

```text
mood
tags
favorite
```

Mood must remain optional.

A user should be able to simply write and leave.

---

# 12. One Entry Per Day

For the initial model, Daymark should treat each date as the primary diary entry for that day.

A normalized identifier such as:

```text
2026-08-11
```

can be used.

This makes operations such as:

```text
Get today's diary
Get yesterday's diary
Get entry for date
```

simple and predictable.

The architecture should not unnecessarily prevent supporting multiple journal entries per day in a future version.

---

# 13. Calendar

Route:

```text
/app/calendar
```

Provide a clean monthly calendar.

Days containing diary entries should have a subtle visual indicator.

Example:

```text
August 2026

Mo Tu We Th Fr Sa Su

             1  2
 3  4  5  6  7  8  9
10 ●11 12 13 14 15 16
17 18 19 20 21 22 23
...
```

Selecting a date opens its diary entry.

Navigation should support:

* Previous month
* Next month
* Today

Avoid turning the calendar into a complex scheduling system.

Daymark is not a calendar application.

---

# 14. Timeline

Diary should also provide a chronological timeline.

Example:

```text
August 2026

11 AUG
Tuesday

Today was...

────────────

10 AUG
Monday

Worked on...

────────────

9 AUG
Sunday

...
```

This should be particularly pleasant for browsing older memories.

---

# 15. Editor

The editor is one of the most important parts of the product.

Prioritize:

* Fast loading
* Excellent typography
* Keyboard usability
* Autosave
* Distraction-free writing
* Comfortable long-form editing

A rich editor such as **Tiptap** is a good initial candidate.

Support useful formatting:

* Headings
* Bold
* Italic
* Lists
* Numbered lists
* Quotes
* Code
* Code blocks
* Links
* Horizontal separators

Avoid creating a complicated word processor.

---

# 16. Editor Commands

Eventually support slash commands:

```text
/
```

Opening:

```text
Text
Heading
Bullet list
Numbered list
Quote
Code
Divider
```

This should remain lightweight.

---

# 17. Tags

Both notes and diary entries can have tags.

Examples:

```text
work
personal
idea
project
travel
book
memory
```

Tags should be lightweight organizational tools rather than hierarchical folders.

Support:

* Add tag
* Remove tag
* Browse by tag
* Search tag
* Tag suggestions

Avoid complex tag-management workflows.

---

# 18. Favorites

Any note or diary entry can be favorited.

Route:

```text
/app/favorites
```

Favorites combines both content types.

Example:

```text
Favorites

Notes
  Building my home server
  Project ideas

Diary
  18 July 2026
  2 August 2026
```

---

# 19. Pinning

Notes can optionally be pinned.

Pinned notes appear above normal notes.

Pinning is primarily useful for frequently referenced material.

Diary entries do not initially need pinning.

---

# 20. Archive

Prefer archiving over immediate deletion.

Route:

```text
/app/archive
```

Archived content disappears from normal views.

Users can:

* Restore
* Permanently delete

Permanent deletion should require explicit confirmation.

---

# 21. Search

Provide global search across:

* Note titles
* Note content
* Diary content
* Tags
* Dates where appropriate

Search UI should be accessible from anywhere.

Example:

```text
Search Daymark...

redis

NOTES

Redis architecture
Redis migration commands

DIARY

24 July
Worked on Redis queues...
```

For the initial version, implement the simplest reliable search strategy compatible with Firestore and the expected personal-scale dataset.

Do not introduce Elasticsearch or another search service for the MVP.

The search layer should nevertheless be abstracted enough that a specialized search engine or vector search can be introduced later.

---

# 22. On This Day

A signature Daymark feature should be:

## On This Day

When historical entries exist for the current month/day, surface them on Today.

Example:

```text
On this day

11 August 2025
Started working on...

11 August 2024
Visited...
```

This feature makes the diary increasingly valuable over time.

Keep it subtle and optional.

---

# 23. Firestore Model

Recommended high-level structure:

```text
users/{userId}

users/{userId}/notes/{noteId}

users/{userId}/diary/{date}

users/{userId}/tags/{tagId}
```

---

# 24. User Document

Example:

```json
{
  "displayName": "User",
  "email": "user@example.com",
  "createdAt": "...",
  "updatedAt": "...",
  "preferences": {
    "theme": "system",
    "weekStartsOn": "monday",
    "dateFormat": "DD MMM YYYY"
  }
}
```

Do not store secrets in Firestore user documents.

---

# 25. Note Document

Conceptual model:

```json
{
  "title": "Redis architecture",
  "content": "...",
  "excerpt": "...",
  "tags": [
    "redis",
    "architecture"
  ],
  "favorite": false,
  "pinned": false,
  "archived": false,
  "createdAt": "...",
  "updatedAt": "..."
}
```

The exact representation of rich-editor content should be determined during editor implementation.

Avoid locking domain logic unnecessarily to the editor library.

---

# 26. Diary Document

Conceptual model:

```json
{
  "date": "2026-08-11",
  "title": null,
  "content": "...",
  "mood": null,
  "tags": [
    "personal"
  ],
  "favorite": false,
  "archived": false,
  "createdAt": "...",
  "updatedAt": "..."
}
```

---

# 27. Repository Layer

Do not access Firestore throughout random application components.

Create repository abstractions.

Example:

```text
server/
  repositories/
    notes.repository.ts
    diary.repository.ts
    tags.repository.ts
    users.repository.ts
```

Conceptually:

```text
NotesRepository

create()
get()
list()
update()
archive()
restore()
delete()
```

and:

```text
DiaryRepository

getByDate()
listRange()
upsert()
archive()
restore()
```

This boundary is important for long-term maintainability.

---

# 28. Service Layer

Business behavior should live above repositories.

Example:

```text
server/
  services/
    notes.service.ts
    diary.service.ts
    search.service.ts
    memories.service.ts
```

For example:

```text
MemoriesService
```

can handle:

```text
getOnThisDay()
```

without placing that logic inside React components.

---

# 29. BFF

Suggested API surface:

```text
/api/me

/api/notes
/api/notes/:id

/api/diary
/api/diary/:date

/api/tags

/api/search

/api/favorites

/api/archive
```

Not every interaction must use REST.

Server Actions can be used where they provide a cleaner Next.js implementation.

The important architectural rule is:

> UI → application boundary → domain/service layer → repository → Firestore.

---

# 30. Validation

Use Zod for server-side validation.

Never rely solely on client validation.

Validate:

* IDs
* Dates
* Titles
* Content payloads
* Tags
* Query parameters
* Pagination
* Preferences

---

# 31. Authorization

Every operation must enforce ownership.

A user must never be able to access another user's:

* Notes
* Diary entries
* Tags
* Preferences

Ownership must derive from the authenticated server session.

Never trust something like:

```text
?userId=...
```

as authorization.

---

# 32. Autosave

Autosave is essential.

Desired behavior:

```text
User types
   ↓
short debounce
   ↓
save
   ↓
continue typing
```

Avoid saving on every keystroke.

Handle:

* Pending save
* Successful save
* Failed save
* Retry
* Navigation during pending save

Never silently discard user writing.

---

# 33. Design Direction

Daymark should have a distinctive but restrained visual identity.

Inspirational qualities:

* Linear's precision
* Notion's writing focus
* Apple's restraint
* Modern editorial typography

Do not clone these products.

Build a Daymark-specific identity.

---

# 34. Visual Language

Prefer:

* Neutral surfaces
* Strong typography
* Generous spacing
* Small border radius
* Subtle shadows when needed
* Muted secondary text
* Clear focus states
* Minimal iconography
* Gentle transitions

Avoid:

* Giant gradients
* Glassmorphism everywhere
* Excessive floating cards
* Neon UI
* Dashboard-style metric tiles
* Over-animation

The content should visually dominate the application.

---

# 35. Themes

Support:

```text
Light
Dark
System
```

Both themes should be first-class.

Dark mode should not simply invert colors.

Ensure comfortable contrast for long writing sessions.

---

# 36. Typography

Typography deserves particular attention.

Diary content should feel comfortable to read for extended periods.

Use a high-quality modern sans-serif for the interface.

Optionally consider a subtle serif option for long diary content later.

Maintain readable line lengths.

The editor should not stretch text across extremely wide displays.

---

# 37. Responsive Design

Desktop:

```text
Sidebar | Content
```

Tablet:

```text
Compact sidebar | Content
```

Mobile:

```text
Header
Content
Responsive navigation
```

The editor should receive maximum useful space on small screens.

Do not simply shrink the desktop UI.

---

# 38. Accessibility

Include accessibility from the beginning.

Ensure:

* Keyboard navigation
* Visible focus indicators
* Semantic HTML
* Proper labels
* Accessible dialogs
* Sufficient contrast
* Reduced-motion support
* Screen-reader friendly controls

---

# 39. Performance

Daymark should feel immediate.

Use Server Components where useful.

Avoid shipping unnecessary JavaScript.

Lazy-load heavy editor functionality where appropriate.

Use pagination rather than loading the user's entire history.

Optimize Firestore queries deliberately.

---

# 40. Error Handling

Provide graceful states for:

* Authentication failures
* Network failures
* Firestore failures
* Save failures
* Invalid routes
* Missing entries
* Permission failures

A failed autosave must be clearly communicated.

Never give the impression that writing has been persisted when it has not.

---

# 41. Empty States

Empty states are important because Daymark begins empty.

Example:

```text
Your diary starts here.

Write about today, something you're thinking about,
or something you'd like to remember.

Write today's entry
```

Notes:

```text
Nothing here yet.

Capture an idea, something useful, or simply
something you don't want to forget.

Create a note
```

Keep copy calm and concise.

---

# 42. Settings

Route:

```text
/app/settings
```

Initial settings:

```text
Profile
Appearance
Writing
Data
Account
```

Possible preferences:

* Theme
* Week start
* Date format
* Editor preferences
* Default landing page

---

# 43. Data Portability

Daymark stores personal writing.

The user must not feel trapped inside the application.

Design toward future export support.

Eventually provide:

```text
Export all
Export notes
Export diary
```

Formats:

```text
Markdown
JSON
```

Potentially PDF later.

Import can eventually support Markdown.

---

# 44. Keyboard Experience

Useful shortcuts should gradually include:

```text
⌘/Ctrl + K
Command palette

⌘/Ctrl + N
New note

⌘/Ctrl + Enter
Complete relevant action

Esc
Close dialog / command palette
```

Do not override standard browser/editor shortcuts unnecessarily.

---

# 45. Security

Because diary content may be highly personal, security is important.

At minimum:

* Secure Firebase session handling
* Server-side authorization
* Secure cookies
* CSRF-conscious mutation architecture
* Input validation
* No secrets exposed client-side beyond legitimate Firebase public configuration
* Firebase Admin credentials server-only
* Proper Firestore rules
* Security headers
* Dependency hygiene

Do not log diary or note content unnecessarily.

Application logs should contain operational metadata rather than private writing.

---

# 46. Privacy

Follow a simple rule:

> Personal content should only be processed when necessary to provide the requested feature.

Avoid sending note/diary content to analytics systems.

If AI features are introduced later, they must be explicit features rather than silently processing every entry.

---

# 47. Testing

Include meaningful tests around critical behavior.

Prioritize:

* Authentication
* Authorization
* Repository behavior
* Note CRUD
* Diary upsert
* Autosave
* Archive/restore
* Search
* Date handling

Use end-to-end tests for important flows.

Example:

```text
Login
→ Today
→ Write diary
→ Autosave
→ Reload
→ Entry remains
```

---

# 48. Suggested Source Structure

```text
daymark/
│
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   ├── forgot-password/
│   │   └── verify-email/
│   │
│   ├── (app)/
│   │   ├── today/
│   │   ├── notes/
│   │   ├── diary/
│   │   ├── calendar/
│   │   ├── favorites/
│   │   ├── archive/
│   │   └── settings/
│   │
│   └── api/
│
├── components/
│   ├── app/
│   ├── editor/
│   ├── notes/
│   ├── diary/
│   ├── search/
│   └── ui/
│
├── server/
│   ├── auth/
│   ├── repositories/
│   ├── services/
│   └── firebase/
│
├── lib/
│   ├── validation/
│   ├── dates/
│   └── utils/
│
├── types/
│
├── tests/
│
└── docs/
    ├── master-plan.md
    ├── architecture.md
    └── firestore-schema.md
```

Do not follow this structure blindly if a cleaner implementation emerges.

Maintain separation of concerns.

---

# 49. MVP

The MVP should be intentionally focused.

## Required

### Authentication

* Firebase Authentication
* Login
* Logout
* Email verification
* Password reset
* Protected application

### Application

* Responsive application shell
* Today
* Notes
* Diary
* Calendar
* Search
* Favorites
* Archive
* Settings

### Notes

* Create
* Edit
* Autosave
* Pin
* Favorite
* Tag
* Archive
* Restore
* Delete

### Diary

* Daily entry
* Edit
* Autosave
* Calendar navigation
* Timeline
* Tags
* Favorite
* Archive

### UX

* Command palette
* Quick capture
* Light theme
* Dark theme
* Loading states
* Empty states
* Error states
* Responsive design

---

# 50. Phase 1 — Foundation

Implement:

* Next.js project
* TypeScript
* Styling foundation
* Firebase configuration
* Firebase Admin configuration
* Authentication
* Session handling
* Protected routes
* Application shell
* Sidebar
* Mobile navigation
* Theme system
* Firestore repository foundation
* Validation
* Error handling

Do not start building advanced features before the foundation is stable.

---

# 51. Phase 2 — Notes

Implement:

* Notes repository
* Notes service
* Notes API/actions
* Notes list
* Note editor
* Create
* Edit
* Autosave
* Pinning
* Favorites
* Tags
* Archive

At the end of this phase, Daymark should already function as a useful personal notes application.

---

# 52. Phase 3 — Diary

Implement:

* Diary repository
* Diary service
* Today's diary
* Date-based entries
* Diary editor
* Autosave
* Timeline
* Calendar
* Mood metadata
* Tags
* Favorites

At this point Daymark becomes a functional personal journal.

---

# 53. Phase 4 — Discovery

Implement:

* Global search
* Search filters
* Tag browsing
* Favorites
* Archive management
* On This Day
* Better historical navigation

---

# 54. Phase 5 — UX Polish

Focus heavily on quality.

Implement/refine:

* Command palette
* Quick capture
* Keyboard shortcuts
* Transitions
* Skeletons
* Autosave feedback
* Editor polish
* Responsive behavior
* Accessibility
* Empty states
* Error states
* PWA metadata where useful

Do not confuse additional features with polish.

Spend time making existing interactions excellent.

---

# 55. Future — Reflections

A future **Reflections** feature could summarize personal writing over periods.

Example:

```text
Your Week

7 diary entries
12 notes
4,120 words

You wrote frequently about:

Projects
Learning
Travel

Worth revisiting:

Monday, 3 August
Thursday, 6 August
```

Initially these can be generated using deterministic metadata.

AI-powered interpretation can be explored separately.

---

# 56. Future — AI

Possible future AI features:

* Ask questions across notes
* Semantic search
* Diary summaries
* Weekly reflections
* Monthly reflections
* Automatic tagging
* Related entries
* Writing assistance
* Memory resurfacing

AI must not become a prerequisite for Daymark.

The core product must remain excellent without it.

AI features should be:

* Optional
* Explicit
* Privacy-conscious

---

# 57. Future — Attachments

Possible attachment support:

* Images
* Documents
* Audio
* Voice notes

Firebase Storage can be introduced when needed.

Firestore should store attachment metadata rather than large binary content.

---

# 58. Future — Version History

Because autosave can accidentally overwrite writing, version history could eventually provide:

```text
Current

10 minutes ago

Yesterday

3 August
```

Do not implement complex version control in the MVP.

Keep the data/service architecture compatible with adding it later.

---

# 59. Future — PWA / Offline

Daymark is a strong candidate for eventual PWA support.

Possible capabilities:

* Installable app
* Offline reading
* Offline writing
* Background synchronization

Do not allow offline complexity to delay the initial product.

---

# 60. Future — Personal Insights

Over time Daymark may surface useful personal patterns:

```text
Writing streak

Entries this month

Most used tags

Months with most writing

Recently rediscovered memories
```

These should remain secondary.

Daymark must never turn into a gamified productivity dashboard.

---

# 61. Product Identity

Name:

# Daymark

Concept:

> Mark the days worth remembering.

Possible supporting lines:

> Your notes. Your days. Your story.

or:

> A quiet place for everything worth remembering.

Do not overuse marketing copy inside the authenticated application.

The product itself should remain understated.

---

# 62. Definition of Success

Daymark succeeds when the user can:

1. Open it quickly.
2. Capture a thought immediately.
3. Write about their day comfortably.
4. Trust that their writing is safely persisted.
5. Find something written months ago.
6. Browse previous days naturally.
7. Rediscover forgotten memories.
8. Use the application comfortably from desktop or mobile.
9. Feel that the interface disappears while writing.

The goal is not to build the largest possible note-taking platform.

The goal is to build a **small, polished, trustworthy personal writing environment that becomes more valuable the longer it is used.**

---

# 63. Implementation Guidance for the Coding Agent

When implementing this plan:

1. Read this document completely before making architectural decisions.
2. Inspect the existing repository before generating code.
3. Do not replace established project conventions without a strong reason.
4. Implement incrementally.
5. Keep the application runnable after each major phase.
6. Favor simple, maintainable solutions.
7. Avoid premature infrastructure.
8. Maintain the BFF boundary.
9. Keep Firebase implementation details out of UI components.
10. Treat authentication, authorization, privacy, and autosave reliability as first-class concerns.
11. Build reusable components where reuse genuinely exists.
12. Avoid speculative abstractions.
13. Do not sacrifice UX for feature count.
14. Test critical persistence and authentication flows.
15. Keep documentation synchronized with meaningful architectural changes.

When a decision is ambiguous, prioritize:

```text
Privacy
↓
Data safety
↓
Simplicity
↓
Writing experience
↓
Maintainability
↓
Performance
↓
Additional features
```

The final result should feel like a deliberately designed personal product, not an automatically generated administration interface.
