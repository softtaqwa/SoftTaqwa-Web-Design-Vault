# Product Requirements Document (PRD)

## SoftTaqwa Web Design Vault

**Product name:** WebDesignVault\
**Repository:** `SoftTaqwa-Web-Design-Vault`\
**Brand:** by SoftTaqwa\
**Document version:** 1.0\
**GitHub link:** `https://github.com/softtaqwa/SoftTaqwa-Web-Design-Vault`\
**Status:** Initial product specification\
**Date:** 7 December 2026

------------------------------------------------------------------------

## 1. Product Overview

### 1.1 Product summary

SoftTaqwa Web Design Vault is a responsive website-design showcase
platform that organizes and presents website templates, UI/UX concepts,
frontend projects, and reusable interface components in one searchable
collection.

Visitors browse the homepage, explore a design category, select an
individual project, and view its details and live preview where
available. The Vault is the discovery and presentation layer; each
showcased website may remain a separate standalone project or
deployment.

### 1.2 Product vision

Create a polished, easy-to-navigate digital library that showcases
SoftTaqwa's web design and frontend work, makes projects easy to
discover, and can grow from a small static collection into a larger
managed catalog.

### 1.3 Tagline

**One Vault. Endless Web Design Inspiration.**

### 1.4 Problem statement

Website projects are often scattered across repositories, deployments,
and design files. Visitors have no single place to browse them by
category, compare their visual direction, or open a project preview. The
Vault solves this by providing a consistent catalog and a dedicated
presentation page for every project.

### 1.5 Product goals

-   Present SoftTaqwa website and UI projects in one branded
    destination.
-   Make category-based discovery intuitive.
-   Give each project a dedicated details and preview page.
-   Support search, filtering, and sorting as the collection grows.
-   Deliver a strong experience on desktop, tablet, and mobile.
-   Keep the initial implementation simple and inexpensive to maintain.
-   Establish a data structure that can later support an admin panel or
    CMS.

### 1.6 Non-goals for the initial release

-   Building every showcased website inside the Vault.
-   Providing a full website builder or design editor.
-   User accounts, public submissions, comments, or social networking.
-   Paid templates, checkout, licensing, or marketplace transactions.
-   Guaranteed iframe embedding for third-party websites.
-   A complex backend or admin dashboard in Version 1.

------------------------------------------------------------------------

## 2. Target Users and Use Cases

### 2.1 Primary audiences

1.  **Potential clients:** Review SoftTaqwa's range and quality of work.
2.  **Developers and designers:** Explore implementation examples and
    design inspiration.
3.  **Recruiters and collaborators:** Understand the team's capabilities
    through real projects.
4.  **General visitors:** Browse modern website layouts and UI concepts.

### 2.2 Key user stories

-   As a visitor, I want to understand what the Vault offers as soon as
    I open the homepage.
-   As a visitor, I want to browse the eight main categories.
-   As a visitor, I want to open a category and see its projects in a
    consistent card grid.
-   As a visitor, I want to search projects by name or keyword.
-   As a visitor, I want to filter projects by technology and sort them
    by recency or name.
-   As a visitor, I want to open a project page and understand its
    purpose, features, and technology stack.
-   As a visitor, I want to preview the actual website or open its
    deployed URL.
-   As a visitor, I want the experience to work well on my phone.
-   As the site maintainer, I want to add a project by updating
    structured data without rebuilding the page layout.

------------------------------------------------------------------------

## 3. Information Architecture

### 3.1 Main navigation

-   Home
-   Categories
-   Explore Designs
-   About
-   Contact

A search control should be available in the header. The navigation
should collapse into a mobile menu on smaller screens.

### 3.2 Page hierarchy

``` text
/
├── /categories
├── /category/landing-pages
├── /category/business-websites
├── /category/portfolio-websites
├── /category/e-commerce
├── /category/dashboards
├── /category/saas-platforms
├── /category/ui-ux-concepts
├── /category/frontend-components
├── /project/:slug
├── /about
└── /contact
```

### 3.3 Core categories

1.  Landing Pages
2.  Business Websites
3.  Portfolio Websites
4.  E-Commerce Websites
5.  Dashboard & Admin Panels
6.  SaaS Platforms
7.  UI/UX Concepts
8.  Reusable Frontend Components

Category names and slugs should be maintained in one central data source
to avoid inconsistent labels and URLs.

------------------------------------------------------------------------

## 4. Functional Requirements

Priority definitions: - **P0 --- Must have:** Required for the first
public release. - **P1 --- Should have:** Important improvement, can
follow the core build. - **P2 --- Could have:** Future enhancement.

### 4.1 Global layout and navigation

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  NAV-01                  Display a consistent    P0
                          header and footer       
                          across the main site.   

  NAV-02                  Provide working links   P0
                          to all primary pages.   

  NAV-03                  Show the active         P1
                          navigation state where  
                          appropriate.            

  NAV-04                  Provide a responsive    P0
                          mobile navigation menu. 

  NAV-05                  Include a visible       P0
                          SoftTaqwa /             
                          WebDesignVault brand    
                          identity.               

  NAV-06                  Provide a not-found     P1
                          page for invalid        
                          routes.                 
  -----------------------------------------------------------------------

### 4.2 Homepage

The homepage is the main entry point and must communicate the purpose of
the Vault clearly.

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  HOME-01                 Display a hero          P0
                          headline, short         
                          description, and        
                          primary call to action. 

  HOME-02                 Provide an "Explore     P0
                          Designs" action that    
                          moves to the            
                          collection.             

  HOME-03                 Display collection      P1
                          statistics using real   
                          catalog data.           

  HOME-04                 Display all eight       P0
                          category cards.         

  HOME-05                 Display a Featured      P0
                          Projects section.       

  HOME-06                 Display a Latest        P1
                          Projects section.       

  HOME-07                 Include an About /      P1
                          brand introduction      
                          section.                

  HOME-08                 Include a complete      P0
                          footer with useful      
                          links and company       
                          information.            

  HOME-09                 Never show fabricated   P0
                          project counts or       
                          statistics.             
  -----------------------------------------------------------------------

Recommended homepage section order: 1. Header / navigation 2. Hero
section 3. Collection statistics 4. Explore categories 5. Featured
projects 6. Latest projects 7. About WebDesignVault / SoftTaqwa 8.
Footer

### 4.3 Category listing page

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  CAT-01                  Each category has a     P0
                          dedicated, shareable    
                          URL.                    

  CAT-02                  Display category title, P0
                          description, and        
                          project count.          

  CAT-03                  Display projects        P0
                          belonging to the        
                          selected category only. 

  CAT-04                  Provide search within   P1
                          the category.           

  CAT-05                  Provide technology      P1
                          filters.                

  CAT-06                  Provide sorting by      P1
                          newest and alphabetical 
                          order.                  

  CAT-07                  Show a helpful empty    P0
                          state when no projects  
                          match.                  

  CAT-08                  Provide pagination or   P2
                          "Load more" if the      
                          collection becomes      
                          large.                  
  -----------------------------------------------------------------------

### 4.4 Project cards

Every project card should use a consistent layout and show: - Project
thumbnail / screenshot. - Project title. - Short summary. - Category. -
Technology tags. - Optional featured or new label, only when accurate. -
A clear "View Project" action.

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  CARD-01                 Cards must link to the  P0
                          correct project details 
                          route.                  

  CARD-02                 Images must have        P0
                          meaningful alternative  
                          text.                   

  CARD-03                 Missing images must use P0
                          a designed fallback.    

  CARD-04                 Cards must remain       P0
                          readable and usable at  
                          all breakpoints.        

  CARD-05                 Hover effects must not  P0
                          be the only way to      
                          reveal important        
                          information.            
  -----------------------------------------------------------------------

### 4.5 Project details and preview page

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  PROJ-01                 Every project has a     P0
                          unique slug and details 
                          page.                   

  PROJ-02                 Display project name,   P0
                          category, summary, and  
                          full description.       

  PROJ-03                 Display technology      P0
                          stack and project       
                          features.               

  PROJ-04                 Display a large preview P0
                          image or screenshot.    

  PROJ-05                 Provide an external     P0
                          "Visit Live Website"    
                          link when a live URL    
                          exists.                 

  PROJ-06                 Provide a               P1
                          GitHub/source-code link 
                          when one exists.        

  PROJ-07                 Show an embedded        P1
                          preview only when the   
                          target site permits     
                          embedding.              

  PROJ-08                 Clearly explain when an P0
                          embedded preview is     
                          unavailable and provide 
                          an external link        
                          instead.                

  PROJ-09                 Show related projects   P1
                          from the same category. 

  PROJ-10                 Provide a route back to P0
                          the parent category.    
  -----------------------------------------------------------------------

**Preview behavior:** An iframe may be used for eligible projects. Some
websites block embedding through browser security headers such as
`X-Frame-Options` or Content Security Policy. The application must not
treat an iframe failure as a broken project. In that case, show the
project screenshot and an external link that opens the live website in a
new tab.

### 4.6 Search, filtering, and sorting

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  SRCH-01                 Search project title,   P1
                          description, category,  
                          and technology tags.    

  SRCH-02                 Search results should   P1
                          update without          
                          requiring a full page   
                          reload.                 

  SRCH-03                 Allow filtering by      P1
                          category.               

  SRCH-04                 Allow filtering by      P1
                          technology.             

  SRCH-05                 Allow sorting by newest P1
                          and alphabetical order. 

  SRCH-06                 Provide a clear action  P1
                          to reset filters.       

  SRCH-07                 Show a useful           P0
                          no-results message.     
  -----------------------------------------------------------------------

### 4.7 About and contact

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  INFO-01                 About page explains the P1
                          purpose of              
                          WebDesignVault and its  
                          relationship to         
                          SoftTaqwa.              

  INFO-02                 Contact page displays   P1
                          approved contact        
                          channels.               

  INFO-03                 External social links   P1
                          open safely in a new    
                          tab.                    
  -----------------------------------------------------------------------

Contact details must be confirmed by the site owner before publication.
Do not invent email addresses, phone numbers, social accounts, or
physical addresses.

------------------------------------------------------------------------

## 5. Content and Data Requirements

### 5.1 Category data model

Each category should contain: - `id` - `name` - `slug` - `description` -
`thumbnail` - `displayOrder`

Example:

``` js
{
  id: "landing-pages",
  name: "Landing Pages",
  slug: "landing-pages",
  description: "Creative and conversion-focused landing page designs.",
  thumbnail: "/images/categories/landing-pages.webp",
  displayOrder: 1
}
```

### 5.2 Project data model

Each project should contain: - `id` - `title` - `slug` - `categoryId` -
`shortDescription` - `description` - `thumbnail` - `previewImage` -
`technologies` (array) - `features` (array) - `liveUrl` (optional) -
`sourceUrl` (optional) - `previewMode` (`iframe` or `external`) -
`featured` (boolean) - `createdAt` - `updatedAt` - `status` (`published`
or `draft`) - `responsive` (boolean, based on actual testing)

Example:

``` js
{
  id: "startup-landing-page",
  title: "Startup Landing Page",
  slug: "startup-landing-page",
  categoryId: "landing-pages",
  shortDescription: "A modern landing page for a growing startup.",
  description: "A responsive marketing website concept with clear calls to action.",
  thumbnail: "/images/projects/startup-landing-page-thumb.webp",
  previewImage: "/images/projects/startup-landing-page-full.webp",
  technologies: ["React", "Tailwind CSS"],
  features: ["Responsive layout", "Pricing section", "Contact CTA"],
  liveUrl: "https://example.com",
  sourceUrl: null,
  previewMode: "external",
  featured: false,
  createdAt: "2026-12-01",
  updatedAt: "2026-12-01",
  status: "published",
  responsive: true
}
```

The example URL is illustrative only and must be replaced with a real
project URL before publication.

### 5.3 Content rules

-   Only published projects appear publicly.
-   Project titles and slugs must be unique.
-   Every published project must have a category, summary, and
    thumbnail.
-   Live and source links are optional, but must be validated before
    display.
-   Do not claim that a project is responsive unless it has been tested.
-   Do not show made-up ratings, popularity metrics, or project counts.
-   Use optimized image formats such as WebP or AVIF where supported.
-   Provide descriptive alt text for project images.

------------------------------------------------------------------------

## 6. Design and User Experience Requirements

### 6.1 Visual direction

**Style:** Modern, minimal, premium, portfolio-focused.

Suggested direction: - Dark-first visual theme with an optional light
theme in a later release. - Deep charcoal / navy surfaces. - A
restrained violet or indigo accent. - High-contrast typography. -
Generous whitespace and consistent spacing. - Rounded cards with subtle
borders. - Refined hover and focus states. - Large, clear project
thumbnails.

### 6.2 Suggested design tokens

  Token         Suggested value   Usage
  ------------- ----------------- --------------------------------
  Background    `#10111B`         Main page background
  Surface       `#1C1E2B`         Cards and panels
  Accent        `#7C5CFC`         Primary actions and highlights
  Accent soft   `#A78BFA`         Secondary accent
  Text          `#F8FAFC`         Main text
  Muted text    `#A1A1AA`         Supporting text
  Border        `#303244`         Subtle separators

These are initial design suggestions and may be adjusted during
implementation.

### 6.3 Responsive behavior

-   **Mobile:** One-column project grid, compact header, stacked
    content, touch-friendly controls.
-   **Tablet:** Two-column project grid where space permits.
-   **Desktop:** Three or four-column project grid depending on
    available width.
-   Avoid horizontal overflow at all supported viewport sizes.
-   Images must preserve their intended aspect ratio and crop
    consistently.

### 6.4 Interaction and accessibility

-   All interactive elements must be keyboard accessible.
-   Visible focus indicators are required.
-   Use semantic HTML landmarks and heading order.
-   Maintain sufficient text and control contrast.
-   Buttons and links must have clear labels.
-   Respect reduced-motion preferences.
-   Do not rely on color alone to communicate status.

------------------------------------------------------------------------

## 7. Technical Requirements and Architecture

### 7.1 Recommended Version 1 stack

-   **Framework:** React
-   **Build tool:** Vite
-   **Styling:** Tailwind CSS
-   **Routing:** React Router
-   **Icons:** Lucide React
-   **Content source:** Local JavaScript or JSON data files
-   **Hosting:** Vercel or Netlify
-   **Version control:** GitHub

The catalog should be data-driven. Category and project content must not
be hardcoded separately into every page component.

### 7.2 Suggested source structure

``` text
SoftTaqwa-Web-Design-Vault/
├── public/
│   ├── images/
│   │   ├── categories/
│   │   └── projects/
│   ├── favicon.svg
│   └── og-image.png
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   ├── CategoryCard.jsx
│   │   ├── ProjectCard.jsx
│   │   ├── SearchBar.jsx
│   │   ├── FilterBar.jsx
│   │   ├── ProjectGrid.jsx
│   │   └── PreviewFrame.jsx
│   ├── data/
│   │   ├── categories.js
│   │   └── projects.js
│   ├── layouts/
│   │   └── MainLayout.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Categories.jsx
│   │   ├── CategoryPage.jsx
│   │   ├── ProjectDetails.jsx
│   │   ├── About.jsx
│   │   ├── Contact.jsx
│   │   └── NotFound.jsx
│   ├── utils/
│   │   ├── searchProjects.js
│   │   └── getRelatedProjects.js
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── README.md
├── package.json
└── vite.config.js
```

### 7.3 Architecture principles

-   Use reusable components for repeated UI patterns.
-   Keep content separate from presentation.
-   Use stable IDs and slugs.
-   Use route parameters for category and project pages.
-   Validate unknown category and project routes.
-   Keep external links configurable in data.
-   Lazy-load below-the-fold images.
-   Add a clear fallback for unavailable images and previews.
-   Avoid introducing a backend until the catalog-management workflow
    requires one.

### 7.4 Future backend path

A later release may introduce: - Laravel or another API backend. -
Database-backed categories and projects. - Secure admin
authentication. - Create, edit, publish, unpublish, and delete project
workflows. - Image upload and media management. - Project view
analytics.

Admin functionality is not part of Version 1 and should not delay the
public showcase.

------------------------------------------------------------------------

## 8. Non-Functional Requirements

  -----------------------------------------------------------------------
  Area                                Requirement
  ----------------------------------- -----------------------------------
  Performance                         Optimize images, bundle size, and
                                      loading behavior.

  Reliability                         Invalid routes and missing content
                                      must fail gracefully.

  Security                            Validate external URLs; avoid
                                      rendering untrusted HTML.

  Privacy                             Do not collect personal data unless
                                      a clear feature requires it.

  Compatibility                       Support current versions of major
                                      desktop and mobile browsers.

  Maintainability                     Use reusable components and
                                      centralized content data.

  Scalability                         Adding a category or project should
                                      require data changes, not page
                                      rewrites.

  SEO                                 Provide page titles, descriptions,
                                      canonical URLs, and social preview
                                      metadata.

  Accessibility                       Aim for WCAG 2.2 AA practices where
                                      practical.
  -----------------------------------------------------------------------

### 8.1 Performance targets

Targets for testing, not guarantees: - Aim for a Lighthouse Performance
score of 90+ on representative pages. - Avoid large, unoptimized hero
and project images. - Use lazy loading for non-critical images. -
Prevent layout shifts by reserving image dimensions. - Keep animations
subtle and lightweight.

### 8.2 SEO requirements

-   Unique title and meta description per category and project.
-   Descriptive, readable URLs.
-   Open Graph and social sharing metadata.
-   Sitemap and robots.txt for production.
-   Descriptive image alt text.
-   Avoid indexing draft or empty project pages.

------------------------------------------------------------------------

## 9. Analytics and Success Metrics

Analytics may be added after the initial launch, with an appropriate
privacy notice where required.

Suggested metrics: - Total published projects. - Category page visits. -
Project details page visits. - Click-through rate from project card to
details page. - Clicks on live preview links. - Search usage and
searches with no results. - Mobile versus desktop engagement.

### Initial success criteria

-   All eight category pages load and show the correct projects.
-   Every published project card opens the correct details page.
-   Search and filters return accurate results when implemented.
-   No critical mobile layout issues remain.
-   All visible navigation and action links work.
-   No fabricated project data or broken required images remain.

------------------------------------------------------------------------

## 10. Release Scope and Roadmap

### Phase 1 --- Foundation

-   Create the React + Vite project.
-   Configure Tailwind CSS and routing.
-   Establish design tokens and shared layout.
-   Create category and project data structures.

**Deliverable:** Running application with reusable foundation.

### Phase 2 --- Homepage

-   Build responsive navbar and footer.
-   Build hero and call-to-action.
-   Build statistics from real data.
-   Build category cards.
-   Build featured and latest project sections.

**Deliverable:** Complete homepage.

### Phase 3 --- Category discovery

-   Build category directory.
-   Build dynamic category pages.
-   Build project cards and empty states.

**Deliverable:** Visitors can browse all eight categories.

### Phase 4 --- Project details

-   Build individual project pages.
-   Add project information and technology tags.
-   Add screenshot and preview handling.
-   Add live and source-code links where available.
-   Add related projects.

**Deliverable:** Complete project showcase flow.

### Phase 5 --- Discovery improvements

-   Add global search.
-   Add category and technology filters.
-   Add sorting and reset controls.

**Deliverable:** Searchable and filterable catalog.

### Phase 6 --- Quality assurance and launch

-   Test mobile, tablet, and desktop layouts.
-   Test routes, links, filters, and preview fallbacks.
-   Optimize images and metadata.
-   Run accessibility and performance checks.
-   Deploy to Vercel or Netlify.
-   Update the repository README.

**Deliverable:** Public Version 1 release.

### Future Phase 7 --- Admin and content management

-   Admin login.
-   Project and category CRUD.
-   Media uploads.
-   Draft and publish workflow.
-   Analytics dashboard.

**Deliverable:** Managed catalog platform.

------------------------------------------------------------------------

## 11. Acceptance Criteria

Version 1 is ready for release when:

1.  The homepage clearly explains the purpose of WebDesignVault.
2.  The homepage displays all eight categories.
3.  Each category card opens the correct category page.
4.  Each category page displays only its own published projects.
5.  Each project card opens the correct project details page.
6.  Each project details page displays its required project information.
7.  A live URL is shown only when a valid URL has been provided.
8.  An iframe failure or blocked embed has a usable external-link
    fallback.
9.  Search and filtering work correctly if included in the release
    build.
10. Navigation, buttons, and external links work.
11. The site is usable on mobile, tablet, and desktop.
12. Missing routes and empty results show helpful states.
13. No placeholder statistics are presented as real data.
14. No critical console errors or broken required assets remain.
15. Production metadata and favicon are configured.

------------------------------------------------------------------------

## 12. Risks and Mitigations

  -----------------------------------------------------------------------
  Risk                    Impact                  Mitigation
  ----------------------- ----------------------- -----------------------
  Some sites block iframe Live preview cannot     Use screenshots and an
  embedding.              appear inside the       external live-site
                          Vault.                  link.

  Large screenshots slow  Poor loading and user   Compress images, use
  down pages.             experience.             WebP/AVIF, and
                                                  lazy-load.

  Project information     Catalog quality         Use a defined project
  becomes inconsistent.   declines.               schema and content
                                                  checklist.

  Too many projects make  Discovery becomes       Add search, filters,
  pages difficult to      harder.                 sorting, and
  browse.                                         pagination.

  External links become   Visitors reach broken   Periodically review
  unavailable.            destinations.           published URLs.

  Admin scope expands too Initial release is      Launch with static data
  early.                  delayed.                and add admin features
                                                  later.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 13. Assumptions and Open Decisions

The following assumptions are used for this PRD: - Version 1 is a
public, read-only showcase. - The initial catalog is maintained through
local data files. - The eight categories listed in this document are the
initial category set. - Each showcased website may be hosted
independently. - The Vault will link to those websites rather than
contain their full source code. - SoftTaqwa branding will be used
throughout the experience.

Decisions to confirm before production: - Final domain name. - Final
logo and brand assets. - Final contact and social links. - Whether the
initial theme is dark-only or includes a light-mode switch. - Which
projects are featured on launch. - Which project URLs permit iframe
previews. - Whether analytics will be enabled at launch.

------------------------------------------------------------------------

## 14. Launch Content Checklist

Before launch, prepare: - \[ \] Approved logo and favicon. - \[ \] Hero
heading and description. - \[ \] Category descriptions and thumbnail
images for all eight categories. - \[ \] At least three real projects
per category, if available. - \[ \] Project title, description,
category, and technology tags. - \[ \] Optimized project thumbnails and
full preview screenshots. - \[ \] Verified live website URLs. - \[ \]
Verified GitHub/source URLs where applicable. - \[ \] About page
content. - \[ \] Approved contact and social information. - \[ \] SEO
title, description, and social sharing image. - \[ \] Mobile and desktop
QA.

------------------------------------------------------------------------

## 15. Final Product Definition

**SoftTaqwa Web Design Vault** is a responsive, searchable,
category-based website showcase platform. Its core experience follows a
simple journey:

**Home → Category → Project Details → Live Preview**

Version 1 should prioritize visual quality, clear navigation, accurate
project information, reusable components, and responsive behavior. A
static, data-driven implementation is the recommended starting point.
Backend services and an admin panel can be introduced once the
collection and maintenance needs justify them.

**Product positioning:** A curated digital portfolio and inspiration
library for modern web design and frontend projects, presented by
SoftTaqwa.
