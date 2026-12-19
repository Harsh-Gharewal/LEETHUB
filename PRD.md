# LeetCode to GitHub Sync: Product Requirements Document 

Dec 17, 2026 · Harsh 

## 1. Overview and problem statement 

A browser extension that commits your code to a GitHub repo every time you click Submit on LeetCode. Each problem keeps exactly one solution file that always holds your newest code, while your contribution graph records every attempt. 

**Problem.** Solving on LeetCode leaves no portable record of your work. Existing sync tools create a new file per submission or only sync accepted answers, which clutters the repo and does not reflect your real activity. 

**Product.** On every submission, accepted or not, the extension: 

1. Reads the submitted code, language, verdict, runtime and memory. 

2. Reads the problem’s number, title, difficulty and topic tags. 

3. Writes one file per problem, <number>-<title>/solution.<ext> , with all metadata as a formatted comment at the end of that file. 

4. Makes one real GitHub commit per submission, so it counts as a contribution. 

**Success looks like:** after any submit, a commit such as Two Sum (Easy) – Accepted, 4ms, beats 98% appears on GitHub within 10 seconds. The problem folder holds a single solution file with the latest code, and no submission is lost when GitHub is unreachable. 

## 2. Goals, non-goals and confirmed decisions 

The product syncs every LeetCode submission to one file per problem and one commit per submission. These decisions are fixed and drive everything below. 

|Topic|Decision|
|---|---|
|Which submissions sync|Every submission, including Wrong Answer, Time<br>Limit Exceeded and Runtime Error|
|Same problem, different language|The newest language replaces the old file, which is<br>deleted in the same commit|
|Resubmitting identical code|Still creates a commit, so it counts as a submission|
|Repository|A new repo, created by the user, public or private|



1 / 12 

|Topic|Decision|
|---|---|
|Delivery form|Browser extension, Chrome first, then Firefox|
|Folder name|<LeetCode question number>-<question title<br>slug>, for example0001-two-sum|
|Metadata|Inside the solution file as a formatted comment at<br>the end. No separate README per problem|
|Commit message|Two Sum (Easy) – Accepted, 4ms, beats 98%|
|Reliability|Retry queue when GitHub is unreachable or the<br>token has expired|
|Sites|leetcode.com and leetcode.cn|



#### **Goals** 

- Zero extra clicks: sync happens from the normal Submit button. 

- The repo always shows the latest code per problem; git history keeps older attempts. 

- Every submission is a verifiable GitHub contribution. 

#### **Non-goals** 

- Syncing problems that were never submitted, or old submissions made before install (a possible later import tool). 

- A per-problem README or notes file. 

- A web dashboard or hosted backend. Everything runs inside the browser. 

## 3. Recommended tech stack 

TypeScript with the WXT extension framework is the best fit. One codebase builds both Chrome and Firefox, which Phase 2 needs, and TypeScript catches mistakes in the GraphQL and GitHub response shapes at build time. 

|Concern|Choice|Why|
|---|---|---|
|Language|TypeScript|Typed API responses, fewer<br>runtime surprises|
|Extension|WXT (Manifest V3)|One codebase for Chrome and|
|framework||Firefox, hot reload, built-in cross-<br>browser API|



2 / 12 

|Concern|Choice|Why|
|---|---|---|
|Submission<br>detection|Content script plus an injected<br>page-context script that wraps<br>fetchand XHR|Sees LeetCode’s own submit and<br>result-check calls without extra<br>permissions|
|LeetCode data|LeetCode GraphQL with the user’s<br>existing session cookie|Gives code, verdict, runtime,<br>memory, percentiles, difficulty<br>and tags in one place|
|GitHub API|Plainfetchagainst the REST Git<br>Data API|Atomic multi-file commits (add<br>new file, delete old-language file)<br>and no large SDK|
|Auth|Fine-grained personal access<br>token, Contents read/write on the<br>one repo|Simple for Phase 1; GitHub<br>device-flow OAuth is a later<br>option|
|Storage|storage.localfor settings, token<br>and the retry queue|Survives browser restarts|
|Scheduling<br>retries|alarmsAPI|Works while the background<br>worker is asleep|
|Tests|Vitest|Fast unit tests for formatting,<br>comment syntax and queue logic|



## 4. System architecture and data flow 

A page hook sees the submission, a background worker gathers the data and builds one file, and a single GitHub commit stores it. Everything runs inside the browser, with no server of our own. 

3 / 12 

#### Each submit becomes one commit; failed syncs wait in a queue 



<!-- Start of picture text -->
LeetCode page Page hook Sync worker LeetCode GraphQL<br>You click Submit Waits for verdict Runs in background Code, stats, tags<br>File builder GitHub repo<br>Path, code, footer One commit each<br>replay oldest first<br>on failure<br>Retry queue<br>Phase 2 only<br>Dashed boxes and lines are built in Phase 2<br><!-- End of picture text -->

sync flow · 6 steps, 1 failure path 

1. **Page hook.** A script injected into the LeetCode page wraps the page’s own network calls, notices the submit request, and waits until LeetCode reports a final verdict. 

2. **Sync worker.** The extension’s background worker receives the submission ID and owns the GitHub token, so the token never touches the LeetCode page. 

3. **LeetCode GraphQL.** Using the user’s existing login, the worker reads the submission (code, language, verdict, runtime, memory, percentiles) and the problem (number, title, difficulty, topic tags). 

4. **File builder.** Produces the folder path, the solution file with its footer comment, and the commit message. It is pure code with no network access, so it is easy to test. 

5. **GitHub commit.** Uses the Git Data API: read the branch head and the existing file, create a new tree that adds the new file and removes any old-language file, create the commit, then move the branch to it. This makes the file replacement atomic. 

6. **Retry queue (Phase 2).** Any failed push is stored and replayed in order until it succeeds. 

## 5. Repository structure and solution file format 

Each problem has one folder containing one file, and that file is code followed by a metadata comment block. There is no other file per problem. 

4 / 12 

leetcode-solutions/ ├── 0001-two-sum/ │   └── solution.py ├── 0002-add-two-numbers/ │   └── solution.cpp └── 0015-3sum/ └── solution.java 

**Folder name.** The question number from LeetCode, zero-padded to four digits so folders sort correctly, then a dash, then the title slug ( 0001-two-sum ). 

**File name.** solution plus the extension for the submitted language. If the user later submits the same problem in another language, the old file is deleted and the new one added in the same commit, so the folder never holds two files. 

**Metadata footer.** Written as line comments in the language’s own comment style, always at the very end of the file, regenerated on every submission: 

# --------------------------------------------------------------# LeetCode 1. Two Sum # Difficulty : Easy # Topics     : Array, Hash Table # Link       : https://leetcode.com/problems/two-sum/ # Language   : Python3 # Status     : Accepted # Runtime    : 4 ms (beats 98.12%) # Memory     : 17.8 MB (beats 61.40%) # Attempts   : 3 # Submitted  : 2026-12-17 00:42:10 +05:30 # Submission : https://leetcode.com/submissions/detail/123456789/ # --------------------------------------------------------------- 

For a Wrong Answer, Runtime and Memory show n/a , and Status shows the verdict (for example Wrong Answer, 12/57 test cases passed ). 

**Why every commit is real.** The footer carries the submission ID and timestamp, so even identical code produces a changed file. Resubmitting the same solution therefore still makes a non-empty commit that counts as a contribution. 

**Attempts counter.** Before writing, the extension reads the existing footer from the file on GitHub and adds one. A new problem starts at 1. 

#### **Language map** 

5 / 12 

|LeetCode language|Extension|Comment<br>prefix|
|---|---|---|
|Python, Python3, Ruby, Bash, Elixir|.py,.rb,.sh,.ex|#|
|C, C++, Java, C#, JavaScript,|.c,.cpp,.java,.cs,.js,.ts,|//|
|TypeScript, Go, Rust, Kotlin, Swift,|.go,.rs,.kt,.swift,.scala,||
|Scala, PHP, Dart|.php,.dart||
|MySQL, MS SQL Server, Oracle,|.sql|--|
|PostgreSQL|||
|Racket|.rkt|;|
|Erlang|.erl|%|



Line comments are used everywhere instead of block comments, so submitted code containing */ can never break the footer. 

## 6. Phase 1: Core MVP (Chrome, leetcode.com, sync on submit) 

Phase 1 delivers the full core loop on Chrome and leetcode.com: submit on LeetCode, see the commit on GitHub. It is complete when a real submission of any verdict produces the correct file and commit with no manual step. 

**In scope:** Chrome, leetcode.com, personal access token, all verdicts, the file format from section 5, the commit message format, and one automatic retry on a failed push. 

**Out of scope until Phase 2:** the persistent retry queue, Firefox, leetcode.cn, token-expiry recovery. 

### Functional requirements 

|ID|Requirement|Acceptance criteria|
|---|---|---|
|P1-1|Setup page|User enters GitHub token, repo owner, repo name<br>and branch. A Test connection button confirms the<br>token can write to the repo|
|P1-2|Detect submission|Clicking Submit on a problem page is detected, and<br>the extension waits for the final verdict, including<br>Wrong Answer, Time Limit Exceeded, Memory<br>Limit Exceeded and Runtime Error|



6 / 12 

|ID|Requirement|Acceptance criteria|
|---|---|---|
|P1-3|Fetch submission data|Code, language, verdict, runtime, memory, runtime<br>and memory percentiles, submission ID and<br>timestamp are read from LeetCode|
|P1-4|Fetch problem data|Question number, title, title slug, difficulty and all<br>topic tags are read from LeetCode|
|P1-5|Build file|Output is the submitted code, one blank line, then<br>the metadata footer in the correct comment style<br>for the language|
|P1-6|Folder and file naming|Path is<4-digit number>-<slug>/solution.<br><ext>; same problem again updates the same path|
|P1-7|Language replacement|Submitting the same problem in a different<br>language deletes the old solution file and adds the<br>new one in one commit|
|P1-8|Attempts counter|Footer shows attempt number, read from the<br>existing file and incremented; starts at 1|
|P1-9|Commit|One atomic commit per submission through the<br>GitHub Git Data API, authored as the token’s user,<br>so it counts on the contribution graph|
|P1-10|Commit message|Accepted:<Title> (<Difficulty>) – Accepted,<br><runtime>, beats <percent>%. Other verdicts:<br><Title> (<Difficulty>) – <Verdict>|
|P1-11|Identical resubmission|Still commits, because the footer’s timestamp and<br>submission ID change|
|P1-12|Feedback|A small on-page notice shows Synced with a link to<br>the commit, or the reason it failed|
|P1-13|Error handling|One automatic retry after a short delay; if it still<br>fails, the notice shows the error and the<br>submission details are logged locally|
|P1-14|Token safety|Token stays in extension storage, is never written<br>to the repo, and is never logged|



### Build order 

1. Project scaffold with WXT, TypeScript and Vitest, plus the settings page and token validation. 

7 / 12 

2. Submission detection and the LeetCode GraphQL calls, tested against real submissions of every verdict. 

3. File builder: language map, comment styles, footer, folder naming. Fully unit tested. 

4. GitHub commit: read existing file, build tree with add and delete, create commit, move the branch. 

5. On-page notice, single retry, error messages. 

6. End-to-end test on a fresh repo using the checklist below. 

### Phase 1 exit checklist 

- Accepted submission creates 0001-two-sum/solution.<ext> with the right footer and message 

- Wrong Answer submission overwrites the same file and shows the verdict in the footer 

Identical resubmission creates a new commit 

- Switching language replaces the file in one commit and leaves one file in the folder Commits appear on the GitHub contribution graph for the user 

- Token never appears in the repo, console logs or commit data 

- Unit tests pass for file naming, footers in every supported language, and commit messages 

## 7. Phase 2: Reliability and reach (retry queue, Firefox, leetcode.cn) 

Phase 2 makes the extension safe to forget about and available on more browsers and sites. It starts only after the Phase 1 exit checklist passes, and it changes nothing about the file format, folder names or commit message. 

**In scope:** persistent retry queue, token-expiry recovery, Firefox support, leetcode.cn support. 

**Out of scope:** importing old submissions, OAuth sign-in and a store-listing polish pass. These are listed in section 8 as later ideas. 

### Functional requirements 

|ID|Requirement|Acceptance criteria|
|---|---|---|
|P2-1|Persistent retry queue|A failed sync is saved in extension storage with the<br>raw submission and problem data, not a prebuilt<br>file, and survives browser restarts|



8 / 12 

|ID|Requirement|Acceptance criteria|
|---|---|---|
|P2-2|Ordered replay|Queued items are sent oldest first, one commit<br>each, so every submission still counts as its own<br>contribution|
|P2-3|Original dates|Replayed commits use the original submission time<br>as the author and committer date, so contributions<br>land on the day the problem was submitted|
|P2-4|Backoff|Retries run from thealarmsAPI with increasing<br>delays, capped at 15 minutes, and also trigger on<br>browser startup and when the connection returns|
|P2-5|No duplicates|The submission ID is stored with each queue item<br>and checked against the repo’s footer, so a retry<br>never creates a second commit for the same<br>submission|
|P2-6|Build at send time|File content and the attempts counter are<br>computed when the item is sent, so queued items<br>stay correct even if earlier items changed the file|
|P2-7|Conflict handling|If the branch moved while the item waited, the<br>extension re-reads the branch head and rebuilds<br>the tree before retrying|
|P2-8|Token expiry|A 401 response pauses the queue, shows a<br>Reconnect badge on the extension icon and a<br>notice, and resumes automatically once a new<br>token is saved. Nothing is dropped|
|P2-9|Rate limits|A 403 or 429 response with a retry-after value<br>pauses the queue until that time|
|P2-10|Permanent errors|A missing repo or branch (404) or a revoked write<br>permission stops the queue and shows the exact<br>reason in the settings page|
|P2-11|Queue visibility|Settings page lists queued items with status and a<br>Retry now button; clearing an item requires<br>confirmation|
|P2-12|Firefox build|wxt build -b firefoxproduces a working add-<br>on with the same features; submission detection,<br>storage, alarms and the GitHub calls are verified on<br>Firefox|



9 / 12 

|ID|Requirement|Acceptance criteria|
|---|---|---|
|P2-13|leetcode.cn support|The extension runs on leetcode.cn and uses its<br>GraphQL endpoint; folder names, footer and<br>commit message follow the same formats|
|P2-14|Site abstraction|A singleLeetCodeClientinterface with acomand<br>acnimplementation, so GitHub and file-building<br>code stays identical for both|



### Retry queue states 

Each queued item moves through: **pending** (waiting for its turn), **sending** , **done** (removed from the queue), **waiting** (backing off after a network or server error), **blocked** (needs the user, for example an expired token or missing repo). Only blocked items need user action; everything else resolves itself. 

### leetcode.cn notes 

- Use the English title and title slug for folder names and commit messages, so a repo mixing both sites stays consistent. If a field is only returned in Chinese, fall back to the slug. 

- The footer link points to the site the submission came from. 

- The GraphQL field names and responses differ from leetcode.com. Verify each query against live leetcode.cn responses during build, before relying on them. 

### Phase 2 exit checklist 

Turning the network off, submitting three problems, then turning it on creates three commits in order with correct original dates 

Closing and reopening the browser mid-queue loses nothing 

- Replacing the token with an invalid one blocks the queue and shows Reconnect; saving a valid token drains the queue 

The same submission is never committed twice 

- The Firefox build passes the full Phase 1 checklist 

- A leetcode.cn submission produces the same folder, file and commit format as leetcode.com 

- Unit tests cover queue ordering, backoff, duplicate detection and each error class 

10 / 12 

## 8. Risks, edge cases and open items 

The biggest risk is that LeetCode’s internal GraphQL API is undocumented and can change without notice. Everything else is manageable with the mitigations below. 

|Risk or edge case|Impact|Mitigation|
|---|---|---|
|LeetCode changes its internal<br>API or page requests|Sync silently stops<br>working|All LeetCode calls live in one<br>module with response-shape<br>checks; a failed check shows a<br>clear error instead of<br>committing wrong data|
|LeetCode terms of service|The site could object to<br>automated reads|The extension only reads the<br>user’s own submissions<br>through their own logged-in<br>session, about two requests<br>per submit. Read the current<br>terms before publishing it to a<br>store|
|Commit does not show on the<br>contribution graph|Defeats the main goal|GitHub counts commits on the<br>default branch of a non-fork<br>repo whose author email is<br>verified on the account.<br>Private repos need Private<br>contributions enabled in<br>profile settings. The setup<br>page checks and warns about<br>each of these|
|Verdict not ready when<br>Submit is clicked|Wrong data committed|Poll LeetCode’s result until the<br>state is final before reading<br>anything|
|Two submissions close<br>together|Two commits racing on<br>one branch|A single in-memory lock in<br>Phase 1 and the ordered queue<br>in Phase 2 serialise every push|
|Token leaked or over-<br>permissioned|Access to the user’s<br>repos|Fine-grained token limited to<br>the one repo with Contents<br>read/write only; never written<br>to the repo or logs|



11 / 12 

|Risk or edge case|Impact|Mitigation|
|---|---|---|
|Wrong Answer overwrites a<br>good solution|The latest file may be<br>broken code|Accepted behaviour by<br>decision; older accepted<br>versions stay in git history and<br>can be restored|
|Unsupported or new<br>LeetCode language|No extension or<br>comment style known|Fall back to.txtand#<br>comments, and log the<br>language so the map can be<br>extended|



### Open items to confirm 

- Folder numbers are zero-padded to four digits ( 0001-two-sum ) so they sort correctly. Say if you want them unpadded ( 1-two-sum ). 

- Repo can be public or private; the setup page handles both. Private needs Private contributions turned on in the GitHub profile. 

- Which commit author email to use: the token user’s default, or a specific verified one. 

### Later ideas, not planned 

- Import of past submissions made before install. 

- GitHub device-flow sign-in instead of a pasted token. 

- A root README with solved counts by difficulty and topic, generated from the footers. 

- Edge and Safari builds. 

12 / 12 

