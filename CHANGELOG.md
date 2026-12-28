# MatchMentum Changelog

All notable changes to MatchMentum are documented here.  
Format: **Added** (new features) | **Changed** (modifications to existing) | **Fixed** (bug fixes) | **Removed** (deleted functionality)

Changes ship whenever they pass testing on staging, with no fixed release day. Hotfixes ship immediately as patch releases (e.g. v1.0.1).

---

## [Unreleased]

> Items logged here since last release. Move to a versioned section on release day.

### Added
- PROD-51 (PROD-55, 56, 57): Users can request account deletion from Account Settings. The new Delete Account section opens a dialog that requires typing DELETE. Active Lite and Pro subscribers also see a "Cancel subscription instead" option with their renewal date, plus a warning that deleting cancels the plan immediately with no refund. Confirming calls the new `request-account-deletion` Netlify function (backend, on `main`), which sets `subscriptions.deletion_requested_at`, cancels any active Stripe subscription with no proration, and reports whether the account was used. The user sees the used or unused message and is signed out. Signing back in shows only a "Deletion requested" screen until the account is deleted. Nothing is deleted automatically: the weekday health check reports pending requests, and they're processed by hand within 72 hours (Confluence runbook "Processing account deletion requests").
- PROD-55: Free-trial reuse block (database). A `BEFORE INSERT` trigger on `subscriptions` starts the trial already expired when the new user's email matches a deleted, used account in `trial_reuse_blocks`. Emails are stored only as an HMAC hash keyed from Supabase Vault; gmail.com addresses ignore dots and anything after "+". If the check fails for any reason, signup continues with a normal trial.
- PROD-50: Help & Support page, in the sidebar slot where About & Guidelines was. It has 25 FAQ answers in six groups (Getting started, Plans and billing, Your Resume Readiness Score, Privacy and your data, Using AI responsibly, Account), topic buttons that jump to each group, and a "Still need help?" card with the support email. It replaces the earlier email-only sidebar link.
- PROD-50: Common Questions section on the landing page, between Responsible Use and Pricing, with six questions for signed-out visitors and a link to email support. Answers come from one list (`FAQ_ITEMS`) shared with the Help & Support page, so a question on both pages always shows the same answer.

### Changed
- PROD-68: The recent experience, older experience and projects writers no longer use em dashes. When a profile has one, the writer rewrites that part with a comma, parentheses or a new sentence, and is told not to swap in an en dash or spaced hyphen (number and date ranges keep theirs). Em dashes were removed from the prompts' own wording, which the model could copy, and "from scratch" joins the experience banned lists.
- PROD-73: **Start Over** on Review Profile is now **Clear Work Experience**, next to "+ Add job". It removes only the jobs and keeps everything else in the profile, and the user stays on the page to enter them again. The dialog opens with Cancel selected, and a failed save shows an error and keeps the jobs.
- PROD-70: The resume writer now meets the readiness checks MatchMentum controls by design. The experience writers return bullets per role as JSON, and code writes the Professional Experience heading and every role header from the profile: the job title in bold, then `Company | Month YYYY – Month YYYY`. Role headers no longer include a location, since profile roles have no location field. Code keeps at most 6 bullets on the two most recent roles and 5 on older roles (the writers now list the most relevant first), and at most 15 skills in 4 groups in Core Competencies. Section headings are set to the standard names. Before the resume is shown, code checks for repeated opening verbs (counting tenses of a verb as the same verb) and for a summary over 3 sentences or 25 words per sentence, and makes one targeted rewrite for each problem it finds. These checks run inside the same generation and don't count as extra usage. If the experience JSON can't be read, the writer retries once, then the generation fails with the usual error and no usage is counted.
- PROD-63: Readiness check cleanup. The check now reads the resume as plain text, so it no longer flags markdown symbols users never see, and it's told today's date, so a role that started this year is no longer called future-dated. It no longer recommends changes to choices MatchMentum makes (formatting, section order, grouped skills, bullet and summary wording), and never recommends using the job's title or adding terms the resume doesn't show; anything it can't verify is asked as a question ("Did you...? If so, add it to your profile"). Notes speak to the user as "you". The format and structure scores now measure role details and progression instead of layout, so scores may shift.
- PROD-62: The summary and both experience writers use the job posting's wording for work the candidate's history shows (from the qualifications, which the job analysis words as the posting does), keeping the history's tools and numbers. Tool, product, certification, title and employer names are never swapped for comparable ones.
- PROD-67: Bullet counts now taper with recency and relevance: the two most recent roles get 4 to 5 bullets (6 only when the history supports 6 strong results; the most recent role used to get 5-7), and older roles get 2 to 3, or up to 5 when the role is directly relevant to the job. Fewer whenever the history can't truthfully support more. No two bullets open with the same verb: the older-roles writer is given the verbs the recent-roles writer used (`_bulletOpeningVerbs`). A current role is written in present tense and every other role in past tense. The professional summary is now 3 sentences for candidates with 3+ years of experience (2 or 3 for shorter histories), with no sentence over 25 words: a held title, years and focus, then the 2 strongest achievements for the job with their numbers. Total years of experience is computed in code from the role dates (overlaps merged, gaps skipped) and passed to the prompt as a fixed number; the model may not state years for a role type, title, industry or skill. The summary opens with a title the candidate has held, never the target job's title unless they've held it. Core Competencies now lists relevant skills only, 15 at most in up to 4 groups, with a definition of what counts as a skill; tools and methods named in the work history count. Neither section pads to reach a length. Added a fictional example of length and shape, banned "track record", "results-driven", "progressive experience", "from scratch", "consistent pattern", "hands-on practitioner" and "scalable", and banned em dashes in these sections.
- PROD-57: The Help & Support answer to "How do I delete my account and data?" now points to Account Settings > Delete Account instead of emailing support.
- PROD-58: Privacy Policy and Terms updated for account deletion (Effective Date November 15, 2026). Privacy: Deleted Accounts explains what's deleted and the limited record kept for used accounts; "How to Exercise Your Rights" and "Contact Us" point to Delete Account, with email as the backup. Terms: deleting an account cancels any active subscription immediately with no refund for the rest of the period.
- PROD-44: README's Subscription Tiers listed the free plan as 10 job analyses per month. It now describes the 7-day free trial: unlimited analyses, 3 resumes, no cover letters. The Terms of Service already matched (updated with PROD-50).
- PROD-50: The "Read Guidelines" link in the footer notice under the app now says Help & Support and opens the Help & Support page.
- PROD-33: A resume upload that can't be processed now shows the same message on Setup and Review Profile: "We couldn't read that file. Please try again, or enter your details by hand." Setup used to say "Error processing documents. Please try again." Review Profile said "Error processing file. Please try again or use manual entry," though that screen has no Manual Entry button.

### Removed
- PROD-73: The option to delete a profile. Start Over deleted the whole `user_profiles` row, including the terms acceptance date, marketing choice and account name. `startOver`, `deleteProfileFromCloud` and the empty `hideDocumentUpload` are gone. Delete Account is unchanged.
- PROD-58: The 7-Day Money-Back Guarantee in the Terms of Service (§8.2). It had been there since the first version but was never the intended policy; the 7-day free trial is the try-before-you-pay. Refunds are now at MatchMentum's discretion.
- PROD-50: About & Guidelines page (`about-section`). Its score explainer and privacy points moved into the Help & Support FAQ. The "What it does / doesn't do" grid and responsibilities list repeated the acknowledgment every user sees before their first resume.

### Fixed
- PROD-80: Cover letters and the projects section are now checked against the profile before they're shown. The cover letter instructions were rewritten as one set (`_coverLetterInstructions`), used for the first draft and any rewrite. The writer gets the profile as numbered lines and ends each sentence about the person, including the closing, with the number of the line it came from. It tells a few pieces of work the way the person would, using only the details that matter for the job. `_letterProblem` uses those numbers to catch work credited to the wrong employer, separate facts joined together, a bigger part than the profile gives, and figures that aren't there. A sentence that depended on one that was removed no longer stays behind. One AI fact check (`_checkLetterAgainstProfile`) compares each sentence with only its own lines. The numbers are removed before the letter is shown. If something is cut or the letter is too short, `_finishLetter` has it rewritten and checked again, up to twice. If the check can't finish after one retry, the letter still appears with a notice asking the user to read it closely. `_checkProjectsAgainstProfile` uses no AI: a project statement that adds something or leaves part of the work out is replaced with the person's own wording. Usage is still counted once per document.
- PROD-81: Cover letters no longer rely on the same AI-sounding sentences. The instructions in `buildCoverLetterText` now state the letter's purpose (what the person did and how it relates to this job), replace nine habits with stronger wording, ban em dashes (code removes any that are left, `removeCoverLetterDashes`), and limit the letter to work the person has done, with no promises about the new role. Letters show the link to the job through which work they describe, and no longer tell the employer what the posting says. The writer no longer receives the AI-written job analysis, only the title and company from it, because letters repeated the analysis's opinions as facts about the person. The user's tone choice decides the voice: each tone has its own description (`COVER_LETTER_TONES`) and sample letter (`COVER_LETTER_SAMPLES`), and only the chosen one is sent. Concise letters are now 120 to 170 words. The tone picker's descriptions for Confident and Concise match the new wording.
- PROD-79: Resume bullets no longer claim purposes, results or conclusions the profile doesn't state. Both experience writers follow a new rule (`PROFILE_ONLY_RULE`): each bullet comes from one statement in the work history, true matches with the posting stay, no conclusions about the work, and no reference to the job posting. Before the resume is shown, `_checkBulletsAgainstProfile` compares each bullet with its profile line. Bullets that add words are checked in at most 3 extra AI requests, and unsupported parts are removed or the bullet is replaced with the user's own line. If a check fails or takes over 30 seconds, the user's own lines are used and the resume still finishes. The repeated-verb fix now keeps the original bullet if the new verb changes the level of responsibility. No extra usage is counted.
- PROD-79: The professional summary now opens with a held job title, total years of experience and up to 3 employers, written by code (`_summaryOpening`), so years are never tied to a skill, industry or type of work. Its achievement sentences go through the same profile check as the bullets, inside the same requests. Core Competencies shows only skills the profile lists, in its wording (`_onlyProfileSkills`), with job matches first. If the profile has no skills list, only skills named in the work history are shown.
- PROD-79: A bullet can no longer lose a figure the profile gives for that work (such as "up to 500,000"), "Designed" can't become "Built", and finished work in a current role stays in past tense. This changes PROD-67's rule that every bullet in a current role is in present tense.
- PROD-79: A bullet that left out part of the user's own line ("Built and maintained" shown as "Maintained", or a closing detail cut off) now shows the user's full line (`_leavesOutPart`). Rewordings stay. Lines over 50 words, first-person lines and vague lines ("various", "as assigned") are not restored. No AI requests added.
- PROD-79: The two most recent jobs now fill to 6 bullets when the profile has more to show (`_fillBullets`). The user's own missing lines are added, lines with a figure first. Before, the AI could stop at 5 and leave out strong work. No AI requests added.
- PROD-79: A resume could fail with "The experience section could not be written" when the AI's reply had a stray bracket or comma. The bullets are now read despite it.
- PROD-73: Uploading a resume to a profile with no jobs could put titles, companies and dates in the wrong fields, and could show a conflict between two of the resume's own jobs when the titles were similar. The parsed jobs are now saved as they are.
- PROD-73: On Review Profile, **Confirm & Continue** kept warning about conflicts after every one had a choice, until the user also clicked Apply & Merge. It now applies the choices, saves and continues. The conflict message no longer says new items were already added, and edits made while the conflict cards are open are kept.
- PROD-64: On a dropped connection, a signed-in user was treated as signed out outside navigation too. Analyze, Generate Resume and Generate Cover Letter opened the upgrade pop-up (even on paid plans), choosing a plan said "Please log in to continue.", and Account Settings failed to save. These now show "Couldn't connect. Please check your connection and try again." with no pop-up and no Stripe call. Profile and document cloud saves that were skipped silently now keep the browser copy and warn once: "Saved on this device. We couldn't reach your account, so it'll sync next time you save." A shared `getCurrentUser()` helper tells a connection error (`AuthRetryableFetchError`) apart from a signed-out user, and `showSection` (PROD-31) uses it too.
- PROD-65: Job analyses sometimes talked about the user by name in third person ("At TQL, Morton did..."), like a recruiter's notes about a candidate. The analysis prompt no longer receives the user's name, email, phone, LinkedIn or contact line (none are used in grading; location still is), and a new writing voice rule tells the model to address the user as "you" in every assessment, strength, gap and recommendation. Grading rules and score math are unchanged.
- PROD-66: In the gap modal, **Go back and edit** started over: it asked Claude for new questions and cleared every answer, job choice and When/Role entry. It now shows the same questions with everything the user entered (`editGapAnswers`). The back button no longer appears on the question screen after Cancel, and **Save answers** no longer stays disabled when the modal is opened for a second analysis on the same page load.
- PROD-31: On a dropped connection, a signed-in user who clicked into Setup, Review Profile, Analyze Job, My Files, Help or Find a Role got the signup pop-up as if signed out (Supabase returns the connection error as "no user"), and other failures did nothing. `showSection` now shows "Couldn't connect. Please check your connection and try again." and keeps the user on the current screen. Signed-out users still get the signup pop-up.
- PROD-30: Debug mode was hardcoded on for every user, so matchmentum.com printed internal messages in the browser console (request sizes, rate-limit counts, flow notes) and showed a raw "analyses_log insert failed" toast when the history write failed. `DEBUG` is now on only for matchmentum-staging.netlify.app and localhost, and off everywhere else.
- PROD-25: The homepage job description box kept the last job after Analyze, so returning users saw the old job and could analyze it again by accident. The box now clears once the Analyze Job screen opens (`handleWelcomeAnalyze`). If the user is sent to signup instead, their pasted text stays.
- PROD-24: The resume writers only saw part of the candidate and the job. The summary writer got "See work history" instead of the roles and only the first 300 characters of skills; only the first 8 required qualifications and the top 5 strengths were passed; preferred qualifications were never passed; projects, education and certifications were cut at 1,500 / 800 / 1,200 characters. All five writers now get the full profile, every strength, and every required and preferred qualification with the credit earned and the evidence (`formatQualificationsForResume`), and are told to surface the ones the candidate earned credit for where the work history supports them. Anti-fabrication rules, bullet counts and output format are unchanged.
- PROD-23: When a paid subscription ended, the Stripe webhook saved outdated free-plan limits (10 analyses, 0 resumes) to the account. It now saves the app's free-plan limits (unlimited analyses, 3 resumes, 0 cover letters). No change for users; the app uses its own `TIER_LIMITS`. Backend only (`stripe-webhook.js`); three existing rows were corrected by SQL.
- PROD-41: Upload Additional Resume on Review Your Profile always failed with "Error processing file" when the new resume didn't conflict with the profile. The upload now merges the new resume on top of the profile plus any unsaved edits in the form, so new jobs and skills are added and the edits are kept (also when conflict cards are shown). `confirmProfile` and the upload now read the form through one shared `readReviewForm()`. Contact fields (name, email, phone, location, LinkedIn) no longer silently switch to whichever value is longer: a blank field is filled from the resume, formatting-only differences keep the profile's value, and real differences show a Keep Current / Use New card. This applies to every resume upload that merges into an existing profile.
- PROD-54: Subscription renewals never reset Lite usage or updated billing dates, so 10 resumes and 10 cover letters a month became 10 total. `stripe-webhook.js` now reads the subscription ID and billing period from both Stripe payload layouts (backend, pushed separately). The limit-reached pop-up no longer tells paying Lite users they're on a trial: it says the allowance is for this billing period and shows the reset date. Labels now read "resumes" and "cover letters".
- PROD-53: A Lite subscriber who upgraded to Pro from the Pricing page or the upgrade pop-up got a second Stripe subscription, and Lite kept billing with no way to cancel it in the app. Anyone with an active Lite or Pro subscription now goes to Manage Subscription (the Stripe customer portal) to switch plans, and the Pricing page shows "Current plan" and "Switch to Pro" or "Switch to Lite". In the portal, upgrades take effect right away with a prorated charge, and downgrades wait until the end of the billing period (Stripe portal settings, Oct 21).
- Paid Lite and Pro subscribers were blocked as "trial expired" seven days after signup because upgrading never cleared `trial_expires_at`. `getUserSubscription()` now skips the trial expiry check for Lite and Pro.
- Double-clicking Analyze, Generate Resume, or Generate Cover Letter could start two runs at once, counting usage twice. Each action now ignores a second click while one is running, and the Analyze button shows "Analyzing..." until it finishes.
- AI calls ran at the default temperature instead of 0 because `claude-proxy.mjs` dropped the `temperature` value sent by the app. Match scores for the same job description could differ by 14+ points between runs.
- PROD-6: Resumes generated for profiles with work experience saved as one text block had no work history ("No recent work history was provided"). `_normalizeExperienceForResume` now reads both the text format and the job list.
- PROD-8: New profiles were saved with work experience as raw text until the user clicked Confirm, so anyone who left at Review Profile stayed in that format. Work experience is now converted to a job list before the first save, and every cloud save (`saveProfileToCloud`) converts it as a backstop.
- PROD-7: Profiles already stuck in the text format are converted to a job list and saved back the first time they load (`loadProfileFromCloud`), with no action from the user.
- PROD-20: On first login, simultaneous subscription lookups each tried to create the row, and the ones that lost returned nothing (usage widget hidden, possible "no subscription" upgrade modal). Lookups now share one request, an "already exists" conflict loads the existing row, and a new row gets its trial days left calculated on first load.
- PROD-9: The resume parser asked the AI for work experience as one block of text, then split it into jobs by pattern matching, which put resume headers, bullets and education in the wrong places. The AI now returns each job separately (title, company, start date, end date, description), using the same saved format as PROD-8.
- PROD-45: In My Files, the Download as DOCX button on a saved file's View screen did nothing for any file loaded from the cloud. The file ID was written into the button unquoted, so the click threw a JavaScript syntax error. The ID is now quoted.
- PROD-46: In My Files, View, Download DOCX and Delete did nothing for a file generated in the current session until the page was reloaded. New files have a numeric ID, the buttons pass it as text, and the lookup required an exact type match. `viewFile`, `downloadFileAsDOCX` and `deleteFile` now compare IDs as text.
- PROD-47: Password reset links signed the user in but never asked for a new password, so the old password stayed the only one. Opening a reset link now shows a Set a New Password dialog that saves through `supabase.auth.updateUser`. Reset emails now return to the page they were requested from (staging or production). The dialog comes back if the page is refreshed before the new password is saved, and an expired or already-used email link now shows a "Link Expired" message instead of nothing.
- PROD-42: Score Breakdown qualification text on Job Analysis results was light gray on a near-white card (about 1.4:1 contrast) and hard to read. Each qualification now sits in its own block with dark text (#475569, 7.25:1), and its credit shows as a colored badge: green 90-100% (exact or close match), amber 60-89% (transferable or related), red 0-59% (missing). Display only; scoring is unchanged.
- PROD-50: The Support links in the landing footer, app footer and Account Settings went nowhere, and Account Settings showed "[email protected]". The addresses had been replaced with Cloudflare email-protection links when the file was downloaded through a Cloudflare-served page. All three are plain `mailto:support@matchmentum.com` links again, and the landing page mock resume shows its sample email as text. The end of index.html had also been cut off since a February upload, ending partway through the app footer's Support link. The footer's copyright line and closing tags are restored.
- PROD-50: The landing page Responsible Use section was labeled "How It Works", the same label as the section above it. It now says Responsible Use.
- PROD-50: The email links in privacy.html (section 5.3) and terms.html (dispute resolution and contact) were Cloudflare email-protection links that went nowhere. All three are now `mailto:support@matchmentum.com`. The privacy.html link had pointed to privacy@matchmentum.com, an inbox that doesn't exist. Both files had also been cut off at the end since their February uploads, ending at "© 2026 MatchMentum. All". The copyright line and closing tags are restored (terms.html from its last complete version, b06d2ee).

### Changed
- Canceled subscribers now become read-only when their subscription ends, matching expired trials.
- Upgrade modal shows "Your Subscription Has Ended" for canceled subscribers instead of the free trial message.
- Disabled primary buttons are dimmed with no hover effect and a not-allowed cursor.

### Backend (`job-search-backend`)
- `stripe-webhook.js`: `checkout.session.completed` and `customer.subscription.updated` now set `trial_expires_at` to null.
- `stripe-webhook.js`: `customer.subscription.deleted` now sets `trial_expires_at` to the cancellation time.
- `claude-proxy.mjs` now passes `temperature` through to Anthropic (defaults to 0).

### Database
- Cleared `trial_expires_at` on Lite subscriptions 483 and 500 (2026-10-10) so both stay active past their original trial dates.
- PROD-19 (2026-10-10): `increment_usage` only updates the signed-in user's own counters. `reset_monthly_usage` and `is_usage_limit_reached` can no longer be called from the browser. Removed the policy that let users update their own subscription row (tier and counters could be changed from the browser). Users can only insert their own free starter row. Removed public read, insert and update access to the legacy `users` table. Set `search_path` on public functions.

---

## [v1.1.0] — 2026-03-28 · Gap Context Modal + Background Context Routing

### Added
- Gap context guided modal: replaces freeform textarea with Claude-generated questions based on gaps identified in the job analysis (capped at 4 questions)
- Questions are specific to the gaps in the user's resume vs. the job description — not generic
- Optional When and Role/context fields per question
- Confirmation screen shows plain-language summary of what will be added to profile before saving
- Pill indicator appears after confirming: "✓ Background Context updated"
- Background Context field added to profile review screen below Certifications — editable, persists to cloud
- Staging environment: matchmentum-staging.netlify.app deployed from staging branch, auto-deploys on push

### Changed
- Gap answers now write to dedicated `profileData.backgroundContext` field (previously appended to `profileData.experience` where they were silently ignored)
- Background context accumulates across modal submissions — does not overwrite
- `confirmProfile()` explicitly includes `backgroundContext` in profile rebuild to prevent silent data loss on save
- Beta tier now displays correctly in sidebar: badge shows "Beta", upgrade link hidden, usage bars show unlimited
- Scheduled release cadence updated from Wednesdays to Saturdays

### Fixed
- Background context now injects into all 4 generation prompts (Chunk 1 summary, Chunk 2 recent experience, Chunk 3 older experience, cover letter) with candidate-confirmed trust signal
- Dead `TIER_LIMITS.trial` reference removed from `getUserSubscription()` — was causing new user onboarding to fail with "Cannot read properties of undefined" error
- Upgrade modal no longer displays "null job analyses" — null limits now render as "Unlimited"
- Beta tier accounts now correctly show unlimited usage in sidebar and account modal

### Database
- All beta tester subscription rows updated: `resumes_limit`, `covers_limit`, `analyses_limit` set to null (unlimited)
- Staging test account (`charisselenee@icloud.com`) added as beta tier for staging testing
- Staging URL (`https://matchmentum-staging.netlify.app`) added to Supabase Auth redirect URL allowlist

---

## [v1.0.0] — 2026-02-16 · Initial Production Launch

### Added
- Core resume analysis flow: upload resume + paste job description → AI-generated match analysis
- Resume generation: tailored resume output from profile + job description
- Cover letter generation with AI-generated content
- Resume Readiness Score with rubric-based evaluation (required quals 80 pts, preferred quals 20 pts, partial credit tiers)
- Score breakdown: per-category feedback (keywords, format, structure, quantification)
- Three-tier subscription model: Free, Lite ($14.99/mo), Pro ($29.99/mo)
- Usage tracking and enforcement: `checkUsageLimit()` → process → `incrementUsage()`
- Stripe integration: checkout sessions, billing portal, webhooks for subscription sync
- Supabase auth: email/password + Google OAuth
- Email verification requirement on signup
- Row-level security on all database tables (user_profiles, user_documents, subscriptions)
- Cloud sync: profile and generated documents persist across devices
- DOCX export for generated resumes and cover letters
- Toast notification system replacing all browser `alert()` dialogs
- Loading states throughout generation flow
- XSS protection via `escapeHtml()` (22+ call sites)
- Analytics framework (stub, pending provider decision)
- Landing page with full marketing sections visible to anonymous visitors
- Auth gate for unauthenticated users with blurred app backdrop
- Terms of Service and Privacy Policy pages (GDPR/CCPA compliant)
- Marketing opt-in checkbox on signup (unchecked by default)
- Terms acceptance timestamp stored on user_profiles

### Architecture
- GitHub Pages (static frontend) + Netlify (serverless functions) split architecture
- Four Netlify function endpoints: `claude-proxy`, `create-checkout-session`, `generate-resume-docx`, `create-portal-session`
- Supabase PostgreSQL with RLS; database trigger creates user_profiles row on new signup

---

## [v1.0.1] — 2026-02-17 · Hotfix: Free Tier Correction

### Changed
- Free tier resume generations: 0 → 1 (1 resume generation included, DOCX export bundled)
- Pricing card updated to reflect 1 resume generation with checkmark
- DOCX export row removed from free tier pricing card (now implied by the 1 generation)
- `actionLabels` updated from "resume generations" → "resume generation" (singular)
- `terms.html` free tier description updated to match

---

## [v1.0.2] — 2026-02-17 · Hotfix: Database Trigger + Backfill

### Fixed
- Added Supabase trigger to auto-create `user_profiles` row on new user signup (previously missing, caused auth edge cases)
- Backfilled `user_profiles` rows for all existing users

---

## Post-Launch Improvements (Feb–Mar 2026)

*The following were shipped iteratively post-launch. Grouped here for reference; future work will follow the bi-weekly release schedule.*

### UI Redesign
- Dashboard redesigned: "Last Session" card surfaces most recent job (company name, Resume Readiness Score, date) with quick-action button
- Generated files display as full-width cards with metadata (filename, score, date) and inline download/delete actions
- Navigation simplified: "View Documents" removed in favor of unified "View History"
- Decorative hero section (rocket graphic, floating circles) removed from logged-in dashboard; replaced with task-focused two-column layout
- Sidebar usage widget added (shows monthly usage vs. limits by tier)

### Scoring
- Score comparison display (before/after between profile score and resume score) removed from generation flow — `reAnalyzeWithResume` function retained in codebase but not called
- Resume Readiness Score established as the primary success metric shown on result
- "ATS score" terminology retired; renamed to "Resume Readiness Score" throughout UI
- Score tooltip and explainer added: Claude-generated rubric methodology, not a direct ATS system readout
- Scoring function updated to evaluate full resume and full job description (no character truncation)

### Cover Letter
- Cover letter generation prompt comprehensively revised
- Guardrails added against AI-detectable patterns: banned opener types (subordinate clauses, first-person declaratives, mirrored JD language), banned phrases list, banned closings, banned greetings, em dash and semicolon restrictions, metrics density rules

### Brand & Copy
- Tagline updated to "Written for the job. Ready for the system." (replaced "Build Career Momentum Fast")
- Page title and meta description updated
- Landing page hero H1 updated to match tagline (replaced "Resumes tailored to every job you want")
- `MatchMentum-Week1-Graphics.html` updated with new tagline

### Tier & Subscription
- `trial` tier removed from `TIER_LIMITS` — confirmed dead code, no users assigned this tier in production
- `beta` tier added to `TIER_LIMITS` with unlimited access matching Pro — beta users excluded from MRR calculations
- `subscriptions_tier_check` constraint updated to include `beta` as a valid tier value
- 4 beta tester accounts migrated from `pro` to `beta` tier (users with no Stripe subscription ID)

---

## Under Consideration — Not Yet Decided

- Stacked wordmark variant: full two-line vs. first-line-only layout for new tagline
- URL fetching via Netlify proxy (deprioritized — major job boards block scraping; company career pages more viable)
- Elite tier feature development: weekly job matching email digest, interview prep, application tracker, skills gap analysis
- Mobile strategy: PWA, hybrid, or native app
- Analytics provider: Google Analytics or Plausible

---

*Maintained by Penelope | matchmentum.com*
