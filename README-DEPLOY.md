# Cyber Smart — cyber.learnandfeellabs.com
Own-branding static site (no Muse): index.html course+registration, lab.html Episode 1 lab with subscribe/register gate, logo.jpg, CNAME.

## Deploy (parent browser task, signed-in GitHub + BigRock)
1. GitHub: create public repo `bhatiaparteek/cyber-smart-course-site`, upload index.html, lab.html, logo.jpg, CNAME.
2. Settings > Pages: Deploy from branch main/root, custom domain cyber.learnandfeellabs.com, Enforce HTTPS after cert.
3. BigRock DNS learnandfeellabs.com: add CNAME `cyber` -> `bhatiaparteek.github.io` (TTL 4h). Do not touch apex/www/mail records.
4. Verify https://cyber.learnandfeellabs.com and /lab.html, registration submit.
5. Registration backend: FormSubmit to parteek.bhatia@gmail.com — first submission sends activation email to that inbox; click activate once. Every registration then arrives by email (tracking list). Upgrade path: Google Sheet Apps Script or Brevo list.
6. Connect main site: add Cyber Smart card/link on learnandfeellabs.com -> https://cyber.learnandfeellabs.com ; add link in Ep1 YouTube description/pinned.

## Update 2026-12-25 — locked course contents
index.html now shows all 10 episodes/sessions/tools/labs openly with 🔒 locked badges; hero CTA is "Register free to unlock" + "See all course contents" (no direct "Open Episode 1 Lab"). Registration (or ?registered=1 return) sets localStorage `cyber-registered=1`, unlocking Episode 1 lab link; Episodes 2–10 show Friday unlock dates 22 Jan–19 Mar 2027. lab.html direct visits without registration show a locked overlay linking to ./#register (with "already registered" unlock). Static-site honour gate — not server security.
Redeploy: replace index.html + lab.html in repo bhatiaparteek/cyber-smart-course-site root (keep CNAME/logo.jpg), wait Pages deploy, verify https://cyber.learnandfeellabs.com/ locked view, register test -> Ep1 unlocked, and /lab.html overlay in a fresh/incognito browser.
