Product Requirements Document (PRD): Local Live Event Discovery MVP


Metadata	Details
Feature Name
	Spotify Local Live ("Live Near You")
Author
	Product Management Intern Candidate
Status
	Ready for Sprint Planning (MVP v1.0)
Target Platforms
	Spotify iOS & Android Mobile Apps
Target Launch Market
	Tier-1 & Tier-2 Metro Cities (e.g., Hyderabad, Bengaluru, Mumbai)


1. Problem Framing & Validation


1.1 Problem Statement

Millions of Spotify listeners stream independent and touring artists daily, yet over 65% of concertgoers discover local live shows only after tickets sell out. Currently, live event discovery is fragmented across Instagram stories, WhatsApp forwards, and third-party ticketing platforms (e.g., BookMyShow, District by Zomato, SkillBox). Because Spotify already holds a user's real-time taste graph and city location, failing to connect listening intent to local concert availability creates missed revenue for artists and high frustration for fans.

1.2 Target Beachhead User Persona

• Name: Aarav, 23 — The Everyday Indie & Touring Fan
• Profile: College student / early-career professional living in a metro city (e.g., Hyderabad). Streams Spotify 60+ minutes daily during commutes and workouts.
• Behaviors: Follows 15–30 artists on Spotify but rarely checks their social media profiles daily. Attends 2–4 live gigs or club tours per year.
• Core Pain Points:
	1. Finds out about indie/touring shows via Instagram reels after Early Bird tickets sell out.
	2. Manually searches multiple ticketing apps every weekend to see who is playing in town.
	3. Struggles to tell if an artist performing locally is actually someone they listen to.
• Current Workarounds: Following local venue pages on Instagram, relying on friends' group chats, or occasionally browsing ticketing apps.

1.3 Key Product Assumptions

1. Supply Availability: Third-party ticketing partners (Songkick, Bandsintown, BookMyShow, District) expose reliable event metadata (artist ID, venue, timestamp, ticket URL) via APIs.
2. Intent Signal: High-affinity listening (top artists, repeat streams, saved tracks) strongly correlates with willingness to purchase local concert tickets.
3. External Handoff Acceptance: Users are comfortable completing payment on an external partner site for MVP v1.0, provided the handoff opens directly on the event booking page.

2. MVP Scope & Prioritization (RICE Framework)

To ship within a 6-week MVP cycle without bloating the core audio player, features were scored using RICE (Reach × Impact × Confidence / Effort).

Feature	Reach (1-10)	Impact (0.25-3)	Confidence (%)	Effort (Weeks)	RICE Score	Priority
Artist Page "On Tour Near You" Module
	8	3.0	90%	1.5	14.4	P0 (Must-Have)
Home Feed "Live Concerts Near You" Shelf
	9	2.0	85%	2.0	7.65	P0 (Must-Have)
Manual City Selector & GPS Permission Flow
	10	2.0	95%	1.5	12.6	P0 (Must-Have)
Event Detail Sheet & Partner Ticket Redirect
	8	3.0	90%	1.5	14.4	P0 (Must-Have)
In-App Native Ticket Checkout & Seat Map
	5	2.0	50%	8.0	0.62	Out-of-Scope (v2+)
Social "Friends Going" RSVP & Group Split
	6	1.0	60%	4.0	0.90	Out-of-Scope (v2+)
Push Notifications for Ticket On-Sale Alerts
	7	2.0	70%	3.0	3.26	P1 (Fast-Follow)


3. User Stories & Functional Requirements


3.1 Location & Personalization Engine

• US-01: As a listener, I want Spotify to detect my city (or let me pick one manually) so I only see concerts I can realistically attend.
	• FR-1.1: Request foreground location permission (When In Use) upon first interaction with the Live Events shelf.
	• FR-1.2: Provide a persistent city pill (e.g., 📍 Hyderabad ▾) allowing manual selection from supported metro cities if GPS is denied or the user is traveling.
	• FR-1.3: Rank local events using a weighted affinity score: Top Artists (90 days) > Saved Tracks > Genre Match.

3.2 Discovery Entry Points

• US-02: As a listener browsing my Home screen, I want a dedicated shelf showing upcoming local shows by artists I listen to.
	• FR-2.1: Render a horizontal carousel (Concerts Near You in [City]) below the primary "Jump Back In" shelf when ≥2 relevant events exist within a 50 km radius.
	• FR-2.2: Each card displays: Artist Image, Artist Name, Event Date (Fri, 24 Jan), Venue Name, and an affinity badge (e.g., "Because you listen to Anuv Jain").
• US-03: As a fan visiting an Artist's profile, I want to immediately see if they are performing in my city.
	• FR-3.1: Display an On Tour Near You banner directly beneath the artist's "Follow / Shuffle" header whenever the artist has a scheduled show in the user's selected city within 90 days.

3.3 Event Details & External Ticket Handoff

• US-04: As an interested concertgoer, I want to view event specifics and tap through to buy tickets quickly before they sell out.
	• FR-4.1: Tapping any concert card opens an Event Detail Bottom Sheet showing: Full Lineup, Date & Door Time, Venue Address (with map pin), Starting Price (e.g., ₹999 onwards), and Official Ticketing Partner name.
	• FR-4.2: Tapping the primary CTA (Find Tickets on [Partner]) opens an in-app browser webview (SFSafariViewController / Chrome Custom Tabs) deep-linked directly to the partner's checkout page with UTM attribution parameters.

4. Edge Cases & State Handling


State / Scenario	Expected System Behavior
Location Permission Denied
	Do not show an error screen. Display a clean prompt card with a Select Your City CTA button that opens a searchable city list.
Zero Events in Selected City
	Hide the Home shelf to preserve feed relevance. On the dedicated Live Events view, display: "No upcoming shows in [City] right now" alongside a button to "Explore Shows in Nearby Cities".
Tickets Sold Out
	Update the CTA button state to disabled Sold Out (greyed out) while keeping the event visible for 48 hours so users know the tour occurred, plus a Follow Artist toggle for future alerts.
Ticketing API Timeout / Stale Data
	Cache event feeds for 6 hours via CDN. If partner pricing fails to load, display Check Price on Partner Site rather than blocking the redirect.


5. Success Metrics & Guardrails


5.1 North Star Metric

• Weekly Qualified Ticket Click-Throughs (WQTC): Number of unique weekly active listeners who click Find Tickets on a local event detail sheet and successfully load the external ticketing partner page.

5.2 Supporting Funnel Metrics

1. Discovery Impression-to-Tap Rate: % of users viewing the Home shelf or Artist tour module who tap into an Event Detail Sheet (Target: ≥ 12%).
2. Event Detail-to-Partner CTR: % of Event Detail views resulting in an outbound ticket link click (Target: ≥ 25%).
3. City Setup Completion Rate: % of prompted users who successfully grant location or select a manual city (Target: ≥ 70%).

5.3 Guardrail Metrics (Protecting Core Audio Experience)

1. Daily Streaming Minutes per User: Must remain neutral (< 0.5% variance) — ensures concert discovery supplements rather than cannibalizes music listening.
2. Home Screen Bounce / Scroll-Past Rate: Must not increase by > 1.5% — ensures the new shelf does not clutter the primary audio discovery feed.

6. Analytics Instrumentation Schema


Event Name	Trigger	Key Properties
live_event_shelf_viewed
	Home shelf enters viewport (≥ 50% visible for 1s)	city_id, event_count, top_artist_match
live_event_card_clicked
	User taps a concert card on Home or Artist page	event_id, artist_id, source_surface (home_shelf | artist_page), position_index
live_event_ticket_handoff
	User taps Find Tickets CTA	event_id, artist_id, partner_name, ticket_status (available | low_stock)
live_event_city_updated
	User grants GPS or selects a city manually	method (gps | manual), city_id


7. Phased Rollout Plan

• Phase 1 — Internal Dogfooding (Week 1): Release via feature flag to internal employees across Bengaluru and Mumbai to validate partner deep links and location accuracy.
• Phase 2 — 10% City Beta (Weeks 2–3): Roll out to 10% of Free & Premium users in Hyderabad and Bengaluru; monitor guardrail streaming metrics and API latency.
• Phase 3 — 100% Metro GA (Week 4+): Expand to all Tier-1/Tier-2 cities with active ticketing inventory; evaluate WQTC lift for P1 push-notification prioritization.
