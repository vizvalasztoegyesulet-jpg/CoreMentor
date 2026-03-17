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
