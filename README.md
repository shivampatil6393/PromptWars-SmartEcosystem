# CampusPulse — Prompt Wars

Challenge: Campus & Industries: Building Smarter Ecosystems

## Problem
Campus and industrial facilities often receive maintenance, safety and resource issues through fragmented channels. This can delay triage and obscure resolution status.

## Solution
A browser-based reporting dashboard that collects location, category, severity, affected population and description; routes issues to a suggested department; ranks issues by urgency; and tracks resolution. No external API or paid service is required.

## Run
Open `index.html` in a modern browser, or deploy the root of the main branch using GitHub Pages.

## Prioritization
Score = severity × 25 + min(25, affected people / 4) + 20 for safety issues. High >=75, medium >=45, otherwise low. Critical issues always score at least 75. This is deterministic triage, not a trained AI model or emergency alert system.

## Demo
Load sample reports, create a report, verify the sorted queue, resolve/reopen it and export JSON. Data is local to each browser; there is no shared database, authentication or real department notification. Do not enter private or sensitive data in a public demo.

## Future work
Shared authenticated backend, real-time notifications, audit logs, validated routing and optional sensor integration.
