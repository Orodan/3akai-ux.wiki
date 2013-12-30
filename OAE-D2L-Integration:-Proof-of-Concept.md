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

> Note: Alternative approaches can be see in earlier revisions of this document

The design approach below tries to leverage the existing OAE environment and components by integrating D2L seamlessly within the OAE experience. To submit content for assessment, the student uses the existing Share functionality and shares the content with an entity representing the D2L course.

![](http://f.cl.ly/items/260u3f1m0x2u190g002y/share2.png)

If the student selects a D2L entity as the share target, she is given a choice of assignments. The student could leave this selection blank to submit the content outside of the context of any assignment.

![](http://f.cl.ly/items/1S3y1C3l1b0a1j362R1d/share3.png)

Once content has been associated with a D2L assignment, the content's sub-title (normally its type) indicates the status of the assessment.

![](http://f.cl.ly/items/1x0D2U1U2b1B3B0C1h03/share4.png)

Expanding the main content clip exposes an additional "Discuss" option. Initially the option could be limited to content that has been submitted for assessment.

![](http://f.cl.ly/items/3O2V313r2F2g2J2i1p15/expanded2.png)

Clicking on the "Discuss" button could display a distinct modal dialog box for discussion related to the assignment. That dialog could incorporate interface elements of particular relevance to an assessment. (For example, it could show the status and, if available, result of the assessment in a prominent location.)

![](http://f.cl.ly/items/0t0E02163D3b3S3L1H3C/modal2.png)

Alternatively, assessment-related discussions could be presented as normal OAE discussions. These discussions are private; only the student (via OAE) and instructor(s) (via D2L) participate and view.

![](http://f.cl.ly/items/460B0D1l0x3D2W1G0A1x/share5.png)