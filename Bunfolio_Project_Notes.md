# Bunfolio

> Your work. Your story. Your portfolio.

## 1. Project overview

**Bunfolio** is a portfolio-building platform initially aimed at video
editors and motion designers.

The goal is to help creative professionals turn scattered work links,
videos, profile details, experience, skills, and CVs into one polished,
shareable professional portfolio --- without needing to build a website
themselves.

The product should make the process simple:

1.  Create an account.
2.  Add profile information and experience.
3.  Add project videos using YouTube links.
4.  Upload a CV (optional).
5.  Choose a portfolio template.
6.  Publish and share a personal URL.

## 2. The problem

Many video editors keep their work in scattered places:

-   Google Drive folders.
-   YouTube or Vimeo links.
-   TikTok and social media posts.
-   A separate CV made in Word or Canva.
-   Experience and skills written in different documents.

When a potential client or employer asks for a portfolio, the editor may
have to find and send several unrelated links.

Bunfolio brings these materials together in one professional page.

## 3. Target users

### Initial audience

-   YouTube video editors
-   Short-form video editors
-   Commercial and advertising editors
-   Motion designers
-   Freelance video editors

### Possible future audience

-   Graphic designers
-   Photographers
-   Animators
-   Other creative professionals and freelancers

Start with video editors rather than trying to serve every profession
from day one.

## 4. Core product

A public portfolio page can contain:

-   Profile photo and cover image
-   Name, role, and short introduction
-   Experience and skills
-   Software/tools used
-   Selected video projects
-   Project categories
-   Project descriptions and the editor's role
-   CV / resume download
-   Contact details and social links

A visitor should be able to understand who the editor is, what they can
do, and how to contact them without navigating multiple websites.

## 5. Video strategy: YouTube embeds first

For the initial version, editors add their work by pasting YouTube video
links rather than uploading large video files to Bunfolio.

Suggested workflow:

1.  The editor uploads their finished video to YouTube.
2.  They choose an appropriate visibility setting.
3.  They paste the video URL into Bunfolio.
4.  Bunfolio extracts or stores the video ID and available metadata.
5.  The portfolio displays the video using an embedded player.

Important considerations:

-   Public videos are suitable for public portfolios.
-   Unlisted videos can generally be embedded, but anyone with the link
    may be able to watch them.
-   Private videos are not suitable for public embedding.
-   Let editors provide a custom thumbnail if the YouTube thumbnail does
    not fit the portfolio design.
-   Do not download and re-host YouTube videos.
-   Check YouTube API terms and embedding requirements when implementing
    metadata retrieval.

This approach avoids making video storage and streaming a major early
infrastructure cost.

## 6. Storage strategy

Use storage for supporting assets, not for hosting every portfolio
video.

Potential assets:

-   Avatars
-   Cover images
-   Custom project thumbnails
-   CV PDFs
-   Other portfolio images

Cloudflare R2 is a possible object-storage choice.

Keep file binaries in object storage and file metadata in the database.
Do not store video binaries directly in PostgreSQL or MySQL.

For the first version, do not build a full video transcoding or
streaming pipeline. Revisit Cloudflare Stream or another video platform
only if product usage demonstrates a real need.

## 7. AI opportunities

AI should reduce the effort required to create a complete portfolio.

Potential features:

### AI CV parser

-   User uploads a PDF CV.
-   AI extracts name, experience, education, skills, and tools.
-   Bunfolio proposes profile fields for the user to review and confirm.

### AI profile writer

-   Draft a professional introduction based on user-provided
    information.
-   Offer different tones or lengths.
-   Never invent experience, qualifications, or skills.

### AI project description assistant

-   Help turn rough notes into concise project descriptions.
-   Suggest categories and tags.
-   Ask the editor to confirm their role and contribution.

### AI video analysis (later)

-   Analyze accessible video content to suggest titles, summaries,
    categories, or tags.
-   Treat suggestions as drafts, not verified facts.

Prioritize CV parsing and profile/project writing before expensive video
analysis.

## 8. Public URLs and domain structure

Use one main domain with wildcard subdomains.

Example, assuming the domain is `bunfolio.com`:

-   `bunfolio.com` --- marketing website
-   `app.bunfolio.com` --- editor dashboard
-   `api.bunfolio.com` --- backend API
-   `nhat.bunfolio.com` --- an editor's public portfolio
-   `john.bunfolio.com` --- another editor's public portfolio

A single VPS and one shared application can serve all portfolio
subdomains. The application reads the request hostname, resolves the
username/slug, and loads the corresponding portfolio data.

Use wildcard DNS such as `*.bunfolio.com`, plus suitable wildcard SSL
configuration. DNS wildcard and SSL certificate coverage are separate
configuration concerns.

Reserve system subdomains such as:

-   `www`
-   `app`
-   `api`
-   `admin`
-   `support`
-   `mail`
-   `help`

Make portfolio slugs unique and validate them. A user should not be able
to claim a reserved system hostname.

Potential later feature: allow Pro users to connect their own custom
domains.

## 9. Suggested technical architecture

A practical initial stack:

-   Frontend: React
-   Backend: Java Spring Boot
-   Database: PostgreSQL (or the database already chosen for the
    project)
-   Object storage: Cloudflare R2
-   DNS / proxy / SSL: Cloudflare
-   Reverse proxy: Nginx
-   AI: an external AI API, selected after comparing quality, price, and
    privacy requirements

For file uploads, consider having Spring Boot authorize the upload and
issue a short-lived R2 presigned URL. The browser can then upload
directly to R2 instead of sending large files through the VPS.

Keep the first version as a modular monolith. There is no need to start
with microservices or multiple VPS instances.

## 10. MVP scope

Build only what is needed to test whether editors will create and share
portfolios.

### User accounts and profile

-   Sign up / sign in
-   Edit profile
-   Add experience and skills
-   Add contact and social links

### Projects

-   Add, edit, and delete projects
-   Add YouTube URL
-   Add title, description, category, and role
-   Optional custom thumbnail
-   Reorder projects

### Portfolio publishing

-   Choose from a small number of polished templates
-   Preview portfolio
-   Publish / unpublish
-   Unique username subdomain
-   Responsive public page

### CV

-   Upload and display a PDF CV
-   Later: generate a CV from profile information
-   Later: AI CV parsing

### Admin

-   Manage users
-   Manage templates
-   Review reported or inappropriate content

## 11. Monetization ideas

Consider a freemium model only after validating demand.

Possible differences between plans:

-   Number of projects or portfolios
-   Number of templates
-   Bunfolio branding / watermark
-   Custom domain
-   Portfolio analytics
-   AI usage quota
-   Storage quota for supporting assets

Do not promise unlimited AI usage. Use fair-use limits and monitor API
costs.

Do not set final prices until talking to target users and testing
willingness to pay.

## 12. Validation before building too much

Before spending months developing the platform:

1.  Design 2--3 attractive portfolio templates.
2.  Create a landing page with a realistic demo portfolio.
3.  Talk to 30--50 video editors in relevant communities.
4.  Offer to help a small group create portfolios.
5.  Observe whether they publish and share their links.
6.  Ask whether the product saves them time and whether they would pay
    for additional features.

The key question is not only whether editors need portfolios. It is
whether Bunfolio makes creating and maintaining one sufficiently easier
than their current workflow.

## 13. Important product principles

-   Make portfolio creation much easier than building a website with a
    general-purpose website builder.
-   Focus on finished work, not raw footage storage.
-   Keep the editor in control of all claims about their experience and
    skills.
-   Make the public portfolio look excellent on mobile.
-   Keep the MVP small and validate demand before adding a marketplace
    or community.
-   Monitor storage, bandwidth, and AI costs from the beginning.

## 14. Current status

**Status: Idea selected; development not started.**

The user has chosen the name **Bunfolio** but is not ready to start
building yet.

When resuming, begin by reviewing this document and deciding the MVP
scope, domain availability, target-user validation, and first portfolio
designs. Do not assume implementation has already begun.
