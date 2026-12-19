# NestGuard-AI-Property-Managment
NestGuard AI – An intelligent AI-powered property management platform featuring smart security, predictive maintenance, tenant management, IoT monitoring, digital agreements, and automated property operations.
NESTGUARD AI — OFFLINE-FIRST SMART PROPERTY MANAGEMENT
=======================================================

NestGuard AI is a zero-cloud, 100% on-device smart property management web app
built for owners and tenants. It runs entirely in the browser using localStorage,
on-device heuristics, canvas pixel-diffing, and Web Speech APIs — no backend required.

Live Demo:        https://nestguard-4ntz58jsy-sanjai-b5e5.vercel.app
Production Alias: https://rohitha.cv


CORE FEATURES
-------------
1. Owner / Tenant Hub
   Role toggle (Owner / Tenant), rent collection & due summary, and interactive
   maintenance ticket status cycling.

2. Rent Payment
   Pay monthly rent or record owner-verified offline payments with unit & payment
   method tracking.

3. Snap-to-Ticket & Voice Triage
   Capture issue photos, use voice-to-text (SpeechRecognition), auto-classify
   category (Plumbing, Electrical, Carpentry, General) and urgency (CRITICAL, HIGH,
   NORMAL), and auto-assign technicians.

4. Move-In / Move-Out Dispute Shield
   On-device canvas pixel-diff comparison between move-in and move-out photos to
   separate normal wear-and-tear from new damage, with printable PDF inspection reports.

5. EB Bill Direct TNEB Link & Sub-Meter Split
   Save your TNEB consumer number locally, jump directly to official TANGEDCO / TNEB
   Quick Pay portals, and split sub-meter electricity bills among roommates.

6. Zero-Cloud Lease Analyzer
   Paste rental agreement text to extract rent, deposit, due date, lock-in period,
   and penalty/deduction flags locally.


10 SELECTED ADD-ON FEATURES
---------------------------
- Predictive Maintenance AI: Flags upcoming maintenance risks before they escalate.
- Property AI Assistant: Offline Q&A assistant for rent, TNEB links, maintenance,
  lease terms, visitors, and SOS.
- Digital Twin Property (3D-style): Interactive isometric unit map showing live
  occupancy, rent, and ticket status per flat.
- IoT Electricity & Water Monitoring: Live-style telemetry bars for kWh usage,
  water tank level, and leak/surge alerts.
- Emergency SOS: Persistent header SOS button to trigger instant emergency alerts
  to owners and authorized contacts.
- Visitor Management & QR Pass: Register visitors, generate QR entry passes, and
  track entry/exit logs.
- Digital Agreement & E-Sign: Draft and digitally sign rental agreements on-device.
- Smart Security Monitoring: CCTV feed status tiles and anomaly alerts.
- Automatic Maintenance Assignment: Auto-routes tickets to the right technician
  based on detected category.
- Tenant Community Marketplace: Browse and post rooms, parking spaces, and local
  services.


HACKATHON-WINNING EXTRAS
------------------------
- Tenant Trust Score Passport: Portable on-device reliability score (92 / 100 - Gold)
  with a shareable hash for future landlords.
- Power & Water Outage Mesh: Offline-first resident noticeboard for TNEB power cuts,
  water shutdowns, and lift maintenance with ETAs and generator battery status.
- Owner ROI & Revenue Simulator: Live interactive sliders for average rent, occupancy,
  and maintenance budget to calculate gross revenue, net profit, and annual yield.
- Offline P2P State Sync (Zero-Cloud): Export/import Base64 snapshot tokens to sync
  tickets and TNEB data between Owner and Tenant devices without internet.
- Green Building Eco-Score & Carbon Saver: Computes sustainability rating (A+, A, B)
  and estimated monthly CO2 savings from IoT telemetry.


RUNNING LOCALLY
---------------
Open index.html directly in any modern browser, or serve it with:
  npx serve .


DEPLOYING TO VERCEL
-------------------
  npx vercel --prod --yes
