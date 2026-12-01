Modern Editorial / Paper Student Portfolio

Files:
- index.html: page structure
- style.css: all styling and responsive layout
- script.js: mobile navigation and reveal animations

Keep all three files in the same folder. Open index.html in your browser.
Customize the name, profile image, skills, project details, education, and email in index.html.
Google Fonts and Unsplash images use external URLs and need an internet connection.


================================================================================
CHANGELOG — 28 November 2026
================================================================================

--- Change 1: Project Card Redesign (Layout) ---

FILE: projects.html
WHAT CHANGED: Restructured project card HTML to match a modern card design
              (image on top, category badge, title, description, tech tags).

  BEFORE (Lines 38–81):
    <article class="project-card reveal">
        <img src="img/Project-1.png" alt="Web development workspace">
        <div class="project-info">
            <span class="card-number">PROJECT 01</span>
            <h2>Personal Portfolio Website</h2>
            <p>A personal website built using HTML, CSS and JavaScript.</p>
            <div class="tags"><span>HTML</span><span>CSS</span><span>JavaScript</span></div>
            <a href="#">View Project ↗</a>
        </div>
    </article>
    (same pattern for PROJECT 02, 03, 04)

  AFTER (Lines 38–92):
    <article class="project-card reveal" data-modal="modal-1">
        <div class="project-thumb">
            <img src="img/Project-1.png" alt="Personal Portfolio Website">
        </div>
        <div class="project-info">
            <span class="project-category">Web Development</span>
            <h2>Personal Portfolio Website</h2>
            <p>A personal website built using HTML, CSS and JavaScript.</p>
            <div class="project-tags">
                <span>HTML</span><span>CSS</span><span>JavaScript</span>
            </div>
        </div>
    </article>
    (same pattern for all 4 cards, each with data-modal="modal-1" through "modal-4")

  SUMMARY OF HTML CHANGES:
    - Wrapped <img> in a <div class="project-thumb"> container
    - Replaced <span class="card-number">PROJECT 01</span> with <span class="project-category">Web Development</span>
    - Renamed <div class="tags"> to <div class="project-tags">
    - Removed <a href="#">View Project ↗</a> links
    - Added data-modal="modal-X" attribute to each card (for popup feature)


--- Change 2: Project Card Redesign (CSS) ---

FILE: css/style.css
WHAT CHANGED: Replaced old polaroid-style card CSS with modern card layout (3-column
              grid, rounded corners, image cover, category badge, colored tech tags).
              Kept original color scheme (paper/editorial warm tones).

  BEFORE (Lines 356–445):
    .project-grid { grid-template-columns: repeat(2, 1fr); ... }
    .project-card { padding: 10px; background: var(--paper-light); ... }
    .project-card:nth-child(odd) { transform: rotate(-.6deg); }
    .project-card:nth-child(even) { transform: rotate(.6deg); }
    .project-card img { height: 210px; object-fit: contain; background: #eee5d8; }
    .project-info { padding: 18px 20px 22px; }  (duplicated)
    .project-info a { color: var(--red); ... }
    .tags span { border: 1px solid rgba(135,61,66,.3); color: var(--red-dark); border-radius: 30px; }

  AFTER (Lines 356–451):
    .project-grid { grid-template-columns: repeat(3, 1fr); ... }
    .project-card { background: var(--paper-light); border-radius: 12px; overflow: hidden;
                    display: flex; flex-direction: column; }
    .project-card:hover { transform: translateY(-6px); }
    .project-thumb { aspect-ratio: 16/10; overflow: hidden; background: var(--paper-dark); }
    .project-thumb img { object-fit: cover; }  (with hover zoom)
    .project-category { background: rgba(135,61,66,.1); color: var(--red); border-radius: 4px; }
    .project-info h2 { color: var(--ink); }
    .project-info p { color: var(--muted); }
    .project-tags span { background: var(--red); color: #fff; border-radius: 6px; }
    (old .tags styles kept for other pages)

  SUMMARY OF CSS CHANGES:
    - Grid changed from 2 columns to 3 columns
    - Removed polaroid rotation effect (rotate -.6deg / .6deg)
    - Cards now have border-radius: 12px, overflow: hidden
    - Image uses aspect-ratio 16/10 with object-fit: cover (was 210px height, contain)
    - Added .project-category badge style (was .card-number)
    - Added .project-tags with filled red background (was .tags with bordered pills)
    - Added hover zoom on thumbnail image


--- Change 3: Responsive Breakpoint Updates ---

FILE: css/style.css
WHAT CHANGED: Updated responsive rules for the new 3-column project grid.

  BEFORE (at 850px breakpoint, ~Line 660):
    (no project-grid rule)

  AFTER (at 850px breakpoint, ~Line 665):
    .project-grid { grid-template-columns: repeat(2, 1fr); }

  BEFORE (at 600px breakpoint, ~Line 695):
    .home-cards, .about-layout, .project-grid, .skills-grid, .contact-layout {
        grid-template-columns: 1fr;
    }

  AFTER (at 600px breakpoint, ~Line 699):
    .home-cards, .about-layout, .skills-grid, .contact-layout {
        grid-template-columns: 1fr;
    }
    .project-grid { grid-template-columns: 1fr; }


--- Change 4: Project Modal Popup (NEW FEATURE) ---

FILE: projects.html
WHAT CHANGED: Added 4 modal overlay sections (Lines 101–204, new content).
              Each modal contains a full-size image, category badge, title,
              extended description, "What I Did" bullet list, and tech tags.
              No lines existed before — this is entirely new HTML added before </body>.

  NEW CONTENT (Lines 101–204):
    <div class="project-modal-overlay" id="modal-1"> ... </div>
    <div class="project-modal-overlay" id="modal-2"> ... </div>
    <div class="project-modal-overlay" id="modal-3"> ... </div>
    <div class="project-modal-overlay" id="modal-4"> ... </div>

FILE: css/style.css
WHAT CHANGED: Added modal CSS styles (Lines 584–739, new content).
              No lines existed before — inserted above the /* FOOTER */ comment.

  NEW CONTENT INCLUDES:
    .project-modal-overlay — fixed fullscreen dark backdrop with blur
    .project-modal-overlay.active — fade-in visibility toggle
    .project-modal — white card with border-radius, max-width 820px, scrollable
    .modal-close — round close button (X) top-right corner
    .modal-image — full-width image at top of modal
    .modal-body — padding, typography for description + bullet list
    .modal-body .project-tags — tech tag pills inside modal
    .project-card[data-modal] { cursor: pointer; }
    @media (max-width: 600px) — responsive modal padding

FILE: js/script.js
WHAT CHANGED: Added modal JavaScript logic (Lines 82–127, new content).
              Inserted above the existing // CONTACT FORM comment.

  NEW CONTENT (Lines 82–127):
    - Click handler on .project-card[data-modal] to open matching modal
    - Close on clicking .modal-close button
    - Close on clicking the dark backdrop overlay
    - Close on pressing the Escape key
    - Body scroll lock (overflow: hidden) while modal is open


================================================================================
NO NEW PAGES WERE CREATED.
All changes were made to existing files:
  - projects.html
  - css/style.css
  - js/script.js
================================================================================


================================================================================
CHANGELOG — 28 November 2026 (Session 2)
================================================================================

--- Change 5: Dimmer Background Texture on Paper ---

FILE: css/style.css
WHAT CHANGED: Added a subtle grid-line overlay on top of the paper background
              using a ::before pseudo-element. Creates a faint notebook/graph
              paper effect that makes the background feel richer.

  BEFORE (Lines 43–57):
    .paper {
      ...
      overflow: hidden;
    }

  AFTER (Lines 43–87):
    .paper {
      ...
      overflow: hidden;
      position: relative;        /* NEW — needed for ::before */
    }

    /* Dimmer overlay on paper background */
    .paper::before {
      content: "";
      position: absolute;
      inset: 0;
      background:
        repeating-linear-gradient(
          0deg,
          transparent, transparent 28px,
          rgba(77, 54, 44, .04) 28px, rgba(77, 54, 44, .04) 29px
        ),
        repeating-linear-gradient(
          90deg,
          transparent, transparent 28px,
          rgba(77, 54, 44, .03) 28px, rgba(77, 54, 44, .03) 29px
        );
      pointer-events: none;
      z-index: 0;
    }

    .paper > * {
      position: relative;
      z-index: 1;
    }


--- Change 6: Breadcrumb Navigation ---

FILE: css/style.css
WHAT CHANGED: Added breadcrumb styles (Lines 362–392, new content).
              Inserted above the /* INNER PAGES */ comment.

  NEW CSS:
    .breadcrumb { display: flex; gap: 8px; padding: 18px 0; font-size: .82rem; color: var(--muted); }
    .breadcrumb a { color: var(--muted); text-decoration: none; }
    .breadcrumb a:hover { color: var(--red); }
    .breadcrumb .separator { color: var(--line); font-size: .7rem; }
    .breadcrumb .current { color: var(--red); font-weight: 600; }

FILE: about.html
WHAT CHANGED: Added breadcrumb nav after <main class="page-content"> (Line 32–36).

  BEFORE (Line 31–32):
    <main class="page-content">
        <p class="eyebrow">01 / GET TO KNOW ME</p>

  AFTER (Line 31–37):
    <main class="page-content">
        <nav class="breadcrumb" aria-label="Breadcrumb">
            <a href="index.html">Home</a>
            <span class="separator">›</span>
            <span class="current">About</span>
        </nav>
        <p class="eyebrow">01 / GET TO KNOW ME</p>

FILE: projects.html
WHAT CHANGED: Added breadcrumb nav (Line 32–36). Same pattern: Home › Projects

FILE: skills.html
WHAT CHANGED: Added breadcrumb nav (Line 32–36). Same pattern: Home › Skills

FILE: education.html
WHAT CHANGED: Added breadcrumb nav (Line 32–36). Same pattern: Home › Education

FILE: contact.html
WHAT CHANGED: Added breadcrumb nav (Line 32–36). Same pattern: Home › Contact

NOTE: No breadcrumb was added to index.html (Home page) since it is the root.

================================================================================
NO NEW PAGES WERE CREATED.
All changes were made to existing files:
  - about.html, projects.html, skills.html, education.html, contact.html
  - css/style.css
================================================================================
