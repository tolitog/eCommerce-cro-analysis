Here's the updated README with the Kaggle link and dashboard images added:

---

E-Commerce CRO Funnel Analysis

Dashboard Preview

![Dashboard 1](dashboard%201.png)
![Dashboard 2](dashboard%202.png)

This project proves I can approach a dataset the way a CRO analyst approaches a client engagement — start with the funnel, find where users stop moving toward a purchase, and deliver a recommendation the business can act on. The analysis was built on a synthetic e-commerce event dataset that mirrors the structure of a real GA4 export, covering 320,000 events across five funnel stages, four traffic sources, two device types, and five product categories. Because the data is synthetic, some numbers are unrealistic by real-world standards — and where that is the case, I said so.

A note on the data: conversion rates in this dataset are significantly higher than real-world benchmarks due to its synthetic nature. The analysis is designed to demonstrate funnel analysis methodology, traffic source attribution, and session-level thinking — skills that transfer directly to real GA4 data.

What I Found

The biggest leak in the funnel happens before a user commits to anything. Between viewing a product and adding it to cart, 43.4% of sessions drop off — the largest single loss point in the entire journey. This is a product page problem. Users are interested enough to look but not convinced enough to act. The silent questions they are not getting answers to are whether the product is worth the price and whether they can trust the purchase.

The shopping experience is consistent across devices and channels. Mobile and web convert within 0.2 percentage points of each other. All four traffic sources — Email, Organic, Ads, and Referral — convert within 0.6 percentage points. In real data these gaps would be meaningful optimization levers. Here they confirm the synthetic origin of the dataset, which I flagged rather than ignored.

The one area of genuine mobile friction is at checkout. Mobile completes the checkout to purchase step at 65.82% versus web at 66.78%. In a real implementation this is where you investigate payment flow, form length, and autofill behavior on mobile — small fixes with measurable revenue impact.

Women Pants leads every cut of the data. Highest conversion rate at 25.71% and highest total revenue at 14.8 million. It is the anchor category — the one you protect and promote before optimizing anything else.

How I Built It

The dataset has 320,000 event-level records with columns for user ID, session ID, event type, product category, price, device, traffic source, country, and city. Before any analysis I ran a full health check and caught a structural anomaly — view events outnumbered visit events, which in a real GA4 property would indicate ad blockers suppressing session start events or users entering directly on product pages via deep links. I documented the finding, adjusted the funnel entry point to view, and noted what this would mean in a live implementation.

Analysis was done in Python using Pandas. The funnel drop-off, traffic source comparison, device breakdown, and category performance were all calculated at the session level using unique session counts to avoid inflation from repeat actions within a single session. The dashboard was built in Google Looker Studio connected to Google Sheets, using eleven calculated fields defined at the data source level for consistency across all pages.

Tools Used

Python with Pandas, Google Looker Studio, Google Sheets

Dataset: User Event Funnel and Retention Analytics Dataset — available on Kaggle at https://www.kaggle.com/datasets/yashch05/user-event-funnel-and-retention-analytics-dataset

Dashboard

View the interactive dashboard here: https://datastudio.google.com/u/0/reporting/8da24190-2cbb-421e-89b3-440d378f5d5f/page/p_1tequ3fb3d

About

Computer Science student in the Philippines, building toward entry-level data analyst and CRO specialist roles. Business question first, always. I use AI for syntax and own the interpretation.
