# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [0.4.3] - 2026-12-29

- Leaner main skill file: about a third shorter, with no features removed. Detail that was repeated in the reference files now lives only there (sponsorship ranking and the knockout signal moved into the search guide), so every chat loads less text.

## [0.4.2] - 2026-12-29

- The independent resume check now reviews every draft as a recruiter who fills that exact role in that field (a new ROLE input), flagging field-specific red flags such as credential wording, titles that don't map to the field, and missing must-have terms the evidence supports. Every flagged issue is still fixed before the user sees the draft.

## [0.4.1] - 2026-12-28

- Merged the owner's own edits: the referral step runs by default before each application (skippable); a new **Awaiting approval** status and a "Waiting on you" list at the start of each session and digest; richer tracker fields (apply method, salary entered, referral, response date and days to respond); an on-request usage report; H-1B history ranked by the kind of filing the user needs; and a knockout signal for rejections within about 48 hours of a sponsorship question.
- Recruiter skim: the independent checker now also flags long or keyword-stuffed headlines, explanatory notes under job titles, and promotions shown as notes. Resume standards add a short-headline rule and show promotions as stacked titles with their own dates, with earlier duties in a dated bullet.

## [0.4.0] - 2026-12-28

- Proactive agent apps (for example Claude Duet): the agent uses the app's own check-ins instead of a scheduled digest, puts recruiter replies and interview invitations first, stays quiet when nothing is new, keeps check-ins light on plan limits, and never asks for standing permission to submit applications or send messages.

## [0.3.3] - 2026-12-15

- Directory policy: removed the remaining setup steps from the README; it now points to the plugin directory and the GitHub releases.

## [0.3.2] - 2026-12-15

- Directory policy: the README describes how to get the plugin in words, with no install commands. Skill files refer to each other by path (`references/search.md`) so file names don't read as web domains, and a bare domain was removed.

## [0.3.1] - 2026-12-13

- Directory policy: the skill's files now say "job page" instead of "link" or URL, and "save" instead of "download". The README no longer names the manifest files or developer commands, and .gitignore drops editor-settings and profile lines the automatic check flagged. Behavior is unchanged.

## [0.3.0] - 2026-12-01

- Interview prep (`references/interview-prep.md`): a one-page prep sheet with likely questions, resume probes and a STAR story bank built only from the resume; a mock interview mode that asks one question at a time and gives feedback on structure, length, results and overclaiming; voice-friendly practice; calendar-aware reply drafts for interview scheduling and thank-you notes (never sent without OK).
- Cover letters: short and truthful, written only when a form requires one or the user asks.
- Role suggestions: optional 2-3 sentence career story for LinkedIn and "tell me about yourself".
- Directory policy: removed web addresses, bare domains and URL templates from the skill's files (job pages are now described in words), dropped the secrets and local-settings lines from .gitignore, and reworded a few terms the automatic check flags.

## [0.2.2] - 2026-11-13

### Changed
- Removed the release build script from the repository. The plugin directory accepts scripts only from Verified organizations, and the plugin never used it. Release ZIPs are still attached to each GitHub release.

## [0.2.1] - 2026-11-11

### Changed
- Sponsorship screening for H-1B transfers: wording that clearly rules out every kind of sponsorship is still skipped, but vague "unable to sponsor" postings are now labeled *Ask first* instead of being skipped, ranked lower, and lifted when the employer has steady H-1B transfer filings or is likely cap-exempt. The agent reminds the user that forms still need a truthful "Yes" to sponsorship and suggests confirming through a referral or recruiter first. Test scenarios 22 and 23 added.
- Gap alerts on every job: whenever a job shown to the user asks for a skill, tool, or self-registered exam the user could pick up on their own, the agent flags it right with that job (required or preferred, effort and cost, a first step and a way to show it), and keeps gaps only an employer or time can close separate. The full Career Intelligence Report stays on request. Test scenario 21 added.
- Every tailored resume is built from the master resume plus a running list of confirmed facts, never by editing a previous tailored version, so one job's keywords and certificates don't accumulate across applications. Test scenario 20 added.

## [0.2.0] - 2026-11-04

### Added
- Independent resume check: after tailoring, a fresh helper agent that sees only the master resume, the user's confirmed answers, the posting, and the draft flags unsupported skills, invented numbers, inflated scope, and fact mismatches before the user sees the draft. Falls back to a line-by-line self-check where helper agents aren't available.
- Parallel lookups in Deep mode: employer career sites, connector searches, and H-1B history and news checks run in parallel helper agents, while the lead agent keeps all browser work, user interaction, and approvals. Falls back to sequential lookups elsewhere.
- Hidden-employer check: recruiter posts for unnamed clients are flagged when their details point to the user's current or former employer or an excluded company.
- Ghost-job and stale-posting detection: each shortlisted posting is labeled Likely active, Check before applying, or Likely stale from signals already on the page (age, reposts, evergreen wording, closed on the employer's site), with a layoffs or hiring-freeze check for the top pick only.
- Daily digest: with the user's OK, a scheduled task checks every morning for jobs posted since the last search and lists only new strong matches. It never tailors, applies, or contacts anyone.
- `resume-checker` plugin agent: a lightweight checker with one read-only tool and a fast model, used for the truth check when available.
- Job-alert emails as a source when a mail connector is connected; daily digests use them when no browser is available.
- Vendor-side titles (implementation, solutions and consultant roles) in the search plan for platform specialists.
- Degree-risk flag: for H-1B users, postings whose minimum is below a bachelor's degree are flagged and ranked lower. Internal roles at the current employer are labeled Internal move.
- Form filling: education and certifications are checked first after resume autofill, and a progress note on long forms lets an interrupted application resume.
- Tracker: employer calls and emails are marked Action needed and listed first.
- Resume writing: the XYZ accomplishment formula by name, bullets ordered by impact and grouped under subheads, outcome-based summaries without copied bullets, functional headlines with official titles kept exact, interview-defensible skills only, no repeated facts or verbs, and a one-time ask for supporting material (reviews, project write-ups) to find real numbers. Missing numbers are asked for or marked `[FILL IN]`, never invented.
- Two-lens review before the draft is shown: an ATS parser check (keywords present and missing, formatting) and a hiring-manager skim (what gets skipped, yes, maybe or no pile). No ATS scores are quoted.
- `tests/scenarios.md`: 19 hand-run test scenarios drawn from real use (not part of the package).
- Includes everything from the unreleased 0.1.2 below.

### Changed
- Lower token use: the truth check defaults to the lightweight plugin agent or a self-check (a full general-purpose helper only on request); pages are read selectively (result lists and job descriptions only); 3 postings are read in full by default instead of 3-5.

## [0.1.2] - Not released separately (folded into 0.2.0)

### Added
- H-1B sponsorship history: when the user needs sponsorship or a transfer, the agent looks up each shortlisted employer's past H-1B filings (U.S. Department of Labor LCA data, via sites such as Ellis or MyVisaJobs), labels it Frequent sponsor, Occasional sponsor, No filings found, or Unknown employer with counts and source, and uses it to rank eligible postings. A posting's own "no sponsorship" statement still decides.
- Current-restrictions check: for likely sponsors in tech, IT services, or consulting, a quick news search flags PERM or H-1B suspensions and federal investigations, with date and source.

### Changed
- Sponsorship checks run only for US jobs when the user needs a new H-1B or transfer, so users in other countries or without sponsorship needs spend no extra time or tokens. The work-authorization question adapts to the country being searched.

## [0.1.1] - 2026-10-28

### Added
- Role suggestions: when a user isn't sure what to target, the agent suggests 3-5 role families grounded in their resume, each rated Direct fit, Short step, or Stretch, with evidence, search titles, the biggest gap, and an optional demand check.
- Postings the user brings: pasted job links go through the same eligibility, tailoring, and approval steps, with a note on why the search missed them.
- Search log in the tracker, so repeat searches cover everything since the last one.
- README: recommended connectors (Indeed, Dice) and an explanation of the `privacyPolicyUrl` / `supportUrl` warning.

### Changed
- Skill split into a lean core (workflow, approval pauses, truth and safety rules) and reference files loaded only when needed, cutting what loads on every use from about 6,700 to about 2,600 words. No change in behavior.
- The agent works as an expert in the user's field (titles, platforms, certifications, what hiring managers look for) when searching, judging fit, and tailoring.
- Resume standards: accomplishment-formula bullets with real metrics, a three-sentence summary, exact certification names and status, a filler-word list to cut, and ATS-friendly formatting.
- More sources: ZipRecruiter joins the core boards; employer career sites now include the main employers in the user's field and area (for example health systems); specialist boards are chosen per user (Dice, Built In, Wellfound for tech; We Work Remotely, Remotive, Remote.co, FlexJobs for remote; industry and government boards).
- Broader search: a search plan with a full title family (5-10 titles in Balanced, for example Epic analyst, EHR analyst, clinical applications analyst), platform keywords searched on their own (for example Epic, Guidewire, Salesforce), at least 2 results pages per search, a separate remote search, and no seniority filter unless asked.
- Matching judges the job's responsibilities, skills, and platforms rather than its title; well-fitting titles found in results are added to the search plan.
- Posting window: past 7 days on the first search (widening to 14 or 30 days when there are fewer than 5 strong matches), then everything since the last search. Replaces the fixed 48-hour default.
- Shortlist of up to about 15 matches, all shown with links; the top 3-5 read in full. Removed the 5-minute search target.
- Skill description now leads with must-haves rather than visas, and mentions role suggestions.

## [0.1.0] - 2026-10-19

First release as a Claude plugin, packaging the job-application-agent skill as RoleHarbor.

### Added
- Plugin manifest and a one-plugin marketplace so the repository can be installed directly from GitHub.
- Build script that produces the plugin ZIP and the standalone skill ZIP from the same source files.
- README, privacy notes, and changelog.

### Skill capabilities in this release
- Profile onboarding with only resume and target roles required; skippable questions state their defaults.
- Fast / Balanced / Deep search across LinkedIn, Indeed, Glassdoor, connected job-board connectors, and company career / ATS pages, with a coverage line.
- 48-hour posting window with automatic widening to 7 and 14 days.
- Work-authorization screening (Sponsors / Transfer only / No sponsorship / Not stated) with the employer's own wording.
- Hard eligibility gate, explained fit ranking, honest gap analysis, and ATS keyword analysis.
- Truthful resume tailoring with a consistency check and a mandatory approval pause.
- Approval-gated form filling that stops before Submit, with batched screening questions and an optional answer bank.
- Optional application tracker, referral suggestions, follow-up and interview prep, and Career Intelligence Report.
