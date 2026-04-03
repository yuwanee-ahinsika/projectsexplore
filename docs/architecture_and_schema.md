# Project Architecture & Database Schema

## 1. System Architecture Overview

This project implements a decoupled architecture to ensure high performance, security, and scalability.

*   **Frontend**: 
    *   **CMS Router**: MODX (Handles routing, standard page templates, SEO metadata).
    *   **UI Stack**: HTML5, Vanilla CSS / Bootstrap 5, Vanilla JavaScript.
    *   **Goal**: Replace the bloated Elementor architecture with a fully optimized, lightweight Bootstrap frontend.
*   **Backend**:
    *   **Framework**: PHP Laravel (Provides RESTful APIs, Admin Dashboard logic).
    *   **Database**: MySQL (`projects_explore`).
    *   **Goal**: Serve dynamic content (Portfolio, Services, Leads) to the MODX frontend via API endpoints, and provide a secure admin panel for content management.

---

## 2. UI/UX Design Plan

The UI/UX focuses on a premium, agency-level look with high performance:

*   **Color Palette & Typography**: Elegant dual-tone approach (e.g., sleek dark sections interchanged with clean white/light-gray backgrounds). Modern typography (e.g., Inter or Roboto).
*   **"Our Core Expertise" (Services Section)**:
    *   Professional split-layout design.
    *   Left side: Sticky sticky header and introductory text.
    *   Right side: Scrollable grid of service cards using Bootstrap cards with hover animation.
*   **"Our Global Showcase" (Portfolio Section)**:
    *   High-performance seamless horizontal marquee (using CSS animations/Vanilla JS, NOT heavy jQuery plugins).
    *   Clickable portfolio cards that open a Bootstrap modal or separate case study page.
*   **Contact & Lead Generation**:
    *   Clean floating labels Bootstrap forms.
    *   AJAX submission to the Laravel backend.

---

## 3. Database Schema (`projects_explore`)

The Laravel backend will manage the following core entities:

### `users` (Admin access)
- `id` (PK)
- `name` (varchar)
- `email` (varchar, unique)
- `password` (varchar)
- `timestamps`

### `services`
- `id` (PK)
- `title` (varchar) - e.g., "Web Development", "Digital Marketing"
- `slug` (varchar, unique)
- `icon_class` (varchar) - Bootstrap or FontAwesome icon class
- `short_description` (text)
- `full_description` (longtext)
- `is_active` (boolean)
- `order` (integer)
- `timestamps`

### `project_categories`
- `id` (PK)
- `name` (varchar)
- `slug` (varchar, unique)
- `timestamps`

### `projects` (For "Our Global Showcase")
- `id` (PK)
- `category_id` (FK -> project_categories.id)
- `title` (varchar)
- `slug` (varchar, unique)
- `client_name` (varchar, nullable)
- `description` (text)
- `thumbnail_url` (varchar)
- `featured_image_url` (varchar)
- `website_url` (varchar, nullable)
- `is_featured` (boolean) - For the horizontal marquee
- `timestamps`

### `leads` (Contact Form Submissions)
- `id` (PK)
- `name` (varchar)
- `email` (varchar)
- `phone` (varchar, nullable)
- `subject` (varchar)
- `message` (text)
- `status` (enum: 'new', 'in_progress', 'resolved')
- `timestamps`

### `testimonials`
- `id` (PK)
- `client_name` (varchar)
- `company` (varchar, nullable)
- `rating` (tinyint) - 1 to 5
- `feedback` (text)
- `is_published` (boolean)
- `timestamps`

---

## 4. API Integration Plan (Laravel -> MODX)

The MODX frontend will use `fetch()` or AJAX to pull dynamic data from Laravel:
*   `GET /api/v1/services` -> Populates the "Our Core Expertise" section.
*   `GET /api/v1/projects?featured=1` -> Populates the "Our Global Showcase" marquee.
*   `POST /api/v1/leads` -> Handles Contact Us form submissions securely.

This architecture ensures the website loads instantly (MODX handles the initial HTML/CSS payload) while the backend acts symmetrically as an API layer for dynamic features.
