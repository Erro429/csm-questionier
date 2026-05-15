Upload-ready package for Consensus Media ICP Intake

Contents:
- index.html
- vercel.json

Google Sheet (check the "Dreamgiant" tab):
https://docs.google.com/spreadsheets/d/1yIAM4hwTYB8g0kjriDcEC03el5W1q9aHV-0MriShqT4/edit

Apps Script Web App (same as dream-giant-build-brief):
https://script.google.com/macros/s/AKfycbyukHWvC5Og6RMTC-u5AJeVHXngHqz2z7WEIrUISM5YJYsyBe1c8-QP-8orgHZfuA6d/exec

How to host:
1) Upload this entire folder to Vercel or Netlify.
2) Redeploy after updating index.html if you change the form.
3) Submit one test answer and confirm rows on the Dreamgiant tab (pageTitle column shows Consensus Media).

Important:
- Uses the same Apps Script + spreadsheet as Dream Giant onboarding / build brief.
- Payload: tabName, submittedAt, pageTitle, answers[] (one row per question).
- If submit fails, redeploy Apps Script as Execute as: Me, Who has access: Anyone.
