CoreMentor is an automated software solution for mentoring Ukrainian refugee and migrant students. Our goal is to replace labor-intensive mediation processes with a scalable digital layer.
Operational Logic:
The system pairs users via a weighted algorithm:
Language (50% - hard filter): No match without a common language.
Subject (30%): Competency-based matching (e.g., Math, English).
Timeslot (20%): Identifying overlapping weekly availability.
NGO coordinators monitor the pipeline via a dedicated dashboard. It immediately flags students without mentors or broken connections.
Pilot Phase & Technicals:
Managing 100 students and 40 mentors (one 60-min session/student/week), totaling ~350 logged hours per month. The system provides an open API, allowing other NGOs to integrate their databases.
Key Endpoints:
POST /register-mentor: Volunteer onboarding.
GET /match-suggestions: Ranked pairing list with score justification.
PATCH /session-log: Automatic tracking; triggers an alert after 2 weeks of inactivity.
Result: 10 hours of manual coordination reduced to 10 minutes of validation. Scalable, measurable, and transparent.

Budget Item Unit Qty Unit Cost (EUR) Total (EUR) Description
1. Personnel & Development 30,850
Senior Full-stack Developer Month 5 2,180 10,900 Core algorithm & API development.
Medior Full-stack Developer Month 5 2,140 10,700 Dashboard & Frontend implementation.
Pilot Coordinator Month 8 1,156
2. Tech Infrastructure 4,180
Cloud Hosting (AWS/Azure) Month 12 115 1,380 GDPR compliant, high-availability server.
Dev/Monitoring Tools Year 1 300 300 Error logging, CI/CD, and security tools.
External Security Audit Service 1 2,500 2,500 One-time penetration test & data audit.
3. Operations & Fieldwork 2,840
NGO Workshops Event 4 450 1,800 Venue, materials, and local catering.
Regional Travel & Training Trip 8 130
4. Legal & Admin 1,580
GDPR Legal Support Service 1 950 950 Privacy policy & Data Processing Agreement.
Communication / Outreach Month 12 52.5 630 Digital outreach for mentor recruitment.
GRAND TOTAL : 39 450
The budget for the CoreMentor project has been developed using a bottom-up approach, ensuring that every Euro requested directly serves the goal of creating a scalable, automated mentoring infrastructure. Our financial strategy is built on three core principles: technical excellence, operational feasibility, and data security.
1. Human Capital & Expertise (78% of Budget)
The most significant investment is in specialized technical and operational talent.
Engineering: We have calculated the costs for two full-stack developers based on regional non-profit sector benchmarks. The slight variation in their rates (2,180 and 2,140 EUR) reflects the specific technical seniority required for the algorithm development versus the frontend implementation.
Coordination: The budget for the Pilot Coordinator (9,250 EUR for 8 months) is essential for the „human-in-the-loop” validation. This ensures the platform is not developed in a vacuum but is actively used by 60 mentors and 120 students.
2. Infrastructure and Security-First Approach (11% of Budget)
Given that we work with sensitive data from refugees and minors, we have allocated a dedicated 2,500 EUR for an external Security Audit. This is a one-time expense to verify our „Zero-Knowledge” architecture before launch. The monthly cloud hosting cost (115 EUR) covers a GDPR-compliant, high-availability environment that can handle the increased traffic of the pilot phase without downtime.
3. Agility and Field Validation (11% of Budget)
A key innovative element is our commitment to iterative development. The budget for four NGO Workshops (1,800 EUR total) is not just for meetings; these are structured „stress-test” sessions where developers and field-workers refine the UI/UX based on real-time feedback. The regional travel budget ensures that the platform remains inclusive for organizations operating outside major urban centers.
Cost-Effectiveness and Sustainability
By requesting 39,450 EUR, we have optimized our costs to stay below the maximum threshold while ensuring full delivery. As a Open Source project, the investment made now into the documentation and API structure (included in the development hours) ensures that the platform can be maintained and scaled by the community long after the initial funding period
Beyond GitHub, we will ensure the platform’s accessibility through a dedicated documentation portal (GitBook) for non-technical NGO staff. To drive adoption, we will launch a live Sandbox environment for stakeholders to test the matching logic safely. Furthermore, we aim to register CoreMentor as a Digital Public Good, ensuring it reaches international refugee-support networks.
