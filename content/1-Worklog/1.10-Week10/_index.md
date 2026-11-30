---
title: "Week 10 Worklog"
date: 2026-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Connect the web app to the AI model.
* Deploy the web app to a staging environment for the whole team.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Configured the web app to run with real services: S3, SQS, Amazon SES, Supabase <br> - Ran the Playwright tests in GitHub Actions | 11/16/2026 | 11/16/2026 | [GitHub Actions](https://docs.github.com/actions) |
| 3 | - Added Google sign-in with OAuth 2.0 and created the OAuth client in the Google Cloud Console <br> - Email and Google share one account when the email matches, merged only when Google confirms the email <br> - Blocked the case where someone registered my email first without verifying it <br> - If the user cancels or Google fails, they return to the sign-in page with a message | 11/17/2026 | 11/17/2026 | [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2) |
| 4 | - Moved the database to Supabase <br> - Sent verification email with Amazon SES sandbox <br> - Added an admin role in organisations and a collapsible sidebar | 11/18/2026 | 11/18/2026 | [Supabase](https://supabase.com/docs), [Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html) |
| 5 | - Built the web side of the chatbot: send questions to the AI through a queue and receive the answers <br> - The chatbot answers with the real AI model <br> - Showed a progress bar during analysis | 11/19/2026 | 11/19/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| 6 | - Deployed the web app to staging on Railway <br> - Fixed the progress bar and model limits found in real runs <br> - Added trash, contract renaming and re-running an analysis | 11/20/2026 | 11/20/2026 | [Railway](https://docs.railway.com/) |

### Week 10 Achievements:

* The web app analyses contracts and answers chat with the real AI model.
* A staging link the team can try.
* Can configure email sending with Amazon SES.
* Attended AWS Student Community Day Vietnam 2026 (see section 4).
