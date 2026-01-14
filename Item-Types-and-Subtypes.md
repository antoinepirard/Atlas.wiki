# Item Types And Subtypes

Atlas stores content as items. Every item has a base type (link, note, or image). Many items also get a subtype that powers specialized cards, previews, and badges.

## Base Item Types
- Link (URL): any valid http(s) URL.
- Note: plain text or markdown content.
- Image: uploaded or pasted image files.

## URL Subtypes
URL subtypes are primarily detected from the domain and URL patterns, with AI as a fallback.
- Article: readable content (blog posts, news, long-form).
- Video: YouTube, Vimeo, TikTok, etc.
- Social: X/Twitter, Threads, Reddit, etc.
- Code: GitHub, GitLab, CodePen, etc.
- Product: commerce/product pages.
- Audio: podcasts and music platforms.
- Event: event listings and ticketing pages.
- Place: maps and location pages.

## Note Subtypes
Note subtypes are detected from content patterns and AI classification.
- Plain: default for most notes.
- Checklist: list-like notes (checkboxes or list lines).
- Quote: notes starting with quote markers or quotation marks.
- Code: notes that match code-like patterns.

## Image Subtypes
Image subtypes are detected by AI, with a screenshot hint when the filename or dimensions suggest it.
- Screenshot
- Photo
- Diagram
- Document
- Illustration

## How Subtypes Are Chosen
- URL items: domain rules first, then AI; the higher-confidence result wins.
- Notes: checklist/quote/code heuristics first, otherwise plain; AI can refine.
- Images: AI classification by default, with a screenshot override when likely.

## Where Subtypes Appear
- Cards and previews use subtype-specific layouts (for example, video and code previews).
- The details panel can show a subtype badge when confidence is high enough.
