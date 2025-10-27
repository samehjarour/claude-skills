# Apify Actor Use Cases - Detailed Reference

This document contains detailed use case examples organized by platform and business outcome.

## Table of Contents
- [Google Platform Use Cases](#google-platform-use-cases)
- [Facebook Use Cases](#facebook-use-cases)
- [Instagram Use Cases](#instagram-use-cases)
- [TikTok Use Cases](#tiktok-use-cases)
- [YouTube Use Cases](#youtube-use-cases)
- [Booking.com Use Cases](#bookingcom-use-cases)
- [Use Cases by Business Outcome](#use-cases-by-business-outcome)

---

## Google Platform Use Cases

### Brand Reputation Monitoring

**Use Case:** Brand reputation monitoring of Marriott hotels in New York with Google Maps reviews
- **Actor:** Google Maps Scraper
- **Description:** Hotel chain monitoring hotel reviews across platforms to maintain brand reputation and improve customer experience. Maintain a high ADR (average daily rate) by ensuring that locations maintain the brand benchmark.
- **Key Data:** Reviews text, stars, date of reviews
- **Business Value:** Centralized quality control of branches

**Use Case:** Monitoring customer feedback for Marriott hotels in New York
- **Actor:** Google Maps Reviews Scraper
- **Description:** Continuously track guest reviews across multiple hotel branches to analyze sentiment, identify recurring issues from text and ratings, and ensure prompt responses to maintain brand standards and protect reputation.
- **Key Data:** Reviews, images, location, star rating

### Lead Generation

**Use Case:** Lead generation for software companies in New York
- **Actor:** Google Maps Scraper
- **Description:** Freelancing coach helps senior-level employees develop leadership, communication, and decision-making skills. Looking for new leads on Google Maps - searching for HR people working in software companies.
- **Business Value:** Scraping Google Places data and combining it with contact information to create targeted outreach campaign.

**Use Case:** Building a lead list of coffee shops in New York
- **Actor:** Google Maps Email Extractor
- **Description:** A wholesale supplier of artisanal coffee beans can extract the email addresses and contact details of all coffee shops in New York to fuel their B2B sales outreach campaigns and expand their customer base.

**Use Case:** Business lead generation & enrichment
- **Actor:** Google Search Scraper
- **Description:** Sales and growth teams find and qualify potential clients directly from Google by searching for "digital marketing agencies in London" or "IT consulting firms USA."
- **Business Value:** Automated lead discovery and complete contact profiles from Google Search without manual research.

### Competitor Research

**Use Case:** Competition research for flower shop
- **Actor:** Google Maps Scraper
- **Description:** Owner of a flowers shop business wants to expand into a new location in Sydney. Understand locations, ratings, reviews and opening hours. Getting images gives better understanding on specialization and professionalism.
- **Key Data:** Reviews, images, location, star rating

**Use Case:** Analyzing competing gyms in Miami
- **Actor:** Google Maps Email Extractor
- **Description:** Before launching a new fitness center, gather comprehensive list of existing gyms in the area. Use their contact details to subscribe to newsletters, inquire about pricing, and analyze marketing funnels.

**Use Case:** Analyzing customer satisfaction of competing coffee shops in Seattle
- **Actor:** Google Maps Reviews Scraper
- **Description:** Scrape reviews for your locations and top competitors to compare detailed ratings for specific aspects like service, atmosphere, and value, identifying strategic advantages and areas for improvement.

### Geospatial Analysis

**Use Case:** Choosing a location for a new yoga studio in Austin
- **Actor:** Google Maps Extractor
- **Description:** Analyze the geographic distribution, density, and ratings of existing yoga studios to identify underserved neighborhoods and find optimal locations that maximize foot traffic and minimize competition.

**Use Case:** Finding late-night dining options in Paris
- **Actor:** Google Maps Extractor
- **Description:** Scrape and filter restaurant data by opening hours to create a curated list of all establishments serving customers after 10 PM, perfect for city guide app or food blogger's content.

### Partnership Development

**Use Case:** Building a partner network of restaurants in Prague
- **Actor:** Google Maps Email Extractor
- **Description:** A new city tour company can find contact information for local restaurants to propose collaborations, such as offering exclusive discounts to tour participants, enhancing tour packages and building valuable local partnerships.

### Market Intelligence

**Use Case:** Topic research automation for content teams
- **Actor:** Google Search Scraper with Google AI mode
- **Description:** Marketing teams automatically summarize top-ranking pages for selected keywords. AI identifies recurring themes, tone, and trending subtopics across results, producing structured summaries that guide editorial planning.
- **Business Value:** Saved time on keyword and topic research while improving content relevance and speed to publish.

**Use Case:** Product demand forecasting
- **Actor:** Google Trends Scraper
- **Description:** E-commerce and product managers scrape trend data for product categories like "wireless earbuds" or "3D printers" to observe search popularity over time. Helps forecast when demand peaks and anticipate slowdowns.
- **Business Value:** Predict shifts in customer demand and guide product roadmap or inventory decisions.

**Use Case:** Regional market analysis
- **Actor:** Google Trends Scraper
- **Description:** Growth teams break down keyword popularity by country, city, or region. For example, a SaaS company scrapes data for "CRM software" and discovers searches are growing fastest in Southeast Asia.
- **Business Value:** Find which countries or regions show strongest interest in a given topic to optimize targeting and localization.

---

## Facebook Use Cases

### Lead Generation

**Use Case:** Lead generation for local businesses
- **Actor:** Facebook page contact info Scraper
- **Description:** Collect phone numbers, emails, and websites from Facebook pages of restaurants, salons, or local shops to build high-quality B2B prospect lists.

**Use Case:** CRM enrichment for sustainable footwear brand
- **Actor:** Facebook Pages Scraper
- **Description:** Marketing team focused on sustainable footwear enriches CRM with verified company details. Collect missing information such as website URLs, contact emails, business category, and page creation dates.
- **Business Value:** Ensures outreach campaigns target the right contacts efficiently.

**Use Case:** Lead generation and B2C prospecting for eco-friendly planters
- **Actor:** Facebook Groups Scraper
- **Description:** Company selling eco-friendly planters identifies potential buyers by scraping posts and comments from niche groups to pinpoint users actively expressing buying intent.
- **Process:** Filter posts where members ask for product recommendations, express purchasing intent, compare products or request sources. Then scrape comments, identify relevant ones, extract usernames and links to create lead list.

### Competitor Monitoring

**Use Case:** Competitor analysis for new Malaga restaurant
- **Actor:** Facebook Pages Scraper
- **Description:** Restaurant group planning to open new eatery in Málaga benchmarks the local dining scene. Compare follower counts, engagement rates and customer reviews. Scrape posts to understand which cuisines, menu items, and promotions resonate most.
- **Business Value:** Identify gaps in market and tailor concept, marketing strategy, and opening promotions to stand out.

**Use Case:** Competitor monitoring for space tech company
- **Actor:** Facebook Comments Scraper
- **Description:** Space tech company scrapes comments on competitors' posts to identify audience interests, pain points, and engagement tactics. For example, SpaceX's audience feedback reveals what excites or frustrates fans.

**Use Case:** Competitive ad intelligence for fashion brand
- **Actor:** Facebook Ads Scraper
- **Description:** Fashion brand monitors competitors' campaigns on Facebook. Marketing team analyzes messaging, creatives, CTAs, targeting trends, ad frequency, and pricing. Understand which campaigns resonate, discover emerging fashion trends, and identify differentiation opportunities.

### Sentiment Analysis

**Use Case:** Social sentiment analysis of a Greenpeace post about promoting plant based diet
- **Actor:** Facebook Comments Scraper
- **Description:** Greenpeace organization gauges public reaction to their post about plant-based diet connected to climate. Detect patterns in sentiment—support, skepticism, or confusion—across demographics. Allows communicators to adjust messaging, clarify misconceptions, or target educational campaigns.

**Use Case:** Scrape negative reviews to detect fraud or business opportunity
- **Actor:** Facebook Reviews Scraper
- **Key Data:** Reviews text, reviews metrics

### Brand Monitoring

**Use Case:** Brand reputation analysis
- **Actor:** Facebook Reviews Scraper
- **Description:** Aggregate and analyze customer sentiment across multiple Facebook pages to track brand perception over time.

**Use Case:** Brand reputation analysis
- **Actor:** Facebook Posts Scraper
- **Description:** Monitor brand mentions in post content to detect positive, neutral, or negative discussions.

### Market Research

**Use Case:** Market research and product validation for eco-friendly home gadgets
- **Actor:** Facebook Groups Scraper
- **Description:** Company launching eco-friendly home gadgets wants to see what features and solutions people are discussing. Scraping posts from eco-home groups helps understand customer needs, test new ideas (smart composters, energy-saving devices), and identify trends before launching products.

**Use Case:** Ad intelligence
- **Actor:** Facebook Pages Scraper
- **Description:** Find which pages are currently running ads and combine data with Facebook Ad Library for campaign analysis.

### Performance Tracking

**Use Case:** Content performance analysis for Le Creuset
- **Actor:** Facebook Posts Scraper
- **Description:** Marketing team for Le Creuset monitors engagement on their own posts to learn what resonates best with their audience - whether product demos or recipe videos drive more saves and shares.

**Use Case:** Ad performance research for book publishing company
- **Actor:** Facebook Ads Scraper
- **Description:** Publishing company analyzes high-performing ad campaigns from industry peers. Marketing team studies ad visuals, copywriting, CTAs, engagement metrics, and targeting strategies. Helps optimize campaigns for book launches, author promotions, and special editions.

### Content Strategy

**Use Case:** Hashtag expansion
- **Actor:** Instagram Related Hashtags Scraper
- **Description:** Discover a broad range of hashtags related to your main keyword to help posts reach new audiences and appear in more search results on Instagram.

---

## Instagram Use Cases

### Influencer Discovery

**Use Case:** Influencer scouting for travel brand collaboration
- **Actor:** Instagram Profile Scraper
- **Description:** Travel brand looking for influencers to partner with. Scraping accounts lets them gather followers, engagement metrics, and contact info to rank the most effective collaborators.

**Use Case:** Influencer vetting for Crossfit equipment brand
- **Actor:** Instagram Reel Scraper
- **Description:** Before partnering with lifestyle influencer, Crossfit equipment brand scrapes Reels to check consistency in engagement (including shares count) and follower growth. Ensures collaborations are with authentic, active creators rather than accounts with inflated metrics.

**Use Case:** Influencer scouting for lifestyle brand scraping hashtags relevant to lifestyle
- **Actor:** Instagram Hashtag Scraper
- **Description:** Marketing team for lifestyle brand finds potential collaborators in specific niches. By scraping posts under #travelphotography, they identify creators with strong engagement. Similarly #fitnessmotivation or #veganrecipes help surface micro-influencers already active in those spaces.

**Use Case:** Travel and adventure influencer discovery for outdoor clothes company
- **Actor:** Instagram Profile Scraper
- **Description:** New outdoor clothes brand wants to find travel and adventure influencers in the same niche. Starting with verified or authoritative accounts ensures the scraper surfaces related accounts highly relevant to the niche.

### Brand Monitoring

**Use Case:** Brand reputation analysis for Samsung
- **Actor:** Instagram Comments Scraper
- **Description:** Samsung monitors comment sections for product feedback to detect praise, complaints, or recurring issues early—before they trend elsewhere.

**Use Case:** Brand monitoring
- **Actor:** Instagram Post Scraper / Instagram Scraper
- **Description:** Identify when logos, brand visuals, or product shots appear in Instagram Posts.

### Performance Tracking

**Use Case:** Content performance tracking for NASA
- **Actor:** Instagram Post Scraper
- **Description:** Monitor how posts resonate with audiences over time by tracking likes, comments, shares, and saves across different content formats. NASA can see which types of imagery or videos spark the most engagement.

**Use Case:** Influencer collaboration tracking for jewelry company
- **Actor:** Instagram Mentions Scraper
- **Description:** Jewelry company scrapes sponsored posts with their influencers to evaluate how well campaigns perform—tracking likes, comments, sentiment, and which post formats or hashtags drive highest engagement.

**Use Case:** Influencer performance tracking on Myprotein collaborated posts
- **Actor:** Instagram Reel Scraper
- **Description:** Fitness brand Myprotein measures engagement on sponsored Reels from fitness influencers. Tracking likes, shares, views, and comments helps quantify ROI and see which content styles—tutorials, challenges, or lifestyle clips—resonate best.

### Competitor Research

**Use Case:** Competitor monitoring for outdoor gear company
- **Actor:** Instagram Post Scraper
- **Description:** Outdoor gear brands want to see how competitors are posting—frequency, tone, or seasonal campaigns—to spot gaps, trending campaigns, or engagement opportunities.

**Use Case:** Competitor research for eco-focused NGO
- **Actor:** Instagram Profile Scraper
- **Description:** Eco-focused NGO or content creator wants to see which communities overlap with similar organizations (wwf, natgeohistory, natgeoadventure), what content resonates with audiences, and where they might engage, compete, or advertise.

**Use Case:** Competitor benchmarking for Nike's competitor Adidas and Puma
- **Actor:** Instagram Profile Scraper
- **Description:** Sportswear company Nike tracks posting frequency, follower growth, and content style of direct competitors (Adidas, Puma) to understand which campaigns resonate most with athletes and sports fans.

### Trend Discovery

**Use Case:** Visual trend research for creative team in marketing agency
- **Actor:** Instagram Post Scraper
- **Description:** Scrape posts from visually rich accounts like @archdigest and @designmilk to analyze colors, composition styles, hashtags, and captions. Helps creative teams spot emerging aesthetics—like muted earth tones in interior design, Y2K fashion revivals, or minimalist branding trends—before they hit mainstream campaigns.

**Use Case:** Market intelligence for new product launch of eco friendly skincare scraping #cleanbeauty
- **Actor:** Instagram Hashtag Scraper
- **Description:** Company preparing to launch eco-friendly skincare line monitors #cleanbeauty to spot emerging trends and common product mentions.

### Sentiment Analysis

**Use Case:** Social sentiment analysis on Disney+ new Taylor Swift movie announcement
- **Actor:** Instagram Comments Scraper
- **Description:** Disney+ measures how audiences feel about new Taylor Swift movie. Scraping and analyzing comments helps gauge reactions, sentiment shifts, and fan enthusiasm around it.

### Content Strategy

**Use Case:** Engagement research for content optimization for Sephora
- **Actor:** Instagram Comments Scraper
- **Description:** Marketing team studies which posts or Reels generate the most discussion. By analyzing comment volume and topics under Sephora posts, they learn what sparks conversation—and refine future content accordingly.

---

## TikTok Use Cases

### Influencer Discovery & Vetting

**Use Case:** TikTok influencer discovery
- **Actor:** TikTok Scraper / TikTok Data Extractor
- **Description:** Discover TikTok influencers by analyzing follower counts, engagement rates, content themes, and audience demographics for partnership opportunities.

### Competitor Monitoring

**Use Case:** Competitor TikTok strategy tracking
- **Actor:** TikTok Scraper / TikTok Data Extractor / TikTok Channel Scraper
- **Description:** Monitor competitor TikTok accounts to analyze their content strategies, posting frequency, engagement metrics, and trending videos to form your competitive positioning.

### Content Creation

**Use Case:** Video content analysis and creation
- **Actor:** TikTok Scraper / TikTok Video Scraper
- **Description:** Download trending TikTok videos for detailed content analysis to get inspiration for creating similar formats using LLM.

**Use Case:** Competitor channel content inspiration
- **Actor:** TikTok Channel Scraper
- **Description:** Analyze competitors' TikTok channels to extract video data and successful content patterns, then use this as inspiration for LLMs to generate custom video scripts that match your brand tone.

### Trend Analysis

**Use Case:** Hashtag monitoring
- **Actor:** TikTok Hashtag Scraper
- **Description:** Track videos with specific hashtags and get performance metrics including view counts to discover niche trends.

**Use Case:** Identify trending sounds
- **Actor:** TikTok Sound Scraper
- **Description:** Track trending songs on TikTok to identify viral audio opportunities for your niche.

**Use Case:** Hashtag trend analytics
- **Actor:** TikTok Hashtag Analytics
- **Description:** Analyze hashtag performance over time including growth rates to optimize hashtag strategy and campaign planning.

### Sentiment Analysis

**Use Case:** Audience sentiment analysis
- **Actor:** TikTok Comments Scraper
- **Description:** Analyze comment sentiment on your videos or competitors' content to see audience reactions, identify PR concerns, and understand viewer preferences and pain points.

### Lead Generation

**Use Case:** TikTok lead enrichment data
- **Actor:** TikTok Scraper / TikTok Data Extractor
- **Description:** Extract detailed creator and business data from TikTok including profile information, bio links, contact details, and engagement metrics for comprehensive lead databases.

---

## YouTube Use Cases

### Lead Generation

**Use Case:** Lead generation for online business
- **Actor:** YouTube Scraper
- **Description:** Find new leads for online business or potential influencers. Add missing info (website, contact email, category, creation date) to internal databases or lead lists.

### Competitor & Brand Monitoring

**Use Case:** Competitor content analysis
- **Actor:** YouTube Scraper
- **Description:** Track competitor video performance, content strategies, and audience engagement to benchmark against your own channel and identify content gaps or opportunities.

**Use Case:** Real-time reputation monitoring
- **Actor:** YouTube Comments Scraper
- **Description:** Detect sudden spikes in negative reactions to quickly identify potential PR issues.

**Use Case:** Monitor competitors for their users' sentiment
- **Actor:** YouTube Comments Scraper
- **Description:** Analyze sentiment and feedback in competitor video comments to understand their audience pain points, preferences, and satisfaction levels for competitive advantage.

### Influencer Discovery

**Use Case:** Influencer identification
- **Actor:** Fast YouTube Channel Scraper
- **Description:** Discover potential influencers by analyzing channel metrics, audience size, engagement rates, and content alignment with your brand values and target market.

### Trends Analysis

**Use Case:** Trends analysis
- **Actor:** YouTube Shorts Scraper
- **Description:** Discover emerging trends by analyzing popular Shorts topics.

**Use Case:** Hashtag trend monitoring
- **Actor:** YouTube Video Scraper by Hashtag
- **Description:** Track video performance across specific hashtags to identify trending topics, measure hashtag effectiveness, and discover content opportunities within niche communities.

### Content Creation

**Use Case:** Define your data-based content strategy
- **Actor:** YouTube Shorts Scraper
- **Description:** Analyze successful Shorts videos to identify high-performing content patterns, optimal video lengths, trending audio, and engagement drivers to form your content strategy.

**Use Case:** Video content automation and analysis
- **Actor:** YouTube Video Downloader
- **Description:** Download videos for automated content analysis, competitor research, training datasets, or creating compilation/reaction content.

---

## Booking.com Use Cases

### Brand Reputation Analysis

**Use Case:** Brand reputation analysis of Marriott hotels in New York
- **Actor:** Booking Scraper
- **Description:** Analyze detailed guest satisfaction scores from category reviews across all Marriott properties in New York. Pinpoint systemic weaknesses (e.g., consistently low 'Cleanliness' scores) and identify top-performing branches to improve operations and manage brand reputation effectively.

**Use Case:** Monitoring customer feedback for Marriott hotels in New York
- **Actor:** Booking Reviews Scraper
- **Description:** Continuously track guest reviews across multiple Marriott branches to analyze sentiment from the likedText and dislikedText, identify recurring issues (e.g., "elevator wait times"), and ensure prompt responses to maintain brand standards.

### Competitor Benchmarking

**Use Case:** Analyzing hotel amenities and guest ratings in London
- **Actor:** Booking Scraper
- **Description:** Collect detailed data on competitor facilities (e.g., 'Spa', 'Indoor pool') and category reviews for aspects like 'Cleanliness' and 'Staff' to identify service gaps and guide strategic investments in property upgrades.

**Use Case:** Benchmarking against competing 4-star hotels in Paris
- **Actor:** Booking Reviews Scraper
- **Description:** Scrape reviews for your hotel and key competitors to compare detailed hotelRatingScores for 'Staff', 'Cleanliness', and 'Value for money'. Analyze qualitative feedback to discover what guests love about them and where they fall short.

---

## Use Cases by Business Outcome

### Lead Generation & Enrichment
- Google Maps Email Extractor → Building B2B lead lists
- Contact Details Scraper → Sales prospect enrichment
- Facebook Pages Scraper → CRM enrichment
- Facebook Groups Scraper → B2C prospecting from intent signals
- Instagram Profile Scraper → Influencer contact discovery
- TikTok Scraper → Creator outreach lists
- YouTube Scraper → Channel owner contact info

### Brand Reputation Management
- Google Maps Reviews Scraper → Multi-location review monitoring
- Booking/TripAdvisor Reviews → Hospitality reputation tracking
- Facebook Reviews/Comments → Social sentiment monitoring
- Instagram Comments → Visual platform feedback
- TikTok/YouTube Comments → Video content reactions
- Sentiment analysis across all platforms

### Competitor Intelligence
- Google Maps Scraper → Local competitor analysis
- Facebook/Instagram Pages → Social presence benchmarking
- TikTok/YouTube Channels → Video strategy analysis
- Facebook Ads Scraper → Competitive ad monitoring
- Cross-platform content strategy comparison

### Market Research & Trends
- Google Trends → Search demand forecasting
- Instagram/TikTok Hashtags → Social trend discovery
- Facebook Groups → Community insights
- YouTube Hashtags → Video content trends
- Regional and demographic analysis

### Influencer Marketing
- Instagram Profile/Reel Scraper → Influencer discovery & vetting
- TikTok Scraper → Creator identification
- YouTube Channel Scraper → Channel analysis
- Performance tracking for collaborations
- ROI measurement for sponsored content

### Content Strategy Optimization
- Instagram/TikTok content analysis → Format optimization
- YouTube/Facebook performance tracking → Engagement drivers
- Hashtag research → Reach expansion
- Competitor content benchmarking → Gap identification

### Geospatial & Local Analysis
- Google Maps Scraper → Location intelligence
- Density and distribution analysis
- Competitive landscape mapping
- Partnership opportunity identification

### Sales & Partnership Development
- Google Maps → Local business outreach
- Facebook/Instagram → Influencer partnerships
- Contact enrichment → Qualified prospect lists
- Network mapping → Collaboration opportunities


