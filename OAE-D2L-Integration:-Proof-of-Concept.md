Some quick notes on a proof-of-concept integration between the [Open Academic Environment](http://www.oaeproject.org) (OAE) and [Desire2Learn](http://www.desire2learn.com) (D2L). The focus of this effort is assessment of student assignments. This post considers the implications for OAE.

### System Roles

* Students use OAE to manage their activities related to assessment of their work.
* Instructors use D2L to manage their activities relating to assessment of student work.

### Typical Scenario

1. (Optional) As OAE user, student receives a notification of impending assignment due date.
2. Student designates any OAE content (owned by the student) as work to be submitted for assessment. Student identifies the specific class and assignment for the work.
3. A copy of the content is transferred to D2L for assessment by the instructor.
4. Student receives confirmation that content was successfully transmitted to D2L. The content's revision history includes an indication of the submission (along with date and time).
5. (Optional) Student checks the "assessment status" of the content to see whether or not it has been evaluated.
6. (Optional) Student and instructor engage in discussion related to content/assessment. Only student is able to view this discussion in OAE (regardless of the public/private profile of the content). Student receives notification of new discussion comments from instructor.
7. Instructor provides evaluation (e.g. grade) for assignment, which student views on OAE (e.g. as part of content/assessment discussion). Student receives notification of evaluation.
8. (Optional) Discussion may continue after evaluation.
9. (Optional) Student may submit revised work.
10. (Optional) Instructor may revise evaluation.

### Potential Complications

* Student may re-submit the same content for the same assignment. In this case the content's revision history should reflect multiple submissions.
* Student may submit new content for the same assignment. In this case the assessment status for the original content should indicate that new content was submitted for the assignment.
* Student may re-submit the same content for a different assignment. In this case the same content may have multiple evaluations.

### Questions

* How (if at all) will the system handle discussions related to an assignment before any content is submitted for assessment?
* What (if any) are the policies on submission? (e.g. no re-submissions, no submissions past due date, ...) Are they fixed or do they vary by assignment? How are they enforced? (e.g. by the D2L API) Are those policies exposed prior to a submission attempt? (e.g. by the D2L API)
* Does the D2L API provide a name (and thumbnail) for instructors?
* Does D2L support the concept of revoking a submission?

### Initial Design Mockups

The following mockups present some quick (and very rough) design ideas for the interaction. The two subsections represent two different extremes -- one that treats assessments as a separate and distinct part of the OAE environment and another that more tightly integrates assessments into the overall OAE. Initial implementation may, of course, combine aspects from both approaches.

#### Option 1: Make assessment a prominent part of the interface

If assessment is very important to the users, it may warrant it's own clip, as in the following:

![](http://f.cl.ly/items/0k0f3p133W0f2V380J3P/collapsed.png)

Alternatives:

* Move Assessment clip to right side

The assessment actions would be to submit (or resubmit), discuss, or check status, as in

![](http://f.cl.ly/items/022E0d1x343U3m3K320y/expanded.png)

Discussions related to the assessment could be presented in a modal dialog (similar to way OAE presents content revisions today).

![](http://f.cl.ly/items/3w1s1u0S1A232r430920/modal.png)

#### Option 2: Integrate assessment within the existing interface

Another approach is to integrate assessments within the existing OAE interface. The content subtitle can indicate assessment status, and the Share clip can be expanded to include submission.

![](http://f.cl.ly/items/1j09230W3R0i0J060c11/noclip.png)

When expanded, the Share clip offers the traditional sharing functionality as well as submission.

![](http://f.cl.ly/items/1X340L2S3M400Q38100p/shareclip.png)

Alternatives:

* The Share clip might be renamed, e.g. "Share/Submit" or "Actions", as in the following

![](http://f.cl.ly/items/0j202T3y2H1D470A1Q45/actions.png)

In this approach, any discussion related to the assignment appears as a normal (private) OAE discussion.