# Idea-to-Video Workflow App with Next.js + Prisma

## Feature Description
A full-stack application to capture, organize, and execute creative ideas into published videos across multiple YouTube channels.

The system must support:
- **Rapid capture of ideas (Quick Capture)**
- **Lightweight organization (tags, channels, statuses)**
- **Conversion of captures into structured objects (Prompts, Scripts, Videos, Sources, Channels)**
- **A per-channel and per video Kanban board for execution**
- **Tools for script building, source tracking, step-by-step video creation following recipes (steps obtained from tutorials and refined by me)**

The app is built with **Next.js (App Router)**, **Prisma + SQLite** for persistence, and **Server Actions** validated by **Zod**. Tags and relationships are normalized with junction tables.

## Implementation Priority & Dependencies

### Phase 1: Core Creation Workflow (Implement First)
**Goal:** Get from idea → published video as quickly as possible

1. Quick Capture & Inbox
2. Organization & Conversion  
3. Channel Board Workflow
4. Video Step Board Workflow
5. Recipes & Steps (Basic)
6. Search & Tagging (Basic)
7. Supporting Architecture

**Result:** You can capture ideas, convert to videos, track progress, and execute tasks systematically to start publishing content.

### Phase 2: Content Enhancement (Implement After Publishing Videos)
**Goal:** Improve content quality and organization

8. Script Studio
9. Source Hub
10. Search & Tagging (Advanced features)

**Result:** Enhanced writing workflow and better source organization for higher quality content.

### Phase 3: Optimization & Analysis (Implement After Workflow Established)
**Goal:** Data-driven optimization and advanced planning

11. Scene Studio
12. Performance Analytics
13. Competitor Research

**Result:** Advanced visual planning, performance insights, and strategic competitive analysis.

**Note:** Performance Analytics and Competitor Research are non-blocking - they enhance the workflow but don't prevent video creation. Focus on Phase 1 to start publishing, then iterate.

---

## Documentation References
- [Next.js App Router docs](https://nextjs.org/docs/app)
- [Prisma ORM docs](https://www.prisma.io/docs)
- [Zod validation library](https://zod.dev)
- [SQLite FTS5](https://www.sqlite.org/fts5.html)

## Technical Architecture & Design Decisions

### Core Design Principles
- **Sources**: Normalized entities with relationships, never duplicated URL strings
- **Styles**: Text prompts for AI generation, not CSS/visual styling definitions  
- **Recipes**: Many-to-many channel relationships for maximum flexibility
- **JSON Usage**: Only for entity-specific data, not for shared/queryable content

### Style System Architecture
- Style = reusable text prompts for AI image generation (NOT CSS styling)
- Hierarchical application: Channel → Video → Scene inheritance with override capability
- Category-based organization within prompt system to distinguish from other prompt types
- Style resolution: Scene overrides Video overrides Channel defaults

### Source Management Architecture
- Normalized source entities with rich metadata (author, type, duration, description)
- Deduplication critical for cross-project efficiency and consistency
- Relationship-based references throughout system (never store URLs as strings)
- Optimized for sharing, discovery, and cross-reference analysis

### Recipe Application Architecture
- Many-to-many recipe-channel relationships for maximum reusability
- Video-level overrides of channel defaults with full traceability
- Step instantiation creates individual progress tracking records
- Recipe versioning and evolution tracking for process improvement


---

## Feature Categories, User Stories, and Acceptance Criteria

### 1. Quick Capture & Inbox
**User Stories**
- As a creator, I can quickly add a Capture with just a title so that I never lose an idea.
- As a creator, I can optionally add one tag and one channel when capturing so I can retrieve ideas faster later.
- As a creator, I can view my Captures in an Inbox ordered by newest first so I can review what I just saved.
- As a creator, I can delete, edit, convert or archive a Capture so it doesn’t clutter my Inbox once I’ve reviewed it.

**Acceptance Criteria**
- Quick Add input creates a new Capture visible in Inbox within 500ms of submission
- Captures default to `status = inbox` and appear at top of chronological list
- Optional tag/channel attachment via dropdown menus during capture creation
- Archiving sets status to `archived` and removes from Inbox view immediately
- Editing supports inline modification of title, note, tags, and channel
- Deleting requires explicit confirmation and permanently removes record within 2 seconds

---

### 2. Organization & Conversion
**User Stories**
- As a creator, I can convert a Capture into a Prompt so that reusable text templates are easy to find.
- As a creator, I can convert a Capture into a Script so that I can start drafting a video directly.
- As a creator, I can convert a Capture into a Video idea so that I can track its progress on the Board.
- As a creator, I can convert a Capture into a Source so that I can track where the source ideas and workflows are from.
- As a creator, I can convert a Capture into a Channel so that I can establish a new channel idea.
- As a creator, I want tags and channels to carry over when converting so my organization remains consistent.

**Acceptance Criteria**
- Convert actions exist for Prompt, Script, Source and Video and Channel
- Source URLs are deduplicated - same URL creates single Source record
- Converted objects retain title, note, tags, and source reference
- Capture status updates to `converted` and disappears from Inbox

---

### 3. Channel Board Workflow
**User Stories**
- As a creator, I can view all Videos for a channel on a Kanban board grouped by status so I know exactly what's in progress
- As a creator, I can drag a Video card from one lane to another so I can update its workflow stage without editing forms
- As a creator, I can see tags, source icons, and mini checklists on cards so I instantly know what's missing
- As a creator, I can see a daily goal indicator so I know if I've published my target videos today (Goal 1 per day, 7 per week on rotating channels)
- As a creator, I can apply a style prompt that will apply to the whole channel's videos
- As a creator, I can drill down to a video's step board to see detailed progress

**Acceptance Criteria**
- Board displays Videos filtered by channel with lazy loading for 100+ videos
- Lanes correspond to Video.status values (Idea | Writing | Assets | Editing | Published) with video counts per lane
- Drag-and-drop updates Video status within 300ms and persists change immediately
- Each card shows metadata: tags, channel, source, checklist progress percentage (0-100%)
- Style prompts are visible at channel level with override indicators
- Cards navigate to video step boards within 200ms of click

---

### 4. Video Step Board Workflow
**User Stories**
- As a creator, I can view all steps for a video on a Kanban board grouped by status so I know exactly what tasks are in progress, blocked, or complete
- As a creator, I can apply a recipe to a video so I get a structured checklist of proven tasks that will guide me through successful video creation
- As a creator, I can drag a step card from one status lane to another so I can quickly update progress without opening forms
- As a creator, I can see recipe source and tool preferences for each step so I know exactly what resources to use and which tools work best
- As a creator, I can navigate back to the channel board so I can see progress across all videos in my pipeline

**Acceptance Criteria**
- Board displays Steps filtered by video
- Lanes correspond to Step.status values (ToDo | Doing | Done)
- Drag-and-drop updates Step status and persists change
- Each card shows metadata: Recipe source, step type, tool, video context
- Breadcrumb navigation shows Channel → Video → Steps hierarchy
- Recipe application creates steps visible on this board

---

### 5. Script Studio
**User Stories**
- As a creator, I can open a script in a dedicated workspace so I can focus while writing.
- As a creator, I can see the script outline in one pane and related prompts/styles in another so I can assemble scenes efficiently.
- As a creator, I can drag a Prompt into a Script scene so I can apply a style or character prompt easily.
- As a creator, I can drag a style prompt into a Script if it differs from channel style

**Acceptance Criteria**
- Split view exists: script outline vs. prompt bank/assets.
- Prompts linked through `ScriptPrompt` are visible and draggable.
- Style is visible if unique from channel 

---

### 6. Scene Studio
**User Stories**
- As a creator, I can break down a script scene into visual components (background, characters, objects) so I can plan image generation precisely
- As a creator, I can position scene components visually so I can see how the final scene will be composed
- As a creator, I can apply different style prompts to individual scene elements so each component has appropriate visual treatment
- As a creator, I can see the scene breakdown alongside the script text so I can ensure visual consistency with the narrative
- As a creator, I can export scene component descriptions as AI generation prompts so I can create the actual visual assets

**Acceptance Criteria**
- Scene component editor with structured fields: background, characters, character actions, objects
- Visual positioning interface for arranging scene elements spatially
- Style prompt application at individual component level (not just scene-wide)
- Side-by-side view of script text and scene breakdown for context
- Export functionality generating structured prompts for AI image generation
- Component reuse across scenes within the same script

---

### 7. Source Hub
**User Stories**
- As a creator, I can open a Source page (e.g., a YouTube tutorial) so I can see everything I derived from that resource.
- As a creator, I can click from a Prompt/Script back to its Source so I remember where the idea came from.
- As a creator, I can group by Source so I don't end up with duplicates.
- As a creator, I can view source metadata like author, type, description and duration so I can better organize my references.

**Acceptance Criteria**
- Prompts, Scripts, Channels and Videos display their Source information
- UI allows browsing items grouped by Source
- Source metadata (author, type, description, duration) is accessible and searchable

---

### 8. Performance Analytics
**User Stories**
- As a creator, I can view video performance metrics (views, engagement, watch time) so I can understand what content resonates with my audience
- As a creator, I can compare performance across videos and channels so I can optimize my content strategy
- As a creator, I can see which sources and recipes lead to best performing content so I can replicate successful approaches
- As a creator, I can track daily/weekly performance against my publishing goals so I stay on target
- As a creator, I can identify trending topics and successful formats so I can adapt my content planning

**Acceptance Criteria**
- YouTube API integration for automated metrics collection
- Performance dashboard displaying key metrics: views, watch time, engagement rate, subscriber growth
- Comparative analysis tools for video-to-video and channel-to-channel performance
- Source and recipe performance correlation analysis
- Goal tracking with visual progress indicators (1 video/day, 7/week targets)
- Performance trend analysis over configurable time periods
- Export functionality for external analysis and reporting

---


### 9. Competitor Research
**User Stories**
- As a creator, I can log competitor channels with their strengths/weaknesses so I can benchmark my progress.
- As a creator, I can attach competitor info to a channel so my research is organized.

**Acceptance Criteria**
- Competitor entries link to a channel.
- Each entry supports name, description, strengths, weaknesses.
- Competitors are visible on channel detail pages.

---

### 10. Recipes & Steps
**User Stories**
- As a creator, I can define reusable Recipes (multi-step workflows) so I can systematically repeat successful video creation methods and avoid missing critical steps
- As a creator, I can create structured Steps within a Recipe (like prompt generation → scene creation → video editing) so I have a clear workflow template for different types of content
- As a creator, I can instantiate a Recipe for a specific video so it creates individual trackable Steps I can manage through completion
- As a creator, I can categorize each Step by type (free text, prompt generation, image generation, video generation) and specify preferred AI tools or reference websites so I know exactly what resources to use at each stage
- As a creator, I can apply recipes at both video and channel levels so I can have consistent processes across my entire content pipeline while allowing for project-specific customization

**Acceptance Criteria**
- Recipes can be created with linked steps
- Each step includes type, tool preference, and ordering
- Applying a recipe to a video creates individual step tracking items
- Recipes can be applied to channels as defaults for all videos
- Video-level recipe applications can override channel defaults


---

### 11. Search & Tagging
**User Stories**
- As a creator, I can filter Captures by tag/channel so I can find things quickly.
- As a creator, I can search Prompts, Scripts, and Videos by keyword so I don’t lose ideas.
- As a creator, I want tags to be reusable across different types of content so I can maintain consistent organization
- As a creator, I want full-text search so I can search inside long script content.

**Acceptance Criteria**
- Filter chips exist on Inbox and Library pages with active filter counts
- Keyword search returns results within 500ms across all content types
- Tagging system maintains consistency across all entities with autocomplete suggestions
- Full-text search includes content within scripts with result highlighting and relevance scoring
- Search results paginated at 20 items per page with infinite scroll option
- Advanced filters support date ranges, source types, and content status

---

### 12. Supporting Architecture
**User Stories**
- As a developer, I want all CRUD in Server Actions so I can keep everything internal.
- As a developer, I want Zod validation on every input so invalid data never reaches the DB.
- As a developer, I want consistent error messages so users always know what went wrong.
- As a developer, I want revalidation wired up so UI always shows the latest state without reloads.
- As a developer, I want lightweight logs so I can debug why something failed.
- As a developer, I want strict TypeScript and linting so the codebase is predictable.

**Acceptance Criteria**
- All mutations implemented as Server Actions.
- Zod schemas exist for Capture, Prompt, Script, Video, and Recipe inputs.
- Errors formatted into consistent shape (message, code, field errors).
- UI revalidates Inbox, Board, and Script Studio after mutations.
- Mutation logs include action name and affected ids.
- TSConfig is strict; ESLint/Prettier enforced.  


