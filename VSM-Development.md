Virtual Storage Manager (VSM) Quality
Significant work has been put into testing VSM for functionality and stability, and we have a process to ensure we maintain this, so that many sites worldwide can rely on VSM to create and manage Ceph clusters

The processes described below ensure that careful attention is paid prior to proposed changes being landed, whether the engineer works for Intel or some other contributing organization.

Bugfix Patch Landing Checklist
1.	 A VSM JIRA ticket has been opened to track the issue
2.	Test and commit your patch locally in your own environment
3.	Your patch should follow these requirements for patch submission:
a.	The Commit Comments are well formatted and useful
b.	Verify patch follows VSM Coding Guidelines (at least "git show | contrib/scripts/checkpatch.pl -" passes)
c.	A regression test has been created that fails without the patch and passes with the patch
d.	The patch has the appropriate signed off by line
4.	The patch has been uploaded to Gerrit << need to decide if we will use Gerrit or a similar tool >>
5.	Request a patch inspection approval from a developer on the Gerrit change
6.	Record the Gerrit change URL in the Jira ticket
7.	Additional test results as appropriate for the patch being landed (interoperability, performance, etc) should be attached to the Jira ticket.
8.	Add Gerrit Gatekeeper as inspector on the patch to notify him/her that the patch is ready to be merged
9.	The branch gatekeeper will review the patch, confirm the test results, and submit it when everything goes well
10.	If the submission failed due to patch conflict(s), the gatekeeper will ask you to rebase your patch with the target branch and repeat above steps.
11.	If your patch is needed for other branch(es), please repeat above steps against corresponding branch(es).


Landing a Feature to a Feature Release

First Steps
Before starting to think about the logistics associated with developing your feature it is imperative to share your plans with the VSM community before you start work.

You should check the community development wiki to see if anyone is already working on something similar. If someone is then add yourself as a watcher to the JIRA ticket and offer to collaborate.

If you are unable to find a match, then open a new JIRA ticket outlining your plans, including the intended purpose of the development and any initial thoughts on design. Then, mail the vsm-discuss mailing list to draw attention to the ticket. This will alert Intel and other community members of your intentions and may well result in potential collaborators stepping forward.

If you choose not to do this you may find that you are either duplicating work with someone else, or that your code needs to be reworked to accommodate other changes occurring in the same part of VSM code.

While features will not be scheduled for landing into a release until they are already close to completion, it is still important that the features themselves be discussed before or during early development. This allows developers to take into account other changes that are being worked on, to avoid conflicts in network protocol changes, code restructuring, and to ensure interoperability between releases.

It is also strongly suggested that you gain experience in the VSM landing process by fixing one or more bugs for a maintenance release before attempting to tackle writing a VSM feature. Feel free to ask for suggestions on the hpdd-discuss mailing list for a suitable bug to get started with.

Feature Landing Checklist
1.	High level design has been reviewed and signed off by a senior VSM Intel engineer
2.	Your Test plan has been reviewed and signed off by a senior VSM Intel engineer. The test plan should include performance testing, interoperability, and any feature-specific tests that may fall outside normal testing.
3.	Results from executing the test plan uploaded to <<need to decide where>>
4.	Proposed revisions to the manual have been provided
5.	The criteria from the Patch Landing Checklist (above) are met

Seeking Guidance
Please alert the Intel team via the hpdd-discuss mailing list if you need some extra guidance in getting your patch submitted for the release.
