# Search And Filters

## Search Behavior
- Atlas uses semantic search when possible, backed by AI embeddings.
- If embeddings are unavailable (for example, missing API key), Atlas falls back to keyword text search.
- Non-semantic search results are sorted by newest first.

## Focus Search
- Cmd+F or Cmd+K focuses the search input.

## Smart Filters
Atlas parses tokens in your search query and turns them into filters.

### Date Filters
Supported phrases:
- today
- yesterday
- last week
- this week
- last month
- this month
- last N days (for example: last 30 days)
- in January (also: feb, mar, apr, jun, jul, aug, sep, sept, oct, nov, dec)
- Q1, Q2, Q3, Q4
- before:YYYY-MM-DD
- after:YYYY-MM-DD

### Type Filters
Direct types and synonyms:
- image, images, photo, photos, picture, pictures, screenshot, screenshots
- link, links, url, urls, website, websites, webpage, webpages
- note, notes, text

Service keywords (treated as URL type):
- figma, github, youtube, twitter, x, slack, notion, linear, stripe, vercel, netlify, dribbble, behance, medium, substack

### Color Filters
Atlas can match image colors using:
- CSS color names (for example: red, blue, teal)
- Hex colors (for example: #ff5500)
- rgb() or rgba() formats

Color matching uses a tolerance, so similar colors can still match.

### Tag Filters
Any existing tag in your vault can be used as a token (case-insensitive). The tag will be highlighted as a filter.

## Type Filter Buttons
The type filter buttons (Everything, Links, Images, Notes) apply if your query does not already include a type filter.

## Example Queries
- last week design
- red images
- before:2024-01-01 notes
- youtube april
