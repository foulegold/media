# Why Logged Hours Can Match the Estimate While Work Is Still Unfinished

A developer has logged all eight hours budgeted for a search fix. The new results look right in English, but nobody has checked a customer’s example in French. Can support tell the customer the fix is ready? A planned-versus-tracked report like the one described at [https://planyway.com/jira](https://planyway.com/jira) can confirm where the eight hours went. To answer the customer, the team needs the result of that last check and a forecast from whoever will run it.

## What eight hours against eight actually tells you

An original estimate records how much effort someone expected a piece of work to take. Time spent records how much effort people have logged against it. When both read eight hours, the recorded effort has reached the original allowance. That equality is compatible with several outcomes. The change could have passed every check that morning. It could be waiting for a reviewer. The customer’s French example could still return the wrong document, with the cause unknown.

The difference matters when someone sees a percentage in a spreadsheet or dashboard. Dividing eight logged hours by eight estimated hours gives 100 percent of the original allowance consumed. There is no measure of working software in that fraction. The same calculation would give 125 percent after another two hours, even if those hours produced the first usable fix. A heading such as “Estimate used” gives that number a defensible meaning. A heading such as “Complete” invites a promise the report cannot support.

Jira’s remaining estimate answers a third question. It holds an estimate of the effort still required, which is useful when it reflects what the team currently knows. The work item’s status records its place in the team’s workflow. Read the fields together. An item in review with eight hours logged and zero remaining deserves a look at the review result. The reviewer might already have approved the fix and simply forgotten the transition. Adding hours in that case would introduce a new error.

## How a reasonable estimate reaches zero too soon

Consider how the search fix might have been sized. In this hypothetical case the engineer allowed two hours to reproduce the bug, four to change how accented words were indexed, and two to test the change. The breakdown assumed that a customer example would be available locally. Instead, reproducing the bug took four hours. The implementation used the next four. The worklog could now contain eight accurate hours, and the original estimate could have been quite reasonable given the information available at the start.

With a remaining estimate that counts down as time is logged, those eight hours can exhaust the allowance while the test is still outstanding. Jira can account for an hour entered against a task. The entry alone gives it no evidence about which tests passed during that hour. A person who knows the current state of the work has to revise the forecast when the initial assumptions change.

| Moment in the example | Original estimate | Time spent | Remaining estimate | Evidence on the item |
| --- | --- | --- | --- | --- |
| Before investigation | 8h | 0h | 8h | Customer supplied an example |
| After implementation | 8h | 8h | 0h | Change built; French example still unchecked |
| After discussing the test | 8h | 8h | 2h | Tester has the sample and expects two hours of checks |
| After a successful test | 8h | 10h | 0h | Tester recorded the result for the agreed build |

The second and third rows can describe the very same build five minutes apart. No work was undone in those five minutes. Someone examined the outstanding obligation and made it visible in the estimate. The last row assumes the checks pass on the first attempt. If the French result is wrong, the tester has learned something worth recording even though the item stays open. It would take a new engineering judgment to forecast the repair.

Elapsed time complicates the picture further. A tester might need only two hours of effort but lack access to the French sample until Thursday. Entering three days of remaining effort would suggest a much larger job and distort any workload plan based on that field. Keep the two hours of work visible alongside the Thursday dependency. Now the person speaking to the customer can explain what controls the date.

## Inspect the Jira item before changing a number

Start with the item and the report that prompted the question. Confirm the item key, the reporting period, and whether the figures refer to that item alone or include its children. A weekly total might include only this week’s entries while the original estimate covers work begun last month. A report showing four hours this week and four last week can agree perfectly well with an item showing eight hours in total. Extending the reporting period is enough to resolve that discrepancy.

In Jira Cloud, open the work item’s activity and look at the work log. Atlassian documents options to edit or delete an entry subject to permissions, as well as a way to adjust time remaining. Match any proposed correction to an actual mistake. The same engineer might have logged a two-hour investigation twice, or two engineers might each have spent two hours on a joint debugging session. Both situations can produce four hours of similar-looking entries. Only one calls for removing a duplicate.

After correcting an entry, check the remaining estimate on the item. Atlassian’s Cloud guidance specifically calls out reviewing that value after a worklog edit or deletion. Suppose one hour was logged to the search fix by accident and belonged to an unrelated incident. Correcting the history reduces the total spent on search. It has no bearing on how long tomorrow’s French-language check will take. The tester’s current estimate is the sensible value to retain.

There is also a documented reason why editing the original estimate may appear to do nothing to the remaining estimate. Atlassian explains that in Jira Cloud the two fields can stop moving together after work has been logged or the remaining time has been manually updated. Teams using an app or a custom automation should check how their own tracking setup handles the change. Repeatedly adjusting the original figure until a dashboard looks right risks losing the very baseline that first drew attention to the problem.

## Estimate the next piece of work

A useful question for the person finishing the task is “What would you have to do tomorrow morning to hand this back to the customer?” For the search example, the tester needs to run the customer query against the changed index, inspect the returned document, and verify that an English control query still works. That is a small enough job to estimate. Asking for an overall percentage often produces a number that nobody can translate into a next action.

A practical update to the item can be short:

- Record what passed, including the build or test reference when that distinction matters.
- Describe the outstanding check and who owns it.
- Estimate its effort and identify the earliest time its owner can start.
- Name the result or event that would require another forecast.

A failure whose cause is unknown needs different treatment. Perhaps the French query still fails and nobody can yet tell whether the fault is in indexing or in the customer’s imported data. An engineer might reasonably request one hour to distinguish those causes. Record the hour as the next investigation and say when the engineer can offer a repair estimate. Entering one hour as a confident forecast for the entire fix would send the wrong message to anyone scheduling the work that follows.

A team can also discover that the request has grown. Suppose the customer originally reported incorrect results for accented words and now asks for spelling suggestions too. Look at the agreed outcome before adding time. If suggestions are a new feature, a linked follow-up item gives the product owner a separate choice about priority. If the accent check was always part of the promised fix, moving it onto a future backlog merely to close the original item would leave the customer’s problem unresolved.

## Turn the revised effort into a delivery forecast

For the completed investigation and implementation, the eight logged hours are history. With two hours of testing left, the current expected total is ten person-hours, assuming the logs are complete and the test succeeds. Against an original eight hours, the forecast overrun is two hours, or 25 percent. That figure describes a difference in effort for this item. It gives the delivery manager something specific to discuss with the team without drawing conclusions about the quality of the fix or the speed of the developer.

For a delivery date, look at the tester’s calendar. Imagine the sample arrives at 13:00 on Thursday, the tester is available from 14:00, and the two checks can run consecutively. A first result is possible at 16:00 that day. If customer delivery also needs a build that goes out at noon, Thursday’s test misses that window. Knowing the next available build slot changes what support can promise even if the remaining estimate stays exactly the same.

An update for support can therefore be more precise than a percentage. The engineer has changed the index. The tester expects to confirm the French result by Thursday at 16:00 if the sample arrives as agreed. Support can expect a delivery update after the result and confirmation of the build slot. This gives the customer a dependable time for the next answer while keeping the delivery date conditional on evidence the team can actually obtain.

Sometimes a manager wants to know whether assigning a second person will recover the original date. Look at what can happen in parallel. Another tester could run the English control query while the first checks the French sample. Neither can start the French check before the sample arrives. Ask how much time the second person could save and whether that gain would catch an earlier build. Otherwise the team could spend extra person-hours to reach the same customer delivery window.

## Read the exceptions hidden inside a team total

A project report can show exact agreement even when individual items have very different outcomes. Suppose a team forecast eight hours each for a search fix and a display change. At the end of the week the fix has used ten hours and passed its tests. The display change has used six hours and still needs four hours of accessibility checks. The combined figures show sixteen logged against sixteen estimated. One item is ready. The other needs a reviewer and four more hours of work.

Adding the four-hour remainder brings the expected total to twenty hours, provided the reviewer accepts the current scope. That is the number a lead needs when deciding whether to lend the reviewer to another project. The fact that the original allowances happen to balance tells the lead little about that staffing decision. For the weekly discussion, surface unfinished items that have consumed their original allowance, and separately surface items that still need a scarce reviewer. The display change would be missed by the first check alone.

Choose the level at which effort is counted. A parent item can represent an overall allowance while children carry the detailed estimates and logs. If a spreadsheet adds the parent allowance to all of the child estimates, the denominator may count the same planned work twice. Inspect one parent and its children and reconcile their values with the report before treating the aggregate as a baseline. Describe the counting rule where the next report owner will see it.

Keep an eye on coverage, too. An unestimated item with five hours logged has no meaningful percentage of estimate used. Giving it a zero percent value makes it look harmless, and excluding it silently understates the hours spent. A report can show the five hours in its effort total and show the item separately when comparing estimates. Readers can then tell how much of the portfolio had a baseline in the first place.

## FAQs

### Should we change the original estimate after a genuine data-entry error?

A value entered as eight days when the team agreed eight hours is worth correcting. Preserve a brief record of the correction if someone has already used the old value in a plan or report. For an estimate that was entered accurately but turned out low, retaining the baseline lets the team learn which assumption failed.

### What if the developer considers the work finished but a reviewer disagrees?

Check the team’s acceptance criteria and identify the specific unresolved condition. If approval was part of the agreement, show who owns it and when that person can respond. The developer may have no further action until the review returns. A forecast that assigns the remaining review effort to the reviewer will better reflect both people’s availability.

### Can we compare logged hours with story points?

Hours and points use different units. An item estimated in points can still have worklogs that tell the team where time went. Dividing the two numbers does not produce a percentage complete. For that item, inspect the agreed outcome and progress through the team’s workflow. Use time-based comparisons for work that actually has a time baseline.

### Should we log the hours spent waiting for a customer response?

Follow the team’s recording agreement for active work such as preparing the request or examining a reply. Track the waiting interval separately when the team needs to explain elapsed delivery time. A customer who replies on Friday to a message sent Monday has affected the schedule even if the engineer spent the intervening days on another project.

## Conclusion

When the next item reaches its original estimate, find the smallest piece of evidence that would let the team call it finished. For the search fix, that evidence is the result of a customer query against the changed build. Give the check an owner, reserve time for it, and tell support when to expect the result. Those details are enough to make a useful commitment while the worklog continues to do its own job of recording the hours already spent.
