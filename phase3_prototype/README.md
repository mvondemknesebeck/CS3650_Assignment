## Phase 3 Verification Report

#### Figma Link: https://www.figma.com/proto/cSH0Kbh0Gw1S4hpcczvWBG/Untitled?node-id=0-1&t=2wldHTjDMSgwlb1Q-1

### 1. Summary and Design System

In Phase 1 the testing showed that the old eWeber registration page was cluttered and suffered from a silent timeout bug where searches froze without telling the user what went wrong on the page. In Phase 3 I redesigned the interface into three areas so students always know what is happening and won't run into the same issue:

- Top Header and Status Bar: It shows the main navigation and System Connection: Stable / Unstable pill so users can see if the database is working with green for stable and red for unstable.

- Left Search Sidebar: Groups the filters with a Search button so searches only run when clicked instea of automatic.
- Course Results and summary Cart: It lists matching classes on top and shows the selected classes below with a Pending or Registered text next to it, and Submit and Remove buttons under.
   
| Element | Color / Font | Where it is Used |
| --- | --- | --- |
| Primary Color | #492365 | Top header bar and main buttons. |
| Background | #F8FAFC / #FFFFFF | Search sidebar, course rows, and summary cart. |
| Main Text | #1E293B | Form labels, course titles, and table text |
| Success Status | #065F46 text on #ECFDF5 | "System Connection: Stable" pill. |
| Error Status | #991B1B text on #FEF2F2 | "System Connection: Unstable" pill. |
| Typography | Sans Serif | Clean and readable headings, labels, and button text. |

### 2. WCAG 2.1 Level AA Accessibility Check

I checked my Figma prototype using the A11y - Color Contrast Checker plugin inside of figma and reviewed my labels, buttons, and error messages with the WCAG 2.1 AA guidelines. Before testing it with users I found and fixed two contrast issues in the page:

- Sidebar Text Contrast: My first draft used dark text on a dark gray sidebar which was hard to
read for the users because it blended together a bit. So I changed the sidebar background to light gray with dark text and raising the contrast.

- Button Color contrast: My lighter purple buttons were below the 4.5:1 AA
minimum. So I darkened the Search, Submit, and Remove buttons to Purple and that raised
the contrast also.

| WCAG Guideline | What It Checks | How My Design Passes | Result |
| --- | --- | --- | --- |
| SC 1.4.3 Contrast | Text and buttons have at least 4.5:1 contrast | Verified in Figma plugin. | Pass |
| SC 1.4.1 Use of Color | Status is not shown just by the color | Badges include clear words | Pass |
| SC 2.4.6 Labels | All the inputs and sections have clear labels | Every search box and table column has a visible title with it | Pass |
| SC 3.3.1 Error Help | Errors explain what happened and how to fix it | Error popup explains the timeout and gives a "Retry Connection" button to the user | Pass |

### 3. Usability Testing Results

I tested the Figma prototype with 3 participants. Each person completed two tasks while thinking
out loud and then filled out the 10 -question SUS survey:

- Task 1: Register for a Class: Search for CS 14XX and for Spring 2027, then add it to the summary cart, and click submit button.
- Task 2: Recover from Connection Error: Respond to the connection interrupted popup/error, click retry connection button, and finish registering for the class.

| Participant | Task 1 Time | Task 1 Done? | Task 2 Time | Task 2 Done? | Mistakes / Misclicks | SUS Score |
| --- | --- | --- | --- | --- | --- | --- |
| Participant 1 | 10s | Yes | 13s | Yes | 0 | 85.0 |
| Participant 2 | 13s | Yes | 17s | Yes | 2 | 67.5 |
| Participant 3 | 11s | Yes | 15s | Yes | 0 | 77.5 |
| Average / Total | 11.33s | 100% | 15.00s | 100% | 0.67 avg | 76.67 |

Comparison to Phase 1 and User Feedback

In Phase 1 there was 1 out of 3 users who got stuck on a silent search timeout and had to
refresh the page to fix the problem. In Phase 3 all 3 users finished both tasks in an average of 11.33 seconds for Task 1 and 15.00 seconds for Task 2. The prototype scored an average of 76.67 out of 100 which is above the average score of 68. Participant 1 said the purple buttons acted as a helpful guide for where to click next and Participant 3 said the layout was clean and easy to use. Participant 2 clicked the "X" in the corner of the error popup twice before clicking "Retry Connection." And participant 3 recovered fine but mentioned they were not sure why the connection error happened during the test.

### 4. Post Mortem

1. In phase 1 the users got stuck when the search timed out without a warning. Adding the pill at the top that let them know if the system connection was stable or unstable and the connection interrupted popup fixed that issue which helped push the average SUS score to 76.67. Participant 1 also pointed out that the purple buttons acted as a clear guide for what to click next which made  the steps feel straightforward and easy instead of cluttered or hard to find.

2. When moving from black and white wireframes to the colored screens I ran into contrast issues on the left search sidebar and buttons. Dark text on the sidebar and the lighter purple buttons scored low, meaning they both failed the WCAG 2.1 AA test. I fixed this by changing the side bar background to light gray with dark text instead and darkening the buttons to a darker purple also.
