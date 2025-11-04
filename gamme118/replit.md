# Tower Tactics - Mythological Card Battle

## Overview

Tower Tactics is a turn-based card battle game featuring Slavic and Norse mythology characters. Players build custom decks of 16 cards (12 unit cards and 4 bonus cards) to battle against an AI opponent. The objective is to destroy the enemy's main tower while defending your own. The game features a supply system that increases each turn, unit-based combat with special abilities, and a lootbox progression system for unlocking new cards.

## Recent Changes

**v1.18(alpha) - November 4, 2025**
- Replaced major gods with less significant heroes: Sigurd (replaces Odin), Beowulf (replaces Thor), Svyatogor (replaces Loki) with updated lore descriptions
- Introduced "covert" rarity tier to replace legendary rarity with red color scheme
- Migrated all former legendary cards (Baba Yaga, Firebird, Zmey Gorynych, Koschei, Domovoi, Leshy, Kikimora, Rusalka) to covert rarity
- Fixed lootbox animation bug: corrected card width calculation to properly align the displayed card with the collected card
- Applied darker Bloodborne-inspired UI theme across Menu and Lootbox components (muted grays instead of bright reds)
- Renamed "TRIBE 1" references to "MYTHIC" throughout the application
- Added duplicate prevention in unlockCard function to avoid adding same card multiple times to collection

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server, configured for Replit environment with custom host (`0.0.0.0:5000`), HMR over port 443, and allowed hosts for Replit domains
- Tailwind CSS for utility-first styling with custom CSS variables for theming
- Custom Google Fonts integration: Cinzel (titles), Marcellus SC (menus), IM Fell English (body text)

**State Management**
- Zustand stores for centralized, unopinionated state management:
  - `useCardGame`: Core game state including phase management (menu, deck_builder, lootbox, playing, victory, defeat), turn system, battlefield units, tower health, combat logic, and chat functionality
  - `useDeckBuilder`: Deck construction, card unlocking system, lootbox mechanics, and player collection persistence via localStorage
  - `useAudio`: Audio playback control for background music and sound effects (hit, success, lootbox) with mute toggle

**UI Component Library**
- Radix UI primitives for accessible, unstyled components (dialogs, accordions, dropdowns, tooltips, etc.)
- Custom shadcn/ui components built on Radix primitives with Tailwind styling
- Responsive design with mobile detection hook (`useIsMobile`) at 768px breakpoint
- Mobile-optimized touch targets: cards sized at 130×180px on mobile vs 110×150px on desktop, minimum button heights of 44-50px for accessibility

**Visual Design**
- Bloodborne-inspired dark theme: muted gray gradients (#0f0a0d to #000000), desaturated color palette with subtle accents
- Custom SVG icon system (`CharacterIcon` component) with 18 hand-crafted mythology-themed illustrations for all characters
- Framer Motion for animations and transitions throughout the UI
- Rarity-based color coding: common (gray #6b7280), rare (blue #3b82f6), epic (purple #a855f7), covert (red #ef4444)

**3D Rendering Capabilities**
- React Three Fiber and @react-three/drei for potential 3D graphics
- GLSL shader support via vite-plugin-glsl
- Post-processing effects available through @react-three/postprocessing
- Asset support for GLTF/GLB models and audio formats

### Backend Architecture

**Server Framework**
- Express.js server with TypeScript running on Node.js
- Development mode with Vite middleware for HMR
- Production mode serving pre-built static assets
- Request/response logging middleware with timing metrics for API routes (filtered to `/api` prefix)

**Storage Layer**
- In-memory storage implementation (`MemStorage`) for development/prototyping
- Interface-based design (`IStorage`) allows easy swapping to persistent storage solutions
- Current interface supports basic user CRUD operations (getUser, getUserByUsername, createUser)
- Routes are registered but not yet implemented in `server/routes.ts`

**Data Persistence**
- Drizzle ORM configured for PostgreSQL database integration
- Database schema defined in `shared/schema.ts` with users table
- Drizzle Kit configured for migrations in `./migrations` directory
- Database integration not yet connected to application routes (ready for implementation)
- Frontend uses localStorage for client-side persistence of deck collections and unlocked cards

## External Dependencies

**Build & Development Tools**
- Vite with plugins: @vitejs/plugin-react, @replit/vite-plugin-runtime-error-modal, vite-plugin-glsl
- TypeScript with strict mode enabled
- esbuild for server-side bundling in production

**Database & ORM**
- @neondatabase/serverless for PostgreSQL connections
- Drizzle ORM (drizzle-orm) for type-safe database queries
- Drizzle Kit for schema migrations
- connect-pg-simple for PostgreSQL session storage (installed but not yet configured)

**UI Framework & Components**
- React 18 with React DOM
- @tanstack/react-query for data fetching (configured but not actively used)
- Radix UI component primitives (20+ packages for dialogs, menus, tooltips, etc.)
- Framer Motion for animations
- cmdk for command palette functionality
- class-variance-authority and clsx for conditional styling
- tailwind-merge for Tailwind class merging

**3D Graphics**
- Three.js (peer dependency)
- @react-three/fiber for React integration
- @react-three/drei for helpers and abstractions
- @react-three/postprocessing for effects

**Fonts**
- @fontsource/inter (installed but not actively used in current design)
- Google Fonts: Cinzel, Marcellus SC, IM Fell English (loaded via CDN)

**Audio**
- Native HTML5 Audio API for background music and sound effects
- Audio files: background.mp3, hit.mp3, success.mp3

**Utilities**
- date-fns for date manipulation
- nanoid for unique ID generation
- zod for schema validation (used with Drizzle)