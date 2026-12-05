# Ryan Borths — Portfolio

Personal portfolio site for Ryan Borths, Head of Talent Acquisition and recruiting
operating-system builder.

Static site, deployed on Vercel.

## Structure

```
index.html                              Homepage (single page, section anchors)
styles.css                              Shared design system — tokens + all components
case-studies/marketsync-ta/index.html   Case study: MarketSync TA
case-studies/optimal-care-recruiting-operations/  Recruiting operating-model case study
case-studies/optimal-care-employee-referrals/     Employee referral program case study
case-studies/optimal-care-clinical-hiring/        Clinical hiring performance case study
case-studies/optimal-care-workforce-decisions/    Workforce decision-support case study
case-studies/recruiting-capacity-decision-workflow/
                                        Case study: governed n8n capacity workflow
recruiting-control-room/                Recruiting Control Room case study and demo
workforce-demand-capacity-lab/          Interactive workforce capacity planning lab
walkthroughs/<app>/                     Narrated app walkthroughs and transcripts
WALKTHROUGH-GUIDE.md                    Practical talking points and demo sequence
media/walkthroughs/<app>/<timeline>/    Approved video, captions, poster, and muted preview
scripts/generate-walkthrough-media.py   Refresh media only from final-approved studio exports
vercel.json                             cleanUrls so /case-studies/marketsync-ta resolves
sitemap.xml, robots.txt                 Add every new page to sitemap.xml
```

Portfolio and case-study styling lives in the root `styles.css` and is shared by those pages. The standalone Workforce Demand & Capacity Lab keeps its own scoped `styles.css` and application assets inside its route folder. Add a new case study
by creating `case-studies/<slug>/index.html`, linking `/styles.css`, and reusing the
existing component classes (`.cs-hero`, `.decisions`, `.tools-grid`, `.boundaries`,
`.stack-rows`). Page-specific CSS goes at the bottom of `styles.css`, not inline.

Asset paths on case study pages must be absolute (`/brand-mark.png`), and homepage
anchors must be prefixed (`/#portfolio`). Within the homepage itself use bare
anchors (`#portfolio`) so smooth scroll and the active-section highlight still work.
Standalone tools deployed below a clean URL must use route-prefixed absolute asset
and internal links (for example, `/workforce-demand-capacity-lab/styles.css`) so
removing the trailing slash cannot redirect requests to the site root.

To refresh walkthrough media, run `python3 scripts/generate-walkthrough-media.py`
from the portfolio repository while `/Users/ryanborths/my-video2` is available,
or pass its location with `--studio`. The script selects only exports whose final
approval hash matches both the studio review record and current video timeline.
It copies the approved clean master and poster, converts SRT captions to WebVTT,
and builds silent hover clips from three reviewed scenes. Walkthrough routes are
static HTML; update the generator's `SPECS` before adding or renaming an app.

Feature a case study from the Practical AI section with `<a class="tool featured">`.
If visitors might look for it in the wrong section, add a `.bridge` callout there —
a compact one-line cross-link, never a second copy of the full card.

The nav row fits seven links, the logo and the CTA only at >=1000px; below that it
hides. Adding an eighth link means shortening labels or rethinking the row.

The homepage and case-study pages carry JSON-LD in `<head>`. The homepage defines
the canonical `Person` node (`https://www.ryanborths.com/#ryan`); case studies
reference it by `@id` rather than redefining it, so bio details are edited in one
place. Standalone interactive tools use route-specific canonical and social metadata.
