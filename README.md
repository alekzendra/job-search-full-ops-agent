# Job Search Full-Ops Agent

**An AI assistant that finds relevant jobs across Europe, scores how well each one fits, and writes a truthful one-page
CV for every good match.** I designed it as a project manager, tested it on my own job search, then rebuilt it so anyone
can use it.

## The problem

A careful job search is repetitive: the same sites, long job descriptions, a rewritten CV for each role. AI can write a
CV in seconds, but it also tends to exaggerate. I wanted the speed without the exaggeration.

## How it works

1. **Learns your experience** from your CV and asks only about what is missing.
2. **Searches** LinkedIn, 30+ job boards and company career pages.
3. **Filters out** duplicates and jobs with the wrong location, language or salary.
4. **Scores** each remaining job from 0 to 100 and explains why.
5. **Writes a CV** for each good match, using only facts from your profile.
6. **Checks the CV** and blocks it if it finds an unsupported number or a banned claim.
7. **Reports back** with a tracking sheet and an email summary.

It never applies for you. A person reads every CV and decides what to send.

## Before and after

| | Before (by hand) | After (with the skill) |
|---|---|---|
| Finding jobs | 10+ hours a week on job sites | Runs on a schedule, sends one summary |
| One tailored CV | 1–1.5 hours | 5–10 minutes to review |

**Sample results from my own job search:**

| Job posts checked | Scored in detail | CVs prepared | CVs I sent | First interviews |
|:---:|:---:|:---:|:---:|:---:|
| about 2,900 | about 750 | 75 | 57 | **4** |

One of the four went on to a second interview. I chose not to send the other 18 CVs, or the job had already closed.

<sub>Times are my own estimates. Counts come from the run logs and tracking sheet of my personal version.</sub>

## Where the AI gets it wrong

### It turned a true number into a false claim

- **What happened:** my notes said I had managed *advertising* budgets of a certain size. The AI wrote that I had owned
  *project* budgets of that size.
- **How I noticed:** I read the finished CV and knew that figure belonged to ad campaigns.
- **What I changed:** I removed every CV with that line and banned the claim. Checking numbers was not enough, because
  the number was correct. The skill now also keeps a list of things it must never say about you.

### It rejected jobs that were a good fit

- **What happened:** the AI dropped some remote jobs because it read them as office-based.
- **How I noticed:** I compared its results with a separate list of openings and asked why some were missing. Many had
  never been found, and at least one had been wrongly rejected. A later check turned up 12 more.
- **What I changed:** I widened the search. The skill now judges "remote or office" from the full job description, and
  records a reason for every rejection so mistakes can be traced.

## How to use it

You need [Claude Code](https://claude.com/claude-code) with a paid Claude plan. Guided setup takes 20–40 minutes. After
that, say **"run my job search"** or let it run on a schedule. → [Setup and technical guide](docs/SETUP.md)

## Privacy

There are no real CVs, recruiters or interview details here, and the example person is fictional. A built-in check looks
for personal details before anything is published.

---

Built by Oleksandra Androsiuk, project manager, with Claude Code. [MIT License](LICENSE)
