# Write the theory of an application

Every application carries `THEORY.md` in its repository's main folder. The owner's rule: "going forward all applications will have a THEORY.md file". It says, for "every idea underpinned by math", how the subsystem works, "and the math behind it, which is also tested". It lets a later reader check metrics, encryption and other methods without reading the code.

## Pages, in this order

1. **Title page:** the application, its version, `Last updated` with the date, and one sentence on what the application is for.
2. **Revision history:** a table with the date, the version, what changed and who changed it, newest first. Rows are never taken out.
3. **Table of contents:** a link to every subsystem and its parts.
4. **One section for each subsystem.** A subsystem without math is listed with one sentence on how it works and the words `no math`.

Start each of the first three pages and each subsystem on a new page when it is printed.

## A subsystem's section

- **Purpose:** the question it answers, in plain words.
- **How it works:** the basic theory, before any formula. A reader without the code follows it.
- **The math:** each formula, with every symbol, its unit and its range. Say what is exact, what is estimated and what is rounded.
- **Assumptions and limits:** what must be true for it to hold, where it stops holding, its cost as the data grows, and its error.
- **Worked example:** small numbers, calculated by hand, with the result.
- **Tests:** the name of the test for each formula and each limit. The worked example is one of them.
- **Sources:** the paper, standard or book it comes from, or `own` with the derivation.

For a metric, add what it does not show, the least number of samples and its uncertainty. For encryption, signatures and hashes, add what is protected against whom, the standard and key sizes, how keys and nonces are made, what is not protected, and what replaces the method when it weakens. Real keys and unrepaired faults never stand in this file.

## Keep it true

- A formula without a test is marked `not tested` and counts as unfinished. The expected values in a test come from the hand calculation, a published test vector or a second method, never from the program's own output.
- A change of a method changes its section, the tests, `Last updated` and the revision history in the same landing. A reviewer refuses a landing that leaves them apart.
- Describe what the code does today. A planned method stands under `Planned` with no claim that it works.
- A check in the repository's tests confirms the pages in their order, that each link resolves, that each named test exists, and that the title page and the newest revision have the same date.
- An application without the file gets one as a task of its own. A new application starts with it.
