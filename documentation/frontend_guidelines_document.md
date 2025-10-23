# Frontend Guideline Document

This document outlines the frontend setup for the hospital queue management system. It explains how the user interface is built, styled, organized, and tested. Anyone—technical or not—can use these guidelines to understand how the frontend works and why it’s structured this way.

## 1. Frontend Architecture

**Framework and Libraries**
- **Next.js 15 (app directory):** Provides file-based routing, server-side rendering (SSR), and React Server Components.
- **TypeScript:** Adds type safety to catch errors early.
- **shadcn/ui:** A set of pre-built, accessible React UI components.
- **Tailwind CSS:** Utility-first CSS framework for rapid, consistent styling.

**How It Supports Scalability, Maintainability, and Performance**
- **Scalability:** Component-based structure lets us add new screens or features without touching unrelated code.
- **Maintainability:** TypeScript and clear folder conventions make it easy for any developer to understand and modify code.
- **Performance:** SSR and static generation deliver fast page loads. Tailwind’s built-in purge removes unused CSS, and dynamic imports split code only when needed.

## 2. Design Principles

1. **Usability:** Interfaces are simple and intuitive. Buttons, labels, and messages use clear language (e.g., “Call Next Patient”).
2. **Accessibility:** All components follow WCAG guidelines—proper ARIA attributes, keyboard navigation, and sufficient color contrast.
3. **Responsiveness:** Layouts adapt smoothly from large display boards (Wall Mounted TVs) down to mobile phones used by staff on the go.
4. **Consistency:** Reuse the same UI patterns (buttons, dialogs, notifications) across all pages.

**How These Are Applied**
- Form controls (inputs, selects) have visible focus outlines and labels.
- Landing dashboard and queue boards use grid or flex layouts that reflow on smaller screens.
- Error and success messages use consistent color and iconography throughout.

## 3. Styling and Theming

**Styling Approach**
- **Tailwind CSS (utility-first):** Write classes like `bg-blue-500 text-white px-4 py-2` instead of custom CSS files.
- **Component Variants:** Each shadcn/ui component has pre-configured variants (e.g., `size="sm"`, `variant="outline"`).

**Theming**
- **Light & Dark Mode:** Toggled via a single CSS class (`.light`/`.dark`) on the `<html>` element.
- **Theme Configuration:** Handled in a React context; use Tailwind’s `dark:` variants.

**Visual Style**
- **Overall Style:** Modern flat design with subtle glassmorphism on primary display panels (slightly blurred backgrounds with light borders).
- **Color Palette:**
  • Primary Blue: `#2563EB` (blue-500)  
  • Accent Green: `#10B981` (emerald-500)  
  • Neutral Dark: `#374151` (gray-700)  
  • Neutral Light: `#F3F4F6` (gray-100)  
  • Error Red: `#EF4444` (red-500)  
  • Success Green: `#34D399` (green-400)
- **Dark Mode Mapping:**  
  • Primary Blue → `#1D4ED8` (blue-700)  
  • Neutral Light → `#1F2937` (gray-800)

**Font**
- **Primary Font:** Inter (sans-serif).  
- **Fallback:** System UI fonts.  
- **Usage:** Headlines at 600 weight; body text at 400 weight.

## 4. Component Structure

**Organization**
- `/app/` – Application routes and layouts.  
- `/components/` – Reusable bits (buttons, cards, modals).  
- `/ui/` – Custom wrappers around shadcn/ui for shared variants.  
- `/hooks/` – Custom React hooks (e.g., useTheme, useAuth).  
- `/utils/` – Helper functions (formatDate, validatePhone).

**Reusability**
- Each component is self-contained: it has its own types, styles, and tests.  
- Shared props and variants allow consistency without duplication.

**Why Component-Based**
- Changes in one place propagate everywhere—no hunting through CSS files.  
- Easier to test small pieces in isolation.

## 5. State Management

**Approach**
- **Server State:** React Query (or SWR) to fetch and cache data from the PHP API.  
- **Local UI State:** React Context for theme and authentication status.  
- **Global State:** Minimal—only for cross-component needs (e.g., theme, user profile).

**Sharing State**
- Components subscribe to queries by key (e.g., `['queue', queueId]`).  
- Context providers at the top layout share theme and user data without prop drilling.

## 6. Routing and Navigation

**Routing**
- **Next.js File System:** `/app/queues/[id]/page.tsx` → `/queues/{id}` URL.  
- **Nested Layouts:** Shared headers or sidebars defined in `layout.tsx` at each folder level.

**Navigation**
- **Link Component:** Next’s `<Link>` for client-side transitions (fast, no full reload).  
- **Active States:** Menu items highlight automatically based on the current route.

## 7. Performance Optimization

1. **Code Splitting & Lazy Loading:** Dynamic `import()` for large modules (charts, maps).  
2. **Image Optimization:** Next/Image for responsive, WebP-enabled delivery.  
3. **Caching:** React Query keeps data fresh but avoids unnecessary refetches.  
4. **CSS Purge:** Tailwind removes unused classes.  
5. **Server-Side Rendering:** Critical pages render on the server for the fastest first paint.

Together, these ensure snappy load times—even on slower networks.

## 8. Testing and Quality Assurance

**Unit Tests**
- **Jest + React Testing Library:** Test individual components and hooks.

**Integration Tests**
- **Vitest or Jest:** Test how multiple components render together (e.g., queue list + call button).

**End-to-End (E2E) Tests**
- **Cypress:** Simulate real user flows (doctor logging in, calling a patient, display board update).

**Linting & Formatting**
- **ESLint (with TypeScript plugin):** Enforce code quality and prevent errors.  
- **Prettier:** Standardize formatting.

**Continuous Integration**
- Run lint, type checks, and tests on every pull request to ensure nothing breaks.

## 9. Conclusion and Overall Frontend Summary

This frontend combines Next.js’s modern routing and rendering with TypeScript’s safety and Tailwind’s speed. Our design principles—usability, accessibility, and responsiveness—guide every interface decision. Theming and color palettes keep the look consistent, while component and state management patterns make development predictable and maintainable. Performance optimizations and a solid testing strategy guarantee a reliable, fast user experience.

By following these guidelines, we ensure that the hospital queue system is not only secure and robust on the backend but also clear, efficient, and user-friendly on the frontend. Anyone new to the project will find a consistent architecture, familiar patterns, and a straightforward path to contribute or extend features.