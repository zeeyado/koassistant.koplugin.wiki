# Using X-Ray

X-Ray generates a browsable reference guide for your book — characters (with aliases and connections), locations, themes, key terms, and a story arc. Think of it like Amazon's X-Ray feature, but AI-powered and available for any book.

## Generating an X-Ray

1. Open a book in KOReader
2. Open the Quick Actions panel (or use a gesture, or the action picker in the book chat dialog)
3. Select **X-Ray**
4. Wait for the AI to analyze your book (this takes a moment, especially for longer books)

The result is saved as an artifact — generate it once, then update it incrementally as you read further.

> **Requires text extraction** to be enabled: Settings → Privacy & Data → Text Extraction → Allow Text Extraction. If you don't want to enable text extraction, use **X-Ray (Simple)** instead — it gives a prose overview using the AI's training knowledge of the book.

X-Ray reads the book text only. It does not use your highlights or notes.

**Narrowing what it tracks.** Before a new X-Ray is built you can pick which categories it covers, from the creation form's "Change X-Ray categories…" button. Three presets: **Full**, **Light** (characters and story arc), and **Character tracking** (people only). On a long novel the narrower picks are considerably cheaper. Set a default for new books in Settings → Reading & Library → X-Ray → Categories for New X-Rays.

## Browsing the X-Ray

Once generated, X-Ray opens in a structured browser. For fiction the categories are:

- **Cast** — characters, with aliases, relationships and descriptions
- **World** — places
- **Ideas** — themes and motifs
- **Lexicon** — key terms
- **Story Arc** — events in order
- **Current State** — where things stand at your reading position (or **Conclusion** on a whole-book X-Ray)

Non-fiction and academic books get their own category sets (Key Figures, Core Concepts, Arguments, Terminology, and so on).

Tap any item for its full description. The entry page shows aliases, its connections as tappable buttons that jump to the linked entry, and an **AI Wiki** button that writes a longer encyclopedia-style article.

Everything else lives behind that page's **More…** button:

- **Chapter Appearances** — the book's table of contents as a tree, with a mention count and a comparison bar at every level. Expand and collapse the branches; tap a chapter to see the actual sentences, and tap one of those to jump there in the book.
- **Your highlights (N)…** — passages you highlighted that mention this entry (only when highlight sharing is on; matched on your device, not sent anywhere)
- **History through checkpoints…** — how this one entry changed across the versions you have built
- **Search terms**, **Rename**, **Merge with another entry**, and **Link with a group member's entry**

## Marking and lookup while you read

This is on by default and is the part most people miss.

- **Underlines.** Words on the page that match an X-Ray entry get a discreet dotted underline. Entities the AI only knows from a checkpoint built ahead of you are dashed instead, so a new name is recognizable before you reach it.
- **Tap a marked word** for a small card: who or what it is, in one sentence. Tap the card for the full entry.
- **Matching selections** — selecting or long-pressing a word that exactly matches an entry opens that entry instead of the dictionary.

All of it is adjustable from the X-Ray popup's **Marking & lookup…** row, and every option can be set per book (Book Settings → X-Ray) as well as globally.

## Keeping it current

X-Ray covers the book up to your current reading position, so it never spoils what you haven't read.

**Automatic X-Ray** (Settings → Reading & Library → X-Ray) keeps it current for you: it builds a spoiler-free introduction, then checkpoints at chapter-sized steps, always keeping the next one ready ahead of you. Reaching a checkpoint installs it instantly. It only runs on WiFi, needs text extraction, and can be turned on for one book or for all books.

You can also update by hand at any time from the X-Ray popup, which offers **Extend…** (continue the same X-Ray) and **Rebuild…** (start fresh).

**Versions.** Every update archives the version it replaces, so nothing is ever silently overwritten. Browse them with **All versions…** in the X-Ray popup or the browser's ☰ menu, and view, restore or delete any of them.

## Section X-Rays

For long books, you can generate X-Rays focused on specific chapters or parts:

1. When triggering X-Ray, the source selection popup lets you pick a section from the table of contents
2. Section X-Rays are stored as separate artifacts, labeled with the section they cover
3. Search and marking work across all X-Rays (main + sections)

## Tips

- **Look up in X-Ray** — highlight any text and use "Look up in X-Ray" for an instant offline lookup, no AI call. It handles multi-word names, which the tap-a-word route cannot.
- **View from the file browser** — long-press a book → **Book Hub (KOA)** for its X-Ray, chats, notebook and settings in one place, without opening the book.
- **Reasoning is pinned off** for X-Ray. On short dense works (papers, technical books) turning it on can noticeably improve the result: Manage Actions → hold **X-Ray** → Edit Settings → Advanced → Reasoning → **Global (use setting)**.
- **Series and projects** — books can be grouped, and a group member's X-Ray can carry what earlier volumes established into later ones. See the README's [Book Groups](https://github.com/zeeyado/koassistant.koplugin#book-groups) section.

For the full reference — merges, duplicate detection, carried entities, the version ladder — see [Reading Analysis Actions](https://github.com/zeeyado/koassistant.koplugin#reading-analysis-actions) in the README.

---

_This page could use screenshots! If you've generated an X-Ray and can share screenshots of the browser, an entry page, the appearances tree, or marked text on a page, please contribute them._
