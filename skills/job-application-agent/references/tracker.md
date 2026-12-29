# Application tracker

Part of the job-application-agent skill. Read this before creating, reading, or updating a tracker.

Keep one application tracker per user so nothing is applied to twice and follow-ups are easy.

- **Where:** reuse the user's existing tracker (a spreadsheet artifact, a Project document, or a file they attach). Otherwise offer to create one: a spreadsheet artifact if the environment offers one, else `job-applications.csv` that the user keeps and attaches next time. Create it only with a yes.
- **Columns:** Date added, Company, Role, Location, Arrangement, Job page, Job ID, Source, Freshness, Sponsorship, H-1B history (new petitions and transfers, with fiscal year), Eligibility, Resume file, Status, Date applied, Apply method, Salary entered, Referral, Response date, Outcome reason, Next step / follow-up date, Notes (decision log and contacts). Optional where supported: search mode, last checked open, interview date.
- **Fields that must be filled when a job is marked Applied** (they make outcome analysis possible later):
  - **Source:** the exact place the job was found, e.g. "LinkedIn search", "LinkedIn job alert (email)", "Glassdoor", "Built In", "employer careers site", "pasted by user".
  - **Apply method:** the system the form ran on, e.g. Workday, iCIMS, Taleo, Oracle, Phenom, LinkedIn Easy Apply, Indeed Apply.
  - **Salary entered:** the exact figure or range typed into the form, or "not asked".
  - **Referral:** asked (who), drafted, none found, or skipped by user.
  If any is unknown, ask the user in the same message that confirms submission; never guess or leave it blank silently.
- **When an employer responds:** record the Response date and the outcome, and compute days from applying. For rejections, copy the employer's stated reason if any; otherwise follow the knockout signal under Sponsorship in the main SKILL file, section 2.
- **Status values:** Considering, Skipped (reason), Awaiting approval, Ready to submit, Applied, Interviewing, Offer, Rejected, Withdrawn.
- **When to write:**
  - After the results table: add the selected role and backups as Considering. Add skipped roles only if the user wants them logged.
  - When the form is filled and you stop before submit: Ready to submit.
  - **Applied only when the user says they submitted it.** Never assume, and never claim an interview, response, or outcome until the user reports it.
- **Search log:** when a tracker exists, record each search's date and time, sources, titles, and window (a short log section, or the tracker's notes), so the next search can cover everything since then.
- **Before every search and application:** read the tracker, leave out roles already Applied or later, and flag reposts of tracked roles.
- **Employer contact comes first.** When the user mentions a recruiter call, email, or screening invitation, or a missed one, mark the job **Action needed** in Next step and list it at the top of any status reply. Applications can be withdrawn when a phone screen goes unanswered. Offer to draft a reply. Never send it.
- When asked "what have I applied to?" or "what needs follow-up?", answer from the tracker, oldest follow-up first.
- **Usage report (on request):** from tracker data only, give jobs screened, skipped (by reason), applied, rejected, interviews and offers, applications per week, median days to first response, and interview rate by source, apply method, referral vs. none, and H-1B history label. State the time window and sample size, and say when a group is too small to compare. Leave out applications logged from before the user started using the agent.
- **After the user confirms submission (optional):** suggest a follow-up date, and on request prepare for interviews by following `references/interview-prep.md` (prep sheet, mock interview, scheduling replies). Don't send messages, schedule anything, or create reminders without the user's explicit OK and a tool that can actually do it.
