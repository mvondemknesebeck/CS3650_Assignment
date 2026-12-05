## Phase 3 Verification Report

#### Figma Link: https://www.figma.com/proto/cSH0Kbh0Gw1S4hpcczvWBG/Untitled?node-id=0-1&t=2wldHTjDMSgwlb1Q-1

### 1. Summary and Design System

In Phase 1 the testing showed that the old eWeber registration page was cluttered and suffered from a silent timeout bug where searches froze without telling the user what went wrong. In Phase 3 I redesigned the interface into three areas so students always know what is happening:

- Top Header & Status Bar: Shows main navigation and System Connection: Stable / Unstable pill so users can see if the database is working.
- Left Search Sidebar: Groups the filters with a Search button so searches only run when clicked.
- Course Results & Summary Cart: Lists matching classes on top and shows selected classes below with clear Pending or Registered text, plus Submit and Remove buttons.
   
| Element | Color/Font | Where its Used |
| --- | --- | --- |
| Primary Color | #492365 | Top header bar and main buttons. |
| Background | #F8FAFC / #FFFFFF | Search sidebar, course rows, and summary cart. |
| Main Text | #1E293B | Form labels, course titles, and table text (15.28:1 contrast) |
| Success Status | #065F46 text on #ECFDF5 | "System Connection: Stable" pill. |
| Error Status | #991B1B text on #FEF2F2 | "System Connection: Unstable" pill. |
| Typography | Sans-Serif | Clean, readable headings, labels, and button text. |

### 2. WCAG 2.1 Level AA Accessibility Check

I checked my Figma prototype using the A11y - Color Contrast Checker plugin and reviewed my labels,
buttons, and error messages against the WCAG 2.1 AA guidelines. Before testing with users I found and fixed
two contrast issues:

- Sidebar Text Contrast (SC 1.4.3): My first draft used dark text on a dark gray sidebar, which was hard to
read (~1.5:1 contrast). I changed the sidebar background to light gray (#F3F4F6) with dark text (#1E293B),
raising the contrast to 15.28:1 (AAA Pass).

- Button Color Contrast (SC 1.4.3): My light purple buttons (~4.1:1) fell below the 4.5:1 AA
minimum. I darkened the Search, Submit, and Remove buttons to Purple (#492365), raising
contrast to 11.4:1 (AAA Pass).

| WCAG Guideline | What It Checks | How My Design Passes | Result |
| --- | --- | --- | --- |
| SC 1.4.3 Contrast | Text and buttons have at least 4.5:1 contrast | Verified in Figma plugin. | Pass |
| SC 1.4.1 Use of Color | Status is not shown by color alone | Badges include clear words. | Pass |
| SC 2.4.6 Labels | All inputs and sections have clear labels | Every search box and table column has a visible title. | Pass |
| SC 3.3.1 Error Help | Errors explain what happened and how to fix it | Error popup explains the timeout and gives a "Retry Connection" button. | Pass |

