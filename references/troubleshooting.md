# Troubleshooting

Load this when a run, tool, agent or program does something nobody expected.

## Rule one: reproduce it

Every error and every behavior must be reproducible before anybody explains or repairs it. Run the same task or procedure at least twice more under the same conditions and see whether the behavior returns. One sighting is an observation, not a cause.

## Rule two: reduce it

A problem is like an equation: it can be simplified, and variables that change nothing can be removed. Reduce it to the simplest form that still shows the error, and take out as many variables as possible.

- List the variables: input, code, settings, version, environment, rights, network, load, order, time, the agent or model.
- Remove or fix one at a time, or half of them at once where there are many. After each step, repeat the procedure. The error is still there: leave the variable out. It is gone: put the variable back, because it is part of the problem.
- Stop when nothing more can be removed. The simplest provable form is often one command, one file or one line, and it runs in seconds.
- An error that returns only sometimes needs several runs at each step, or a needed variable is thrown out by luck.
- Keep the simplest form. It is the test that the repair must pass.

Then test the scope and the limits, before and after the repair:

- **Scope:** where else does it happen? Try the neighbors: other inputs of the same kind, other systems, other versions, other agents. Name one place where it must not happen, and check that.
- **Limits:** nothing, one, many, the largest allowed and one more; empty, very long, unusual characters; first run and tenth run; alone and under load.
- **Back to the whole:** put the removed variables back and run the original task again, at least twice. A solution that holds only for the simplest form is not a solution.
- Write down the range that was tested. Outside it, the solution is not verified.

## Rule three: efficiency is paramount, consistency is the truth

Spend the effort where the results disagree. What gives the same result each time stands; what is proven false or inconsistent is examined, and then completely.

- **Consistent: leave it.** Don't test again what was shown, under the same conditions, and nothing contradicts. Start with the smallest check that can show a disagreement: after one failure in a long run, repeat the one test that failed, not the whole run.
- **Inconsistent or false: test everything related.** One result that disagrees puts its neighbors in doubt too: what shares its code, data, names, files, machine or time. List them, and verify each.
- **Validate.** Verification asks whether it does what was written down, validation whether that is what is needed in real use. Consistency is only established when both agree, again and again, by more than one way of looking where that is possible.
- **Every test has a hypothesis.** This holds for all testing, not only for troubleshooting. Write one sentence that can be proved wrong, and what the test will show if it is right and if it is wrong. A test whose result would change nothing is not run.
- **A unit test too.** It exists for a reason: its name or its first comment says what it claims and what would break it ("T9 stands before T10, because the figure is compared as a number"). Undo the code it guards, and it must fail; one that can't fail proves nothing. A test without a reason is given one or removed.
- **Every test has a scope and a limit.** Say before it starts what is examined and what is not, how many runs, how long, and what ends it. At the limit, stop and report what is known. More is a new decision with a new hypothesis.

    hypothesis:   one sentence that can be proved wrong
    expected:     the result if it is right / if it is wrong
    scope:        what is examined, and what is left out
    limit:        runs, time or cost, and what ends it early
    result:       N of M, consistent or not, and what follows

## The method

1. **Observe.** Write down what happened, not what it means: the exact command, input, version, folder, time, exit code and the first wrong line. Save the logs before a retry or a cleanup removes them.
2. **Reproduce.** Repeat with the same input, starting code, settings and versions, in a throwaway copy, at least twice. Count: "3 of 3", "1 of 5". Record more than the first time (every tool call, the program's own log), as long as that doesn't change the conditions. Say so if it might.
3. **Reduce** to the simplest form that still shows it (rule two).
4. **Theorize after two or more observations.** Look for what the failures share and what the successes lack. State one theory that could be wrong: "it fails because X; without X it works; with X alone it fails".
5. **Prove it with a procedure.** Predict the result, then change X and nothing else. Run it both ways, at least twice each: with X it fails, without X it works. A prediction that fails ends the theory; go back to step 4 and keep the failed theory in the record.
6. **Repair the cause.** Then run the simplest form again, at least twice: the error is gone. Take the repair back: the error returns. Keep a test that does this by itself.
7. **Test scope and limits,** and the original task as a whole (rule two).
8. **Record.** Observation, counts, simplest form, theory, procedure, result, repair, and how to notice it next time.

An error that returns only sometimes needs more repeats, not less care: compare rates. If it failed in 1 of 5 runs, two clean runs after a repair prove nothing; plan enough runs that luck is an unlikely explanation.

## When it does not return

- Say "not reproduced, seen N of M times". Never "fixed", and never a cause as if it were known.
- List what differed from the first time: load, time of day, versions, a cache, a file left over, the network, another run beside it.
- Leave better recording in place for the next sighting, and keep the entry open.

## Don't repeat these

A procedure that destroys data, sends something to others, spends money or brings the computer down is not repeated on the real thing. Rebuild it on a copy with test data and a limit, or prove the theory from the records, and say that it was not reproduced.

## The record

    id:           stable ID, linked from the task
    observed:     what, when, where (command, version, input)
    expected:     what should have happened
    reproduced:   N of M, with the procedure
    simplest:     the smallest procedure that shows it, and the variables that were ruled out
    theory:       one sentence that can be proved wrong
    scope, limit: what the test examines, and when it ends
    related:      the neighbors that were verified, with N of M each
    prediction:   what the test will show if it is right
    proof:        result with X, result without X, runs of each
    repair:       change, and the test that fails without it
    range:        scope and limits tested, and what was not
    state:        observed | reproduced | reduced | proved | repaired | not reproduced

Only `proved` may be called a cause, and only `repaired` may be called fixed.

## Where to look first

| Seen | Look at | A usual cause |
| --- | --- | --- |
| An agent ends "successfully" without a report | its own log and its list of refused actions | it needed a permission that nobody was there to give |
| An agent is silent for minutes | time of the last output, the provider's status, a second run | the service, not the task |
| Success is reported, but nothing ran | the exit code of the command itself, not of the wrapper or the last pipe | a wrapper hides the failure |
| Tests pass on code that should fail | which build was tested | an old build in a shared target folder |
| "Invalid metadata", or a build fails in code nobody touched | build files written at the last crash | a damaged cache: build in a clean folder |
| Files are empty or all zeros after a crash | files written in the last minutes | writes that never reached the disk; compare with a copy or the version history |
| A run is recorded as working, but no process exists | starts without an end in the ledger | the computer or the program around it ended |
| It works for one agent and not for another | environment, folders, rights, versions of both | a sandbox or a variable |
| Results change from run to run | load, order of tests, shared files, time limits | tests that share something |

## After a crash

1. Start nothing. Save logs, and note the time of the last write.
2. Check what holds the truth first: repositories, the ledger, queues, databases. Look for blank files from the last minutes.
3. List every start without an end. For each: is its work there, is it committed, can it go on? Then continue it, close it, or put it back, and record which.
4. Look for half-done changes of tools that edit and restore files, such as undo checks.
5. Restart with less load until the cause is known.
