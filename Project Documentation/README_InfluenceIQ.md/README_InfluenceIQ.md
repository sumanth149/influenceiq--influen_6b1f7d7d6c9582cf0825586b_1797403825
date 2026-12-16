# InfluenceIQ – Influencer Scoring & Brand Collaboration Manager

Salesforce Platform project documentation and user guide.

## 1. Project overview
InfluenceIQ is a Salesforce-based application for managing influencer information, social media profiles, performance metrics and brand campaigns. It uses configurable weighted scoring, Apex automation, dashboards, analytics, a leaderboard and campaign recommendations.

### Problem and objectives
Manual influencer evaluation can be time-consuming and inconsistent. InfluenceIQ centralises influencer data, tracks performance, calculates scores, manages campaigns and helps identify suitable influencers.

## 2. Salesforce data model
| Object | Purpose | Key fields described in the project report |
|---|---|---|
| `Influencer__c` | Influencer profile and overall performance | Name, Email, City, Niche, Overall Score, Engagement Rate, Audience Quality |
| `SocialProfile__c` | Social media accounts | Username, Platform, Profile URL, Follower Count, Engagement Rate, Account Status, Influencer |
| `Metric_Snapshot__c` | Dated performance measurements | Snapshot Date, Follower Count, Follower Growth, Engagement Rate, Audience Fit, Campaign ROI, Influencer |
| `BrandCampaign__c` | Brand campaign requirements | Campaign Name, Brand Name, Budget, Required Niche, Target Platform, Start/End Date, Status |
| `Collaboration__c` | Influencer-campaign participation | Collaboration and status information |

`ScoreWeight__mdt` stores configurable Engagement, Growth, Audience Fit and ROI weights and an Active setting. The project report names the configuration record `InfluenceIQ_Default_Weights`.

## 3. Scoring methodology
| Criterion | Weight |
|---|---:|
| Engagement | 35% |
| Follower Growth | 25% |
| Audience Fit | 25% |
| ROI | 15% |
| **Total** | **100%** |

`Overall Score = (Engagement Score × 0.35) + (Growth Score × 0.25) + (Audience Fit Score × 0.25) + (ROI Score × 0.15)`.

The Apex scoring service normalizes each raw metric to a 0–100 score:
- **Engagement:** ≤0 → 0; <1 → 20; <2 → 40; <4 → 60; ≤6 → 80; >6 → 100.
- **Follower growth:** ≤0 → 0; <2 → 20; <5 → 40; <10 → 60; ≤20 → 80; >20 → 100.
- **Audience fit:** ≤20 → 0; ≤40 → 20; ≤60 → 40; ≤80 → 60; ≤90 → 80; >90 → 100.
- **ROI:** <0 → 0; <25 → 20; <50 → 40; <100 → 60; ≤200 → 80; >200 → 100.

The service reads the active metadata weights and latest Metric Snapshot, calculates the weighted score and updates `Overall_Score__c`. Missing metrics are excluded from the available-weight denominator. The final score is rounded to two decimal places.

## 4. Setup and deployment
### Prerequisites
- Salesforce org with access to the InfluenceIQ application.
- Salesforce CLI installed and the Salesforce project source available locally.
- Permissions to deploy metadata and execute Apex tests.

### Connect and deploy
Run these commands from the Salesforce project root:
```bash
sf org login web --alias InfluenceIQ
sf org list
sf project deploy start --target-org InfluenceIQ
```
Complete the browser login and verify that `InfluenceIQ` is the intended target org before deploying. Review the deployment output for errors.

### Open the app
In Salesforce, open the App Launcher, search for **InfluenceIQ**, and launch the Lightning App. Use the navigation tabs to access the custom objects and dashboard.

## 5. User guide
1. Create or update influencer records and associated social profiles.
2. Add Metric Snapshot records containing current follower, growth, engagement, audience-fit and ROI values.
3. Create Brand Campaign records with niche, platform, budget and date requirements.
4. Record collaborations to track participation and influencer availability.
5. Open the dashboard to review KPIs and analytics charts.
6. Open the leaderboard to search, filter by niche/platform/city and sort by overall score.
7. Open Influencer Recommendations, select a campaign and request recommendations. Review the eligible influencers and scores.

## 6. Automation, testing and maintenance
Metric Snapshot insert/update events initiate score processing. Queueable Apex performs asynchronous scoring; Batch Apex processes records in groups; Scheduled Apex runs recalculation at configured intervals; Error Logger records processing errors.

Apex test classes cover scoring methods, record-level scoring, trigger processing, batch/scheduler behaviour and recommendations. Run tests after changes and inspect test results and code coverage. Project screenshots previously showed seven passing scoring test methods and 91% overall coverage at that time; rerun the complete suite before reporting current coverage.

Validation Rules help maintain data quality, Salesforce access controls protect records and fields, and object relationships support data integrity. Update this README whenever the schema, scoring policy, deployment steps or user interface changes.

---
*Scoring thresholds reflect the InfluencerScoringService logic shared during project implementation. Verify the live Apex class and active ScoreWeight__mdt record if the scoring configuration changes.*