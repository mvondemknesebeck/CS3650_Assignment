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
read (~1.5:1 contrast). So I changed the sidebar background to light gray (#F3F4F6) with dark text (#1E293B),
and raising the contrast to 15.28:1 (AAA Pass).

- Button Color Contrast (SC 1.4.3): My light purple buttons (~4.1:1) fell below the 4.5:1 AA
minimum. I darkened the Search, Submit, and Remove buttons to Purple (#492365), raising
contrast to 11.4:1 (AAA Pass).

| WCAG Guideline | What It Checks | How My Design Passes | Result |
| --- | --- | --- | --- |
| SC 1.4.3 Contrast | Text and buttons have at least 4.5:1 contrast | Verified in Figma plugin. | Pass |
| SC 1.4.1 Use of Color | Status is not shown by color alone | Badges include clear words. | Pass |
| SC 2.4.6 Labels | All inputs and sections have clear labels | Every search box and table column has a visible title. | Pass |
| SC 3.3.1 Error Help | Errors explain what happened and how to fix it | Error popup explains the timeout and gives a "Retry Connection" button. | Pass |

### 3. Usability Testing Results

I tested the Figma prototype with 3 participants. Each person completed two tasks while thinking
out loud, then filled out the 10 - question SUS survey:
- Task 1: Register for a Class: Search for CS 14XX for Spring 2027, add it to the summary cart, and click
Submit.
- Task 2: Recover from Connection Error: Respond to the Connection Interrupted popup, click Retry
Connection, and finish registering.

| Participant | Task 1 Time | Task 1 Done? | Task 2 Time | Task 2 Done? | Mistakes / Misclicks | SUS Score |
| --- | --- | --- | --- | --- | --- | --- |
| Participant 1 | 10s | Yes | 13s | Yes | 0 | 85.0 |
| Participant 2 | 13s | Yes | 17s | Yes | 2 | 67.5 |
| Participant 3 | 11s | Yes | 15s | Yes | 0 | 77.5 |
| Average / Total | 11.33s | 100% (3/3) | 15.00s | 100% (3/3) | 0.67 avg | 76.67 |

Comparison to Phase 1 and User Feedback

- Better Completion and Speed: In Phase 1 there was 1 out of 3 users who got stuck on a silent search timeout and had to
refresh the page. In Phase 3 all 3 users finished both tasks in an average of 11.33 seconds for Task 1 and 15.00 seconds for Task 2.
- SUS Score: The prototype scored an average of 76.67 out of 100, which is above the standard average score of 68.
- What Worked Well: Participant 1 said the purple buttons acted as a helpful guide for where to click next and Participant 3 said the layout was clean and easy to use.
- What Confused Users: Participant 2 clicked the "X" in the corner of the error popup twice before clicking "Retry Connection." And participant 3 recovered fine, but mentioned they were not sure why the connection error happened.

### 4. Post Mortem

1. In Phase 1 the users got stuck when the search timed out without warning. Adding the top System Connection: Stable / Unstable bar and the Connection Interrupted popup fixed that issue which helped push the average SUS score to 76.67. Participant 1 also pointed out that the Purple buttons acted as a clear guide for what to click next, making the steps feel straightforward and easy instead of cluttered.

2. When moving from black and white wireframes to colored screens I ran into contrast issues on the left search sidebar and buttons. Dark text on the sidebar scored ~1.5:1, and the lighter purple buttons scored ~4.1:1, meaning they both failed the WCAG 2.1 AA test. I fixed this by changing the side bar background to light gray with dark text and darkening the buttons to a darker purple.
