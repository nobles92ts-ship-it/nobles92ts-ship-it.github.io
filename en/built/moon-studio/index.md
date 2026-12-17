# KKAEMOON-STUDIO

> A reusable game production workflow with AI agents, independent verification, and release checks.

- Rendered page: https://aitryed.com/en/built/moon-studio/
- Other language: https://aitryed.com/ko/built/moon-studio/index.md
- Site guide for agents: https://aitryed.com/en/llms.txt

---

KKAEMOON-STUDIO is a game production system where a person sets the direction and AI agents build and verify the game. The operating manual, board and card templates, command-line tools, and a first-card example are available for your own project. [Get started on GitHub](https://github.com/nobles92ts-ship-it/KKAEMOON-STUDIO)

## The pipeline and the AI on each step

The shared release flow is **Dev → Stg → Live Mirror → Live**. Start at 01 and follow the arrows. The coloured bar in each box is the AI that runs that step, and box 02 expands the loop every feature card goes through. The bottom row is the hotfix path. Select the figure to open it at full size.

<p><a href="/images/kkaemoon-studio/studio-pipeline-en.png" aria-label="Open the pipeline and AI roles figure at full size"><img src="/images/kkaemoon-studio/studio-pipeline-en.png" width="1160" height="1095" style="display:block;max-width:100%;height:auto" alt="In Trunk, a plan review leads into a loop of card design, parallel build, integration and independent verification for each feature card, then a merge to main. In Branch, a milestone branch goes through feature QA and a release candidate regression. In Mirror, the same candidate is checked before store submission and a pre-launch check, then it goes Live. Urgent defects go Live report, Mirror repro, Trunk fix, Mirror recheck, user approval, Live deploy. Colours show whether the user, the Claude director, a Codex build owner, the verifier or a shared tool handles each step."></a></p>

## Stage by stage: who does what

Each row is one stage, and the middle column lists what each role does there. A role that is not listed has nothing to do at that stage. Open a stage below the table to see when it starts, what it takes to pass, where it goes back to, and a worked example using a “save and continue” feature.

| Stage | Who does what | Pass / fail |
|---|---|---|
| **01 Plan review**<br>Trunk · main | **User** Request · priority<br>**Director** Match past defects · acceptance criteria · book the work<br>**Verifier** Draft tests and needed tools before implementation<br>**Tools** Defect history lookup · ledger booking | ✓ Criteria and scope fixed<br>✕ If unclear, recheck the original request |
| **02 Integrate**<br>Trunk · main · repeat per feature card | **Director** Check submission hashes and compile → merge to main<br>**Owner** Build in a worktree · headless tests · art: Claude draft → Codex<br>**Verifier** Check change scope and regression risk · per-criterion verdict<br>**Tools** Submission hash check | ✓ Merge to main after independent check<br>✕ Product defects: fix, then recheck |
| **03 Branch cut**<br>Branch · ms/version | **Director** Cut ms/version from main · fix scope<br>**Owner** Next version keeps going on main<br>**Verifier** Prepare smoke test list · bug ledger · pass-rate sheet<br>**Tools** Smoke test list | ✓ Milestone branch and test list ready<br>✕ Missing tests are added back in 01 |
| **04 Feature QA**<br>Branch · ms/version | **Director** Cherry-pick fix commits only<br>**Owner** Fix defects on main<br>**Verifier** Update items · source smoke test → build smoke test | ✓ Build smoke test 100%, then data checks<br>✕ Fix in 02 → cherry-pick → recheck 04 |
| **05 Release candidate**<br>Branch · candidate build | **Director** Build the release candidate<br>**Verifier** Full regression · install · first launch · continue · auto-update | ✓ Hand over the same candidate once issues are fixed<br>✕ Recheck from 04 and make a new candidate |
| **06 Mirror check**<br>Mirror · candidate build + data copy | **User** Approve, then submit<br>**Director** Report evidence and open risks<br>**Verifier** Release checklist on isolated data | ✓ Submit after mirror pass and user approval<br>✕ Blocking defects go back to 04 |
| **07 Pre-launch check**<br>Mirror · store build | **Director** Prepare checklist · hold launch on mismatch<br>**Verifier** Downloaded file version and hash · new features · smoke test | ✓ Launch once it matches the approved build<br>✕ Mismatch: hold launch → reproduce in 06 |
| **08 Live follow-up**<br>Live · public version | **Director** Read errors and reviews · link defects to commits and cards<br>**Verifier** Reproduce reports<br>**Tools** Defect ID · quality history | ✓ Link version, evidence and card<br>✕ Urgent outages take the hotfix path |

<details>
<summary>01 Trunk · Plan review</summary>

- **Starts when.** A new feature or change request arrives.
- **Who checks what.** The director matches the request against past defects. Before implementation, the verifier drafts tests and lists the tools needed.
- **To pass.** Acceptance criteria, ownership scope and evidence paths are fixed and the work is booked.
- **Hold and rework.** If a criterion is vague, go back to the request.
- **Records kept.** Original request · work card · verification criteria
- **Example · save and continue.** The director splits saving and loading the position and fixes a shared data format. The verifier plans a test: save at point A, quit the game completely, relaunch and check it starts at A.

</details>

<details>
<summary>02 Trunk · Integrate</summary>

- **Starts when.** An owner finishes a change in their worktree.
- **Who checks what.** The owner runs headless tests and the director checks submission hashes and compilation. The verifier reviews the change scope and regression risk.
- **To pass.** Only commits that pass required checks and independent verification are merged to main by the director.
- **Hold and rework.** Product defects go back through fix → reintegrate → recheck. If one survives two fixes, the user decides.
- **Records kept.** Owner results · test logs · integration commit
- **Example · save and continue.** Even if both owners report success, the merged build is what gets checked. If the verifier records the player appearing in the starting village instead of at A, with the save file, the director sends the fix to that card's owner.

</details>

<details>
<summary>03 Branch · Branch cut</summary>

- **Starts when.** A milestone starts.
- **Who checks what.** The director cuts ms/version from main and fixes the test scope. Development of the next version continues on main.
- **To pass.** For the first milestone, prepare a per-game smoke test list, a local bug ledger and a pass-rate sheet.
- **Hold and rework.** Missing tests or tools become separate cards and are filled in before verification.
- **Records kept.** Branch commit · smoke test list · local bug ledger
- **Example · save and continue.** The director cuts the release branch from the commit that includes the continue feature, hands the verifier both old and new save files, and leaves next-version changes on main.

</details>

<details>
<summary>04 Branch · Feature QA</summary>

- **Starts when.** Every time a change lands on the milestone branch.
- **Who checks what.** The verifier checks the update items and the Critical to Normal fixes. After the smoke test passes from source, the game is built and the smoke test runs again on the executable.
- **To pass.** The build smoke test must pass at 100%, counting passes among applicable items (N/A excluded). Tables, numbers and text are checked after that.
- **Hold and rework.** Not run is not a pass. Fix on main, cherry-pick only that commit into ms/version, then check again.
- **Records kept.** Per-criterion verdicts · run evidence · smoke test pass rate
- **Example · save and continue.** If only old save files lose their position, the owner fixes it on main. The director moves just that commit to the release branch, and the verifier rechecks both save types and every basic feature.

</details>

<details>
<summary>05 Branch · Release candidate</summary>

- **Starts when.** Feature and design-data checks are done.
- **Who checks what.** The director builds the release candidate. The verifier checks full regression, installation, first launch, save-and-continue and auto-update.
- **To pass.** The same candidate, with remaining issues fixed, goes to the Mirror with its hash.
- **Hold and rework.** If a fix is needed, repeat from feature QA and make a new candidate.
- **Records kept.** Candidate hash · full regression results
- **Example · save and continue.** The verifier saves at A on the previous version, then updates to the release candidate, compares position and inventory, and records the installer hash with the result. If the candidate is rebuilt, the new file is tested.

</details>

<details>
<summary>06 Mirror · Mirror check</summary>

- **Starts when.** The release candidate goes onto the Mirror.
- **Who checks what.** The verifier runs the release checklist on isolated data. The director reports the evidence and the open risks.
- **To pass.** Only a candidate the user approved is submitted for store review. Local exploratory testing continues while waiting.
- **Hold and rework.** Blocking defects before submission go back to Stg. Ordinary improvements during review are logged for the next batch.
- **Records kept.** Release checklist · submission approval record
- **Example · save and continue.** Continue is checked on a copy isolated from real player data. The director bundles the candidate version, the relaunch scene and the open risks into one report. Nothing is submitted before the user approves.

</details>

<details>
<summary>07 Mirror · Pre-launch check</summary>

- **Starts when.** The real store build can be downloaded.
- **Who checks what.** The director prepares the checklist. The verifier rechecks the downloaded file's version and hash, the new features and the smoke test.
- **To pass.** It goes Live only if it matches the approved version and passes the pre-launch check.
- **Hold and rework.** If the file differs or has a defect, launch is held and the problem is reproduced on the Mirror.
- **Records kept.** Store build hash · check results
- **Example · save and continue.** The verifier opens the same save file with the build downloaded from the store. If it differs from the approved build or does not start at A, the director holds the launch and investigates on the Mirror.

</details>

<details>
<summary>08 Live · Live follow-up</summary>

- **Starts when.** Right after launch and whenever an error report arrives.
- **Who checks what.** The director and verifier read errors and reviews. Reproduced defects are linked to the integration commit and the work card.
- **To pass.** Ordinary defects become regression tests in the next milestone's card design.
- **Hold and rework.** Urgent defects are reproduced on the Mirror. Nothing is tested or fixed directly on Live.
- **Records kept.** Defect ID · regression test · quality history
- **Example · save and continue.** When a report says the position resets only on one map, the version and map are recorded. After reproducing it on the Mirror, the cause commit is linked to the card and the next card design adds a continue test for that map.

</details>

**Hotfix.** Live report (director) → Mirror repro (verifier) → Trunk fix (Codex owner) → Mirror recheck (verifier) → recheck passed and user approval → Live deploy (director). A failed recheck goes back to the Trunk fix, and nothing is fixed directly on Live.

[Read the stage guide on GitHub](https://github.com/nobles92ts-ship-it/KKAEMOON-STUDIO/blob/main/docs/pipeline-steps.en.md)

## How a feature moves through the studio

One director per game turns requests into feature cards. The card pins a starting commit, an edit scope, and a behavior you can observe in the game. One owner designs, implements, and tests the feature. After integration, a separate verifier runs the combined build.

The director is Claude Opus 5.5. Codex gpt-6.2-sol is the default build owner, and Claude Opus owns a card only when needed. Art starts as a Claude draft and Codex finishes it. The verifier uses Claude Opus for visual verdicts and a separate Codex session for headless tests, and the session that built a feature never verifies it. Gemini researches public references and video. A local guard tracks reservations, acknowledgments, overlapping edit scopes, and shared test resources.

The figure below shows the same flow split by role. Each column is a role, and the label on an arrow crossing columns is what gets handed over.

<p><a href="/images/kkaemoon-studio/studio-system-en.png" aria-label="Open the role-by-role system figure at full size"><img src="/images/kkaemoon-studio/studio-system-en.png" width="1160" height="1462" style="display:block;max-width:100%;height:auto" alt="The user describes a request. The Claude director logs it and designs a work card. Codex build owners build in parallel and return result cards. The director checks submission hashes and integrates, and the verifier checks independently. Passing work is merged to main, the build and binary are verified, and the director reports. After the user approves a release, the release is verified, and post-release reports go through defect tracking to become regression tests for the next batch. Shared tools handle reservations, hash checks and the quality log."></a></p>

[See the same figures and the operating guide on GitHub](https://github.com/nobles92ts-ship-it/KKAEMOON-STUDIO/blob/main/README.en.md#the-system-at-a-glance)

## How evidence feeds the next card

Write an observable criterion before starting, such as “loading a save returns to the last checkpoint.” The verifier attaches a log or screenshot for each check. Tools match evidence to the build and flag image differences or repeated play states for review. Confirmed defects become regression checks for future cards.

## How a release moves to players

Work starts in Dev and moves to a pinned Stg milestone for feature checks. The actual build must pass every required smoke check. Verify regressions, installation, and updates, then check the candidate in an isolated Live Mirror. A person approves the release. Live is where the studio checks the build players receive and monitors reports. Urgent defects go **Live report → Mirror repro → Trunk fix → Mirror recheck → user approval → Live deploy**, and a failed recheck goes back to the Trunk fix.

## Use it on your game

Install Git and Python and run the repository's first-card example. It walks through dispatch, submission, a separate verification contract and evidence checks in a temporary project. Copy the board and card templates into your own project and start with one feature. [English setup guide](https://github.com/nobles92ts-ship-it/KKAEMOON-STUDIO/blob/main/README.en.md)

## Pixling case study

[See Pixling’s workflow and the studio system review](/en/built/moon-studio/system-review/index.md)
