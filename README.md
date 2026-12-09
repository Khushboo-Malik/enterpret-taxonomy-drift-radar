# Customer Feedback Taxonomy Drift & Merge Radar (Concept for Enterpret)

> Unofficial concept by Khushboo Malik for Enterpret.

I was exploring how Enterpret turns multi-channel feedback into clean customer-intelligence taxonomies and noticed how easily overlapping labels like "Checkout slow" and "Payment latency" can split real user signal across dashboards. So I built a quick drift radar that flags high-similarity label pairs and previews their merged priority impact before applying. Mock data only.

## Live Demo
https://khushboo-malik.github.io/enterpret-taxonomy-drift-radar/

## What it demonstrates
- Automatic detection of semantically overlapping taxonomy labels across Zendesk, G2, Gong, and Slack
- Interactive "Merge & Undo" preview showing how unifying split labels changes #1 PM priority rankings
- Traceable verbatim quotes attached to every candidate merge