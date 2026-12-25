# Cyber Smart — cyber.learnandfeellabs.com
Own-branding static site (no Muse): index.html course+registration, lab.html Episode 1 lab with subscribe/register gate, logo.jpg, CNAME.

## Deploy (parent browser task, signed-in GitHub + BigRock)
1. GitHub: create public repo `bhatiaparteek/cyber-smart-course-site`, upload index.html, lab.html, logo.jpg, CNAME.
2. Settings > Pages: Deploy from branch main/root, custom domain cyber.learnandfeellabs.com, Enforce HTTPS after cert.
3. BigRock DNS learnandfeellabs.com: add CNAME `cyber` -> `bhatiaparteek.github.io` (TTL 4h). Do not touch apex/www/mail records.
4. Verify https://cyber.learnandfeellabs.com and /lab.html, registration submit.
5. Registration backend: FormSubmit to parteek.bhatia@gmail.com — first submission sends activation email to that inbox; click activate once. Every registration then arrives by email (tracking list). Upgrade path: Google Sheet Apps Script or Brevo list.
6. Connect main site: add Cyber Smart card/link on learnandfeellabs.com -> https://cyber.learnandfeellabs.com ; add link in Ep1 YouTube description/pinned.
