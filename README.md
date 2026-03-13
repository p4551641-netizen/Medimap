# Medimap
💊 Pharmacy Desert Navigator
A localized Progressive Web App (PWA) designed to bridge the gap in prescription affordability. The platform empowers elderly and uninsured individuals to find the lowest medication prices, compare pharmacy wait times, and access discount coupons through real-time crowdsourced data.

🌟 Features
For Patients & Caregivers
Smart Barcode Scanner: Scan prescription bottles to instantly identify medications.

Price Comparison Map: Geo-located view of nearby pharmacies with real-time price points.

Wait-Time Indicator: User-reported pharmacy busy-ness levels to save time for elderly patients.

Coupon Wallet: Integration of digital discount codes and manufacturer assistance programs.

Offline Mode: Access saved pharmacy locations and price history without an active internet connection.

For "Price Scouts" (Gamification)
Data Crowdsourcing: Users earn "Health Points" for verifying or updating prices at local pharmacies.

Leaderboard: Community recognition for the most active contributors.

Verification System: Multi-user verification to ensure data accuracy.

💻 Tech Stack
Frontend: React + TypeScript + Tailwind CSS

PWA Features: Vite PWA Plugin (Service Workers, Manifest)

Backend: Supabase (PostgreSQL + Real-time subscriptions for price updates)

Scanner: html5-qrcode or Zxing for browser-based barcode scanning

Maps: Google Maps API or Leaflet (OpenStreetMap)

Icons: Lucide React

🛠️ Getting Started
1. Prerequisites
Node.js 18+

Supabase Account

Google Maps API Key (Optional for Map view)

2. Environment Setup
Create a .env file in the project root:

Code snippet
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_key
VITE_GOOGLE_MAPS_API_KEY=your_api_key
3. Database Schema
The database is structured to handle high-frequency community updates:

pharmacies - Name, location, and contact info.

medications - Global database of drug names and dosages.

price_logs - Crowdsourced price entries with timestamps.

users - Profiles with "Scout" points and reward history.

coupons - Available discounts linked to specific pharmacies.

🚶 Key Workflows
The Comparison Workflow
Search: User scans a barcode or types a medication name.

Filter: Sort by "Lowest Price," "Shortest Wait," or "Closest Distance."

Navigate: Select a pharmacy and get directions via the integrated map.

Save: Apply a digital coupon at the checkout counter.

The "Scout" Workflow
Check-In: User arrives at a pharmacy.

Update: Input the current price for a common medication.

Validate: Confirm if the current "Wait Time" displayed is accurate.

Reward: Earn points toward the monthly "Community Health Champion" badge.

🎨 Design System
Colors
Primary: Indigo (#4F46E5) - Professional & Medical

Secondary: Teal (#14B8A6) - Health & Wellness

Accent: Rose (#F43F5E) - Savings & Urgent Alerts

Background: Soft Gray (#F9FAFB) - Low eye strain for elderly users

Typography
Font: Inter or System UI (Sans-Serif)

Accessibility: High contrast ratios and large touch targets (minimum 44x44px) for elderly dexterity.

🚀 Future Enhancements
AI Price Prediction: Predict price fluctuations based on historical trends.

Direct-to-Home Delivery: Integration with local delivery startups.

Multilingual Support: Hindi and regional language support for rural accessibility.

Reminder System: Automatic notifications when it's time to refill a prescription.

📄 License
MIT License
