# 🤖 Apify Data Extraction Expert Skill

> **Transform Claude into a data extraction specialist** that can scrape websites, social media, and online platforms using Apify actors for business intelligence, competitive analysis, lead generation, and market research.

---

## 📋 What This Skill Does

This custom Claude Skill enables sophisticated web scraping and data extraction using the **Apify MCP server**. It provides:

✅ **280+ Real-World Use Cases** across Google, Facebook, Instagram, TikTok, YouTube, and more  
✅ **Actor Selection Guidance** to choose the right Apify actor for your needs  
✅ **Best Practices** for data extraction, quality checks, and compliance  
✅ **Example Workflows** for common business scenarios  
✅ **Integration Strategies** with CRMs, analytics tools, and AI systems  

---

## 🎯 Use Cases Covered

### 🗺️ **Google Platform**
- **Google Maps:** Lead generation, competitor research, brand monitoring, geospatial analysis
- **Google Search:** Business lead enrichment, topic research automation
- **Google Trends:** Product demand forecasting, regional market analysis

### 📱 **Social Media**
- **Facebook:** Lead gen, competitor monitoring, sentiment analysis, ad intelligence, event aggregation
- **Instagram:** Influencer discovery, brand monitoring, performance tracking, trend analysis
- **TikTok:** Content creation insights, competitor strategy, trend discovery, sentiment analysis
- **YouTube:** Channel analysis, comment monitoring, influencer discovery, content strategy

### 🏨 **Hospitality**
- **Booking.com:** Brand reputation, competitor benchmarking, review analysis
- **TripAdvisor:** Sentiment analysis, operations improvement

---

## 🚀 Quick Start

### Prerequisites
1. **Apify MCP Server** must be configured with your API key
2. **Claude** with Skills capability enabled

### Installation

1. **Download this skill folder** containing:
   - `Skill.md` (main skill file)
   - `REFERENCE.md` (detailed use cases)
   - `README.md` (this file)

2. **Create a ZIP file:**
   ```bash
   cd /path/to/apify-data-extraction-skill
   zip -r apify-data-extraction-skill.zip .
   ```

3. **Upload to Claude:**
   - Go to Settings > Capabilities > Skills
   - Click "Upload Skill"
   - Select the ZIP file
   - Enable the skill

### First Steps

Try these example prompts to test the skill:

```
"Find all coffee shops in Austin with their contact details"
```

```
"Analyze competitor Instagram content for outdoor brands"
```

```
"Monitor reviews for Marriott hotels in New York"
```

```
"Discover travel influencers with 50k+ followers"
```

```
"Track trending hashtags in the fitness niche"
```

---

## 💡 Key Features

### 1️⃣ **Smart Actor Selection**
Claude automatically recommends the best Apify actor based on your needs:
- "I need emails for local businesses" → Google Maps Email Extractor
- "Find trending content on TikTok" → TikTok Hashtag Analytics
- "Monitor competitor ads" → Facebook Ads Scraper

### 2️⃣ **Complete Workflows**
Pre-built workflows for common scenarios:
- **Lead Generation:** Scrape → Extract contacts → Enrich → Export to CRM
- **Brand Monitoring:** Collect reviews → Sentiment analysis → Alert on issues
- **Influencer Discovery:** Search hashtags → Vet profiles → Rank by engagement
- **Competitor Analysis:** Track content → Analyze strategy → Identify gaps

### 3️⃣ **Data Quality & Compliance**
Built-in best practices:
- Start small, validate, then scale
- Remove duplicates and invalid data
- Respect rate limits and platform ToS
- GDPR and privacy compliance guidance

### 4️⃣ **Async Execution Handling**
Follows best practices for Apify MCP:
- Uses streamable HTTPS to avoid timeouts
- Queries run status later for long-running jobs
- Handles large datasets efficiently

---

## 📊 Example Workflows

### Workflow 1: Local Business Lead Generation
```
1. Scrape Google Maps for "coffee shops in New York"
2. Extract emails and phone numbers
3. Enrich with website contact details
4. Export qualified leads to CRM
```

### Workflow 2: Hotel Brand Reputation Monitoring
```
1. Collect reviews from Google Maps and Booking.com
2. Combine and analyze sentiment
3. Identify locations with declining ratings
4. Extract common complaint themes
5. Prioritize operational improvements
```

### Workflow 3: Influencer Discovery & Vetting
```
1. Scrape Instagram hashtags in your niche
2. Identify accounts with high engagement
3. Pull detailed profile metrics
4. Verify follower growth consistency
5. Create ranked list of potential partners
```

### Workflow 4: Competitive Social Media Analysis
```
1. Scrape competitor Instagram and TikTok profiles
2. Analyze posting frequency and content types
3. Track engagement rates and growth trends
4. Identify content gaps and opportunities
5. Adjust your content strategy
```

---

## 🛠️ Supported Apify Actors

### Google (17 actors)
Google Maps Scraper, Email Extractor, Reviews Scraper, Search Scraper, Trends Scraper, and more

### Facebook (18 actors)
Pages, Posts, Comments, Reviews, Ads, Groups, Events, Photos, Reels, Likes, and more

### Instagram (20 actors)
Profile, Post, Reel, Comments, Hashtag, Search, Mentions, Followers, API Scraper, and more

### TikTok (15 actors)
Video, Hashtag, Comments, Channel, Trends, Sound, Profile, Followers, Live, and more

### YouTube (7 actors)
Scraper, Shorts, Comments, Channel, Hashtag, Video Downloader, and more

### Booking & Travel (3 actors)
Booking Scraper, Booking Reviews, TripAdvisor Reviews

### Utilities (2 actors)
Contact Details Scraper, Website Content Crawler

---

## 🎓 Best Practices

### Before Scraping
- ✅ Define clear objectives and required data points
- ✅ Start with a small dataset to validate approach
- ✅ Check platform terms of service
- ✅ Plan for data storage and analysis

### During Scraping
- ✅ Use appropriate filters to avoid irrelevant data
- ✅ Respect rate limits with delays
- ✅ Monitor for errors and data quality
- ✅ Use proxies if needed for large-scale extraction

### After Scraping
- ✅ Remove duplicates and validate data
- ✅ Perform sentiment analysis or other enrichment
- ✅ Export to appropriate format (CSV, JSON, Excel)
- ✅ Integrate with CRM or analytics tools
- ✅ Schedule recurring runs for ongoing monitoring

### Privacy & Compliance
- ⚠️ Only scrape publicly available data
- ⚠️ Respect robots.txt and platform policies
- ⚠️ Ensure GDPR/privacy compliance for personal data
- ⚠️ Use data ethically and responsibly

---

## 🔧 Troubleshooting

### Actor Fails to Start
- Verify Apify API key is configured in MCP server
- Check actor ID/name is valid
- Ensure input parameters are properly formatted

### Timeouts or Incomplete Data
- Use streamable HTTPS runs (built into this skill)
- Query run status later instead of waiting
- Reduce dataset size with more specific filters
- Increase timeout settings if necessary

### Poor Quality Data
- Refine search parameters to be more specific
- Use additional filters to exclude irrelevant results
- Cross-reference with multiple sources
- Validate contact information before use

### Rate Limiting Issues
- Reduce concurrent requests
- Add delays between batches
- Use Apify's residential proxies
- Split large jobs into smaller runs

---

## 📚 Documentation & Resources

- **Apify Actor Store:** https://apify.com/store
- **Apify Documentation:** https://docs.apify.com/
- **Claude Skills Guide:** https://support.claude.com/en/articles/12512198-how-to-create-custom-skills
- **Actor-Specific Docs:** Refer to README on each actor's page

---

## 🤝 Integration Examples

### CRM Systems
Export leads to **Salesforce, HubSpot, Pipedrive**

### Analytics Platforms
Feed data into **Tableau, Power BI, Google Data Studio**

### Marketing Automation
Connect to **Mailchimp, Marketo, ActiveCampaign**

### AI/LLM Analysis
Feed scraped content to **Claude** for:
- Sentiment analysis
- Summarization
- Insight generation
- Content recommendations

---

## 📈 Business Outcomes

This skill enables data-driven decision making across:

🎯 **Sales & Marketing**
- Generate qualified leads at scale
- Enrich CRM with verified contact data
- Discover partnership opportunities

🔍 **Competitive Intelligence**
- Monitor competitor strategies
- Benchmark performance metrics
- Identify market gaps

💬 **Brand Management**
- Track reputation across platforms
- Identify issues before they escalate
- Analyze customer sentiment

📊 **Market Research**
- Discover emerging trends
- Forecast product demand
- Understand regional preferences

🤝 **Influencer Marketing**
- Discover and vet influencers
- Track campaign performance
- Measure ROI

📝 **Content Strategy**
- Identify high-performing formats
- Optimize posting schedules
- Discover trending topics

---

## 📋 Version History

**v1.0.0** (Initial Release)
- 280+ use cases across 70+ Apify actors
- Complete workflows for common scenarios
- Best practices and troubleshooting guides
- Integration examples with popular tools

---

## 🙋 Support

For questions about:
- **This Skill:** Refer to `REFERENCE.md` for detailed use cases
- **Apify Actors:** Visit https://apify.com/store and search for specific actors
- **Claude Skills:** Visit https://support.claude.com/

---

## 📄 License & Usage

This skill is provided for use with Claude and the Apify MCP server. Please ensure compliance with:
- Apify Terms of Service
- Platform-specific scraping policies (Google, Facebook, Instagram, etc.)
- GDPR and applicable data protection regulations

---

## 🎉 Get Started

Ready to extract data like a pro? Upload this skill to Claude and try your first scraping task!

**Example starter prompts:**

1. "Find and extract contact details for 50 yoga studios in Los Angeles"
2. "Analyze Instagram engagement for top 10 fitness influencers"
3. "Monitor all reviews for Hilton hotels in Miami"
4. "Track trending hashtags in the #sustainability niche on TikTok"
5. "Compare competitor posting strategies on Facebook"

**Let's turn web data into business intelligence! 🚀**


