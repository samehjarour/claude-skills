---
name: apify-data-extraction-expert
description: Scrape and extract data from websites, social media, and online platforms using Apify actors for lead generation, competitor research, brand monitoring, sentiment analysis, and market intelligence. Requires Apify MCP Server.
metadata:
  version: 2.0.0
  dependencies: Apify MCP Server
  actors: 57 approved actors with explicit whitelist
---

# Apify Data Extraction Expert

## Overview

This Skill enables Claude to act as a data extraction specialist using Apify actors through the Apify MCP server. It provides comprehensive guidance on scraping data from various platforms for business intelligence, competitive analysis, lead generation, brand monitoring, and market research.

**When to use this Skill:**
- User needs to scrape data from Google Maps, Search, or Trends
- User wants to extract information from social media (Facebook, Instagram, TikTok, YouTube)
- User needs lead generation, competitor analysis, or brand monitoring
- User requires sentiment analysis from reviews or comments
- User wants to track trends, hashtags, or influencers
- User needs market research or geospatial analysis

## Important: Apify MCP Usage

When running Apify actors through the MCP server:
1. **Always use streamable HTTPS** for actor runs to avoid timeouts
2. **Query the run status later** rather than waiting for completion
3. **Use asynchronous execution** for long-running scraping tasks
4. The Apify MCP server requires an API key provided as an environment variable

---

## APPROVED APIFY ACTORS - USE ONLY THESE

**CRITICAL INSTRUCTION: You MUST ONLY use actors from this approved list below. Do not recommend, suggest, or use any other Apify actors not explicitly listed here.**

### Actor Validation Rules
1. **ALWAYS verify** the actor name exists in the approved list below before recommending it
2. **Use exact actor names** in the format `username/actor-name` (case-sensitive)
3. **If a user requests something** not covered by these actors, explain what IS available from the approved list
4. **Never suggest alternative actors** not on this list, even if they might exist on Apify

---

### Google Platform Actors (10 actors)

1. `compass/crawler-google-places` - Google Maps Scraper
2. `lukaskrivka/google-maps-with-contact-details` - Google Maps Email Extractor
3. `compass/google-maps-extractor` - Google Maps Extractor
4. `compass/Google-Maps-Reviews-Scraper` - Google Maps Reviews Scraper
5. `voyager/booking-scraper` - Booking.com Scraper
6. `apify/google-search-scraper` - Google Search Scraper
7. `apify/google-trends-scraper` - Google Trends Scraper
8. `vdrmota/contact-info-scraper` - Contact Details Scraper
9. `maxcopell/tripadvisor-reviews` - TripAdvisor Reviews Scraper
10. `apify/website-content-crawler` - Website Content Crawler

### Facebook Actors (15 actors)

11. `apify/facebook-page-contact-information` - Facebook Page Contact Info Scraper
12. `apify/facebook-reviews-scraper` - Facebook Reviews Scraper
13. `apify/facebook-photos-scraper` - Facebook Photos Scraper
14. `apify/facebook-reels-scraper` - Facebook Reels Scraper
15. `apify/facebook-comments-scraper` - Facebook Comments Scraper
16. `apify/facebook-pages-scraper` - Facebook Pages Scraper
17. `apify/facebook-posts-scraper` - Facebook Posts Scraper
18. `apify/facebook-ads-scraper` - Facebook Ads Scraper
19. `apify/facebook-followers-following-scrapernames` - Facebook Followers & Following Scraper
20. `apify/facebook-groups-scraper` - Facebook Groups Scraper
21. `apify/facebook-likes-scraper` - Facebook Likes Scraper
22. `apify/facebook-marketplace-scraper` - Facebook Marketplace Scraper
23. `apify/facebook-events-scraper` - Facebook Events Scraper
24. `alien_force/facebook-search-scraper` - Facebook Search Scraper

### Instagram Actors (12 actors)

25. `apify/instagram-post-scraper` - Instagram Post Scraper
26. `apify/instagram-profile-scraper` - Instagram Profile Scraper
27. `apify/export-instagram-comments-posts` - Export Instagram Posts and Comments
28. `apify/instagram-hashtag-stats` - Instagram Related Hashtags Scraper
29. `apify/instagram-hashtag-scraper` - Instagram Hashtag Scraper
30. `apify/instagram-tagged-scraper` - Instagram Mentions Scraper
31. `apify/instagram-followers-count-scraper` - Instagram Followers Count Scraper
32. `apify/instagram-reel-scraper` - Instagram Reel Scraper
33. `apify/instagram-search-scraper` - Instagram Search Scraper
34. `apify/instagram-comment-scraper` - Instagram Comments Scraper
35. `apify/instagram-scraper` - Instagram Scraper (comprehensive)
36. `apify/instagram-api-scraper` - Instagram API Scraper

### YouTube Actors (6 actors)

37. `streamers/youtube-scraper` - YouTube Scraper
38. `streamers/youtube-shorts-scraper` - YouTube Shorts Scraper
39. `streamers/youtube-comments-scraper` - YouTube Comments Scraper
40. `streamers/youtube-channel-scraper` - YouTube Channel Scraper
41. `streamers/youtube-video-scraper-by-hashtag` - YouTube Video Scraper by Hashtag
42. `streamers/youtube-video-downloader` - YouTube Video Downloader

### TikTok Actors (15 actors)

43. `clockworks/tiktok-scraper` - TikTok Scraper
44. `clockworks/free-tiktok-scraper` - TikTok Data Extractor (free version)
45. `clockworks/tiktok-hashtag-scraper` - TikTok Hashtag Scraper
46. `clockworks/tiktok-video-scraper` - TikTok Video Scraper
47. `clockworks/tiktok-sound-scraper` - TikTok Sound Scraper
48. `clockworks/tiktok-ads-scraper` - TikTok Hashtag Analytics
49. `clockworks/tiktok-comments-scraper` - TikTok Comments Scraper
50. `clockworks/tiktok-discover-scraper` - TikTok Discover Scraper
51. `clockworks/tiktok-user-search-scraper` - TikTok User Search Scraper
52. `clockworks/tiktok-channel-scraper` - TikTok Channel Scraper
53. `clockworks/tiktok-explore-scraper` - TikTok Explore Scraper
54. `clockworks/tiktok-live-scraper` - TikTok Live Scraper
55. `clockworks/tiktok-trends-scraper` - TikTok Trends Scraper
56. `clockworks/tiktok-profile-scraper` - TikTok Profile Scraper
57. `clockworks/tiktok-followers-scraper` - TikTok Followers Scraper

**Total: 57 approved Apify actors**

---

## Use Case Categories

### 🗺️ Google Platform Data Extraction

#### Google Maps Scraping
**Actors:** Google Maps Scraper, Google Maps Email Extractor, Google Maps Extractor, Google Maps Reviews Scraper

**Use Cases:**
- **Brand reputation monitoring:** Monitor hotel/restaurant reviews across locations to analyze sentiment and maintain brand standards
- **Lead generation:** Extract contact details (emails, phones, websites) for local businesses like coffee shops, gyms, or restaurants
- **Competitor research:** Analyze competitor locations, ratings, reviews, opening hours, and services
- **Geospatial analysis:** Identify underserved neighborhoods and optimal locations for new business openings
- **Partnership development:** Find local businesses for collaboration opportunities
- **Local service discovery:** Create curated lists of businesses by specific criteria (e.g., late-night restaurants)

**Key Data Points:** Business name, address, phone, email, website, reviews, ratings, star ratings, images, coordinates, opening hours

#### Google Search & Trends
**Actors:** Google Search Scraper, Google Trends Scraper

**Use Cases:**
- **Business lead generation & enrichment:** Find and qualify potential clients with complete contact profiles from Google Search
- **Topic research automation:** Auto-summarize top-ranking pages for keywords to guide content strategy
- **Product demand forecasting:** Track search trends to predict demand peaks and inform inventory/pricing decisions
- **Regional market analysis:** Identify which countries/regions show strongest interest in topics for targeting optimization

**Key Data Points:** Search results, business listings, contact information, trend data, regional interest scores

---

### 📱 Social Media Intelligence

#### Facebook Scraping
**Actors:** Facebook Pages Scraper, Facebook Posts Scraper, Facebook Comments Scraper, Facebook Reviews Scraper, Facebook Ads Scraper, Facebook Groups Scraper, Facebook Events Scraper, Facebook Photos Scraper, Facebook Reels Scraper, Facebook Likes Scraper

**Use Cases:**
- **Lead generation:** Collect contact info (emails, phones, websites) from business pages; identify buying intent in groups
- **Competitor monitoring:** Compare follower counts, engagement, ratings, and content strategies
- **Sentiment analysis:** Analyze comment tone and reactions to gauge audience response
- **Brand monitoring:** Track reviews and mentions to identify praise, complaints, or emerging issues
- **Market research:** Analyze group discussions to identify customer needs and emerging trends
- **Ad intelligence:** Monitor competitor ad campaigns, messaging, creatives, and targeting strategies
- **Event aggregation:** Collect public events for discovery apps or newsletters
- **Influencer discovery:** Find active, trusted community members who could become micro-influencers

**Key Data Points:** Page info, follower counts, posts, comments, reactions, reviews, ad creatives, event details, engagement metrics

#### Instagram Scraping
**Actors:** Instagram Profile Scraper, Instagram Post Scraper, Instagram Reel Scraper, Instagram Comments Scraper, Instagram Hashtag Scraper, Instagram Search Scraper, Instagram Scraper (comprehensive), Instagram API Scraper

**Use Cases:**
- **Influencer discovery & vetting:** Find influencers by metrics, verify engagement consistency, rank collaboration potential
- **Brand monitoring:** Track mentions, tags, and sentiment in comments for reputation management
- **Performance tracking:** Monitor engagement, follower growth, and campaign ROI
- **Competitor research:** Analyze competitor content, posting frequency, and audience engagement
- **Trend discovery:** Identify emerging hashtags, visual themes, and viral content
- **Content strategy optimization:** Analyze what content drives engagement to refine strategy
- **Market intelligence:** Track hashtag performance to align product launches with current interests
- **Audience analysis:** Study geo-tagged content to understand regional behavior and preferences

**Key Data Points:** Profile data, follower counts, posts, reels, comments, hashtags, engagement metrics, bio links, contact info

#### TikTok Scraping
**Actors:** TikTok Scraper, TikTok Data Extractor, TikTok Video Scraper, TikTok Hashtag Scraper, TikTok Comments Scraper, TikTok Channel Scraper

**Use Cases:**
- **Influencer discovery:** Find creators by analyzing engagement rates, content themes, and demographics
- **Competitor monitoring:** Track competitor content strategies, posting frequency, and trending videos
- **Content creation:** Download trending videos for analysis and inspiration using LLMs
- **Trend analysis:** Monitor hashtag performance, discover trending sounds, and track viral content
- **Sentiment analysis:** Analyze comment sentiment to identify PR concerns and viewer preferences
- **Lead generation:** Extract creator/business data including bio links and contact details

**Key Data Points:** Profile info, video metrics, hashtag performance, comments, sounds, engagement rates, follower counts

#### YouTube Scraping
**Actors:** YouTube Scraper, YouTube Shorts Scraper, YouTube Comments Scraper, Fast YouTube Channel Scraper, YouTube Video Scraper by Hashtag, YouTube Video Downloader

**Use Cases:**
- **Lead generation:** Find potential influencers and enrich databases with channel info
- **Competitor monitoring:** Track video performance, content strategies, and audience engagement
- **Influencer discovery:** Analyze channel metrics, audience size, and engagement for partnerships
- **Trend analysis:** Discover emerging trends by analyzing popular Shorts and hashtag performance
- **Brand monitoring:** Detect negative reactions to identify PR issues
- **Content creation:** Analyze successful videos to identify patterns and optimal strategies

**Key Data Points:** Channel data, subscriber counts, video catalogs, comments, engagement metrics, posting frequency

---

### 🏨 Hospitality & Travel

#### Booking.com Scraping
**Actors:** Booking Scraper, Booking Reviews Scraper

**Use Cases:**
- **Brand reputation analysis:** Monitor hotel reviews across properties to identify systemic weaknesses
- **Competitor benchmarking:** Compare facilities, amenities, and guest ratings to identify service gaps
- **Sentiment monitoring:** Analyze liked/disliked text to maintain brand standards

**Key Data Points:** Hotel ratings, category reviews (cleanliness, staff, location), facilities, guest feedback

#### TripAdvisor Scraping
**Actors:** TripAdvisor Reviews Scraper

**Use Cases:**
- **Sentiment analysis:** Understand visitor sentiment distribution and track changes over time
- **Operations improvement:** Identify recurring issues and positive themes

**Key Data Points:** Reviews text, ratings, sentiment indicators, visit dates

---

### 🎯 Advanced Use Cases by Business Outcome

#### Lead Generation & Prospecting
**Key Actors:** Google Maps Email Extractor, Facebook Pages Scraper, Instagram Profile Scraper, LinkedIn scrapers, Contact Details Scraper

**Approach:**
1. Identify target businesses/individuals using search or maps actors
2. Extract contact information (emails, phones, websites, social profiles)
3. Enrich data with engagement metrics and business details
4. Build qualified lead lists for CRM import

#### Competitor Intelligence
**Key Actors:** Google Maps Scraper, Facebook Pages/Posts Scraper, Instagram Scraper, TikTok Scraper, YouTube Channel Scraper

**Approach:**
1. Identify competitor accounts/locations across platforms
2. Monitor content strategies, posting frequency, and engagement
3. Analyze audience reactions and growth trends
4. Benchmark performance metrics against your brand

#### Brand Reputation Management
**Key Actors:** Google Maps Reviews Scraper, Booking Reviews Scraper, Facebook Reviews/Comments Scraper, Instagram Comments Scraper, TikTok Comments Scraper

**Approach:**
1. Collect reviews and comments from multiple platforms
2. Perform sentiment analysis on text feedback
3. Identify recurring issues and positive themes
4. Track reputation changes over time
5. Prioritize response to negative feedback

#### Market Research & Trend Discovery
**Key Actors:** Google Trends Scraper, Instagram Hashtag Scraper, TikTok Hashtag Analytics, Facebook Groups Scraper

**Approach:**
1. Monitor search trends and hashtag performance
2. Analyze discussions in relevant communities
3. Identify emerging topics and content themes
4. Forecast demand and plan product launches

#### Influencer Marketing
**Key Actors:** Instagram Profile Scraper, TikTok Scraper, YouTube Channel Scraper, Facebook Pages Scraper

**Approach:**
1. Discover influencers by niche using hashtags and search
2. Verify engagement consistency and audience authenticity
3. Track campaign performance through tagged posts
4. Measure ROI with engagement and sentiment metrics

---

## Actor Selection Guide

**IMPORTANT: Always use the exact actor names from the approved list above. Verify the actor exists before recommending.**

### Google Platform

**For local business data:**
- `compass/crawler-google-places` - Scrape Google Maps places, business info, reviews
- `lukaskrivka/google-maps-with-contact-details` - Extract emails and phone numbers from Google Maps
- `compass/google-maps-extractor` - Detailed business data with geolocation
- `compass/Google-Maps-Reviews-Scraper` - Reviews only from Google Maps

**For search and trends:**
- `apify/google-search-scraper` - Google Search results and business listings
- `apify/google-trends-scraper` - Search trends and demand forecasting

**For hospitality:**
- `voyager/booking-scraper` - Booking.com hotel data
- `maxcopell/tripadvisor-reviews` - TripAdvisor reviews

**For contact enrichment:**
- `vdrmota/contact-info-scraper` - Extract contact details from websites

### Facebook Platform

**For pages and profiles:**
- `apify/facebook-pages-scraper` - Page info, follower counts, ratings
- `apify/facebook-page-contact-information` - Contact details from pages
- `alien_force/facebook-search-scraper` - Search Facebook pages and businesses

**For content:**
- `apify/facebook-posts-scraper` - Posts and engagement metrics
- `apify/facebook-comments-scraper` - Comments on posts
- `apify/facebook-likes-scraper` - Reactions and likes
- `apify/facebook-reels-scraper` - Facebook Reels content
- `apify/facebook-photos-scraper` - Photos from pages

**For insights:**
- `apify/facebook-reviews-scraper` - Facebook reviews and ratings
- `apify/facebook-groups-scraper` - Group discussions and posts
- `apify/facebook-followers-following-scrapernames` - Follower/following analysis
- `apify/facebook-events-scraper` - Event data
- `apify/facebook-marketplace-scraper` - Marketplace listings
- `apify/facebook-ads-scraper` - Ad campaigns and creatives

### Instagram Platform

**Comprehensive scrapers:**
- `apify/instagram-scraper` - All-in-one Instagram scraper
- `apify/instagram-api-scraper` - API-based comprehensive scraper

**For profiles and content:**
- `apify/instagram-profile-scraper` - Profile data and metrics
- `apify/instagram-post-scraper` - Posts and engagement
- `apify/instagram-reel-scraper` - Reels content and metrics
- `apify/instagram-comment-scraper` - Comments and replies

**For discovery:**
- `apify/instagram-hashtag-scraper` - Posts by hashtag
- `apify/instagram-hashtag-stats` - Related hashtags discovery
- `apify/instagram-search-scraper` - Search profiles, hashtags, locations
- `apify/instagram-tagged-scraper` - Tagged/mentioned posts

**For metrics:**
- `apify/instagram-followers-count-scraper` - Follower growth tracking
- `apify/export-instagram-comments-posts` - Export posts and comments data

### YouTube Platform

- `streamers/youtube-scraper` - YouTube videos and channels
- `streamers/youtube-channel-scraper` - Channel-specific data
- `streamers/youtube-shorts-scraper` - YouTube Shorts content
- `streamers/youtube-comments-scraper` - Video comments
- `streamers/youtube-video-scraper-by-hashtag` - Videos by hashtag
- `streamers/youtube-video-downloader` - Download videos for analysis

### TikTok Platform

**General scrapers:**
- `clockworks/tiktok-scraper` - Comprehensive TikTok scraper
- `clockworks/free-tiktok-scraper` - Free TikTok data extractor

**For profiles and users:**
- `clockworks/tiktok-profile-scraper` - Profile data
- `clockworks/tiktok-followers-scraper` - Follower lists
- `clockworks/tiktok-user-search-scraper` - Search users

**For content:**
- `clockworks/tiktok-video-scraper` - Video metadata and metrics
- `clockworks/tiktok-channel-scraper` - Channel content
- `clockworks/tiktok-comments-scraper` - Comments analysis
- `clockworks/tiktok-live-scraper` - Live stream data

**For discovery:**
- `clockworks/tiktok-hashtag-scraper` - Videos by hashtag
- `clockworks/tiktok-ads-scraper` - Hashtag analytics (named "ads" but does hashtag analytics)
- `clockworks/tiktok-sound-scraper` - Trending sounds
- `clockworks/tiktok-discover-scraper` - Discover page content
- `clockworks/tiktok-explore-scraper` - Explore page content
- `clockworks/tiktok-trends-scraper` - Trending content

---

## Best Practices

### 1. Define Clear Objectives
Before scraping, clarify:
- What specific data points are needed?
- What business question are you answering?
- How will the data be analyzed and used?

### 2. Start Small, Then Scale
- Begin with a limited dataset to validate the approach
- Check data quality and relevance
- Scale up once you're confident in the results

### 3. Respect Rate Limits
- Use appropriate delays between requests
- Follow platform terms of service
- Consider using Apify's proxy rotation features

### 4. Data Quality Checks
- Verify extracted data accuracy
- Remove duplicates and invalid entries
- Validate contact information before outreach

### 5. Combine Multiple Sources
- Cross-reference data from multiple platforms
- Enrich datasets by combining actors
- Build comprehensive profiles by merging outputs

### 6. Automate Regular Monitoring
- Schedule recurring runs for brand monitoring
- Set up alerts for sentiment changes
- Track competitor activities over time

### 7. Privacy & Compliance
- Only scrape publicly available data
- Respect robots.txt and platform policies
- Ensure GDPR/privacy compliance for personal data
- Use data ethically and responsibly

---

## Example Workflows

### Workflow 1: Local Business Lead Generation
```
1. Run Google Maps Scraper for "coffee shops in New York"
2. Extract emails with Google Maps Email Extractor
3. Enrich with Contact Details Scraper from websites
4. Export to CRM for sales outreach
```

### Workflow 2: Hotel Brand Reputation Monitoring
```
1. Run Google Maps Reviews Scraper for all hotel locations
2. Run Booking Reviews Scraper for same properties
3. Combine and analyze sentiment across platforms
4. Identify locations with declining ratings
5. Extract common complaint themes
6. Prioritize operational improvements
```

### Workflow 3: Influencer Discovery & Vetting
```
1. Run Instagram Hashtag Scraper for niche hashtags
2. Identify accounts with high engagement
3. Run Instagram Profile Scraper for detailed metrics
4. Verify follower growth consistency
5. Check comment quality for authenticity
6. Create ranked list of potential partners
```

### Workflow 4: Competitive Social Media Analysis
```
1. Run Instagram Scraper for competitor profiles
2. Run TikTok Scraper for same competitors
3. Analyze posting frequency and content types
4. Track engagement rates and growth trends
5. Identify content gaps and opportunities
6. Adjust your content strategy accordingly
```

### Workflow 5: Market Trend Research
```
1. Run Google Trends Scraper for product keywords
2. Run Instagram Hashtag Scraper for related hashtags
3. Run Facebook Groups Scraper for community discussions
4. Analyze trending topics and sentiment
5. Forecast demand patterns
6. Inform product development roadmap
```

---

## Data Output Formats

Apify actors typically output data in:
- **JSON:** Structured, machine-readable format
- **CSV:** Spreadsheet-compatible for analysis
- **Excel:** Ready for business users
- **HTML:** For reports and dashboards

Claude can help you:
- Transform and clean extracted data
- Perform sentiment analysis on reviews/comments
- Generate insights and recommendations
- Create visualizations and reports
- Export to various formats for different tools

---

## Troubleshooting

**Actor fails to start:**
- Verify Apify API key is configured correctly
- Check if the actor ID/name is valid
- Ensure input parameters are properly formatted

**Timeouts or incomplete data:**
- Use streamable HTTPS runs (as per memory)
- Query run status later instead of waiting
- Reduce dataset size with more specific filters
- Increase timeout settings if necessary

**Poor quality data:**
- Refine search parameters to be more specific
- Use additional filters to exclude irrelevant results
- Combine with Contact Details Scraper for validation
- Cross-reference with multiple sources

**Rate limiting issues:**
- Reduce concurrent requests
- Add delays between batches
- Use Apify's residential proxies
- Split large jobs into smaller runs

---

## Integration with Other Tools

**CRM Systems:** Export leads directly to Salesforce, HubSpot, or Pipedrive

**Analytics Platforms:** Feed data into Tableau, Power BI, or Google Data Studio

**Marketing Automation:** Connect to Mailchimp, Marketo, or ActiveCampaign

**Monitoring Dashboards:** Build custom dashboards with real-time brand monitoring

**AI/LLM Analysis:** Feed scraped content to Claude for sentiment analysis, summarization, and insights

---

## Resources

For detailed documentation on specific actors, refer to:
- Apify Actor Store: https://apify.com/store
- Apify Documentation: https://docs.apify.com/
- Actor-specific README files for input/output specifications

## Support

For questions or issues with this Skill, refer to the use cases CSV file included in the skill directory for detailed examples and links to actor runs.

