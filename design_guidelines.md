# CineMatch Design Guidelines

## Design Approach
**Reference-Based Approach**: Drawing inspiration from Netflix's visual richness and IMDb's information density, combined with Notion's clean utility patterns for the profile/data management sections.

## Core Design Principles
- **Cinematic Immersion**: Dark theme with rich visuals that evoke the movie-watching experience
- **Information Clarity**: Clean data presentation for movie details and recommendations
- **Progressive Discovery**: Layered interface that reveals functionality as users engage

## Typography System

**Font Families**:
- Primary: Inter (Google Fonts) - for UI elements, labels, body text
- Display: Poppins (Google Fonts) - for headings, movie titles, hero content

**Hierarchy**:
- Hero Headlines: Poppins 600, 3xl-4xl
- Page Titles: Poppins 600, 2xl-3xl  
- Section Headers: Poppins 600, xl
- Movie Titles: Poppins 500, lg
- Body Text: Inter 400, base
- Metadata (directors, actors): Inter 400, sm
- Captions: Inter 400, xs

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16, 24
- Component padding: p-4 to p-6
- Section spacing: py-12 to py-24
- Card gaps: gap-4 to gap-6
- Container max-width: max-w-7xl

**Grid System**:
- Movie cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Form layouts: Single column with max-w-md
- Dashboard: Flexible grid adapting to content density

## Component Library

### Landing Page
**Hero Section** (80vh):
- Full-width dark gradient background with cinematic tint
- Centered content: App title "CineMatch" (Poppins 600, 4xl), tagline "Find Movies That Feel Like You" (Inter 400, xl)
- Two prominent CTA buttons vertically stacked with gap-4
- Subtle film reel or cinema-themed decorative SVG elements in background
- Footer badge at bottom: "Built by Dani — Powered by AI recommendations" (Inter 400, sm)

### Profile Creation Page
**Clean Form Design**:
- Centered card (max-w-md) with subtle border and elevated shadow
- Form fields with clear labels above inputs
- Input styling: Rounded borders, focus states with subtle glow
- Generous field spacing (space-y-6)
- Large, full-width submit button at bottom

### Movie Entry Interface
**Input Section**:
- Sticky header with page title and subtitle explaining the task
- Search-style input bar with autocomplete suggestions dropdown
- "Add Movie" button adjacent to input (inline)

**Movie Card Grid** (added movies display):
- 3-column grid on desktop, 2 on tablet, 1 on mobile
- Each card: Compact vertical layout with movie poster thumbnail placeholder (16:9 aspect ratio), title, director, genre tags as small pills, IMDb rating with star icon
- Cards have subtle hover elevation effect
- Remove icon in top-right corner of each card

**Proceed Section**:
- Fixed bottom bar with centered "Analyze My Taste" button spanning 2/3 width
- Count indicator showing "X movies added"

### Dashboard Page
**Header Section**:
- User greeting with profile info displayed horizontally
- Quick stats: movies watched count, top genre badge

**Navigation Grid**:
- 4-column grid (2x2) of feature cards
- Each card: Icon at top, feature title, brief description, "Explore" link
- Cards: "General Recommendations", "Movies Similar To...", "Targeted Search", "About Me"
- Generous padding (p-8) with subtle background differentiation

### Recommendation Sections
**Movie Recommendation Cards** (all recommendation views):
- Horizontal card layout on desktop, vertical on mobile
- Left: Movie poster (3:4 aspect ratio, 200px width desktop)
- Right: Content area with title, director name with "Directed by" prefix, genre pills horizontally arranged, IMDb rating with star icon and numeric value, one-line summary (2-line clamp), "Add to Watched" secondary button
- Card spacing: gap-6 between cards, stack vertically

**Controls**:
- "Reshuffle" button positioned top-right of recommendation section
- Icon: shuffle/refresh icon from Heroicons

### Similar Movies Section
**Movie Selector**:
- Dropdown/select interface showing user's watched movies with poster thumbnails
- Selection triggers immediate recommendation update below

### Targeted Search
**Search Form**:
- Three input fields in horizontal row (md+) or stacked (mobile): Actor, Genre (dropdown), Director
- "Search" button below spanning full width
- Results display using same recommendation card pattern

### About Me Section
**Text Input Area**:
- Large textarea (min-h-64) with placeholder text: "Tell us about your movie taste..."
- Character count indicator bottom-right
- "Save Preferences" button below
- AI Insight box: Small card showing detected preferences summary with badge elements for genres/keywords

### Persistent Elements
**Navigation Bar** (present on all authenticated pages):
- Top horizontal bar with app logo/name left, dashboard/profile/logout links right
- Subtle bottom border separation

**Movie Cards** (standardized across app):
- Consistent poster aspect ratios (3:4 for portrait posters)
- Genre pills: Small rounded tags with subtle background
- Rating display: Yellow star icon + numeric value
- All cards maintain 16px border-radius for consistency

## Animation Guidelines
**Minimal, Purposeful Motion**:
- Card hover: Subtle scale (1.02) and shadow elevation over 200ms
- Page transitions: Simple fade-in for new content
- Button interactions: Standard press feedback
- Avoid scroll-triggered animations
- Dropdown/autocomplete: Smooth height expansion (300ms ease)

## Images

**Hero Section Image**:
- Large background image: Cinema/movie theater atmosphere with subtle dark overlay
- Image placement: Full-width, 80vh height, object-fit: cover
- Alternative: Dark gradient with film-themed abstract pattern

**Movie Posters Throughout**:
- Use placeholder rectangles with aspect ratio maintained (3:4)
- Each placeholder: Subtle border, centered text "Poster", dark background
- Actual implementation will use poster URLs from movie database

**Profile/About Sections**:
- No decorative images needed - focus on clean data presentation
- Optional: Small user avatar placeholder (circular, 64px) in dashboard header

## Accessibility
- All form inputs have associated labels
- Buttons have clear, descriptive text
- Focus states clearly visible with outline offset
- Color contrast ratios meet WCAG AA standards for dark theme
- Interactive elements minimum 44px touch target
- Keyboard navigation fully supported through all flows