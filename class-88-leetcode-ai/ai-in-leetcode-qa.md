# AI in LeetCode — System Design Q&A

**Starting point:** the LeetCode HLD we already built.

| Part | What it does |
|---|---|
| Browser | Shows problems, the code editor, results and the leaderboard |
| API server | Receives every request from the browser |
| Database | Stores problems, users and submissions |
| Submission queue + judge workers | Each submission waits in a queue; a judge worker runs it inside a Docker container |
| Leaderboard | A Redis sorted set, kept up to date by CDC → Kafka → a leaderboard worker |

Now we add AI features on top. The AI is only the reason; the questions are about **system design**.

---

## A. AI hint (easy)

### Q1. What is the AI hint feature, and why add it?

**Context:** A user is solving a problem, presses Submit, and fails test case 7. They're stuck. Today their only way out is the editorial, which shows the full solution, so they learn nothing.

| Point | Answer |
|---|---|
| Feature | A "Hint" button that nudges the user toward the bug without giving the solution |
| What the AI needs | The problem, the user's code, and the failed test case |
| What the AI returns | A few lines like "Check what happens when the array is empty" |
| Why it's useful | The user fixes the bug themselves and actually learns |

### Q2. What happens step by step when the user clicks "Hint"?

**Context:** We don't run the AI ourselves. We call an outside **AI provider** (like OpenAI or Anthropic) over the internet and pay per call. Our API server sits in the middle: the browser never talks to the provider directly, because that would expose our paid API key.

| Step | Where | What happens |
|---|---|---|
| 1 | Browser → API server | Sends the problem id, the code and the failed test |
| 2 | API server | Checks the user hasn't used up their hints for today (Q6) |
| 3 | API server | Writes the request for the AI: "Here is the problem, the code and the failing test. Give a hint, not the solution." |
| 4 | API server → AI provider | Sends that request |
| 5 | AI provider → API server → browser | The hint comes back and is shown on screen |

### Q3. The AI takes 5–10 seconds to write the full hint. How should it reach the browser?

**Context:** An AI doesn't produce its answer all at once. It writes it **word by word**, like someone typing. So the API server has a choice: wait until the AI finishes and send everything together, or pass each word to the browser as soon as it arrives. That choice decides which protocol we use between the API server and the browser.

| Option | What the user sees | Good fit? | Why |
|---|---|---|---|
| Normal REST call | Blank screen for 10 s, then all the text at once | ❌ | The reply goes out only after the AI has fully finished |
| Polling (browser asks every 2 s) | Text appears in jumps | ❌ | Lots of extra requests and still feels laggy |
| WebSocket | Words appear live | ⚠️ | Works, but it's a two-way channel and the browser has nothing more to send |
| **SSE (Server-Sent Events)** | Words appear live, starting almost instantly | ✅ | A one-way stream from server to browser over normal HTTP, exactly what's needed |

### Q4. Should the hint request go through a queue, or be a direct call?

**Context:** In our LeetCode design, submissions go through a queue so a burst of them can't overload the judge workers. It's natural to ask whether hints need the same treatment.

| Question | Answer | So… |
|---|---|---|
| Is the user sitting and waiting for it? | Yes, staring at the screen | Direct call |
| How long does it take? | A few seconds, with words streaming in | Fine to keep one connection open |
| What if it fails? | Show "Try again" | Nothing needs retrying later, so no queue |

### Q5. Do we need to save hints anywhere?

**Context:** A hint is useful only at that moment. But saving it can still help: other users may need the same hint, or we may want reports.

| Option | When it's useful |
|---|---|
| Don't save at all | Fine for a first version; the user needs it only right now |
| Keep recent hints in Redis for a few days | To reuse a hint when another user makes the same mistake (Q7) |
| Save in a DB table | If we want hint history, or reports like "which problems need the most hints" |

---

## B. Cost and limits

### Q6. How do we stop one user from spamming the Hint button?

**Context:** Every hint is a **paid** call to the AI provider. If one user, or a script, clicks 500 times, we pay for 500 calls and hints get slower for everyone else. So we need a limit, and it must be checked on the API server before we call the provider.

| Idea | In plain words | Why |
|---|---|---|
| Count hints per user | Keep a small counter per user for today; each hint adds 1 | We know how many each person has used |
| Daily limit | After 10 hints today, show "Limit reached, try tomorrow" | Caps how much one user can cost us |
| Short wait between clicks | After a hint, the button is disabled for 30 seconds | Stops rapid clicking |
| Keep the counter in Redis | Fast to check on every click, and it can reset itself at midnight | No need to hit the DB for a simple count |
| Check **before** calling the AI | Blocked clicks never reach the provider | Blocked requests cost nothing |

### Q7. Two users make the same mistake. Do we pay the AI twice?

**Context:** On popular problems, thousands of users make the same bug, like an off-by-one in Two Sum. Without a check, the API server sends the provider the same question again and again and pays every time.

| Step | In plain words | Why |
|---|---|---|
| 1 | Before calling the AI, the API server checks: have we already given a hint for this problem + this failing test + this code? | Same question → same answer |
| 2 | Yes → return the saved hint | Instant and free |
| 3 | No → ask the AI, then save its answer in Redis for a few days | The next user with this mistake gets it free |
| Catch | Two users' code is rarely exactly the same | Helps mostly for very common mistakes |

### Q8. Should every AI feature use the same AI model?

**Context:** AI providers don't sell just one model. They offer **small models** (fast, cheap, less smart) and **large models** (slow, expensive, much smarter), and the price gap can be 10–50×. We're building several AI features with very different needs, so we have to decide which feature calls which model.

| Feature | What it needs | Model | Why |
|---|---|---|---|
| Hint | A short nudge, fast, many times a day | Small | The user is waiting and this is our most frequent call; a big model would be slow and costly |
| Code review | Real reasoning: complexity, edge cases, a better approach | Large | Quality matters, and it runs in the background so slowness is fine |
| Cheating check | A quick yes/no on every contest submission | Simple rules first; small model only for suspicious ones | Huge volume, and most submissions are obviously fine |

Using one model for everything means either paying big-model prices for simple hints, or getting poor reviews from a small model.

---

## C. AI code review (medium)

### Q9. What is AI code review, and how is it different from a hint?

**Context:** After a solution is accepted, users often wonder "Is this the best way? What's the time complexity? Did I miss an edge case?" Today they have to read the discussion forum. Code review answers this automatically.

| | Hint | Code review |
|---|---|---|
| When | While stuck, before passing | After the solution is **accepted** |
| What you get | A few lines of nudge | Complexity, style, a better approach, missed edge cases |
| Time taken | A few seconds | 20–30 seconds (much more for the AI to read and write) |
| Is the user waiting? | Yes, staring at the screen | No, they can move on to the next problem |

### Q10. Review takes 20–30 seconds. Do we make the user wait on the same request?

**Context:** The simplest design is for the API server to call the AI provider and hold the browser's request open until the review comes back, just like the hint. But a review is far slower, and during a contest thousands of solutions get accepted in the last few minutes.

| Question | Answer | So… |
|---|---|---|
| Can we hold one HTTP request open for 30 s? | Possible, but it ties up the API server, and load balancers often cut long requests | Don't |
| What happens at contest end? | 10k accepted solutions → 10k slow AI calls at the same moment | We need a buffer: a queue |
| Does the user need it instantly? | No | It can arrive a bit later |

**The new design:** we add a **review queue** and a group of **review workers**. A review worker is a small separate service whose only job is to take a review job from the queue, call the AI provider and save the result.

Flow: solution accepted → API server puts a "review submission #123" job on the review queue → a free review worker takes it → calls the AI → saves the review in the DB → the browser fetches it.

### Q11. Which queue should hold the review jobs: Kafka or RabbitMQ?

**Context:** Each review is a **job**: "review submission #123" has to be done once, by any one free review worker. As soon as it's done, nobody needs that message again, and no other service cares about it. Some reviews take 10 s, some 60 s, and some fail because the AI provider errors. We need the queue that handles that kind of work best.

| What we need | RabbitMQ | Kafka | Why it matters |
|---|---|---|---|
| Any free worker takes the next job | ✅ All review workers share one queue; whoever is free grabs the next job | ⚠️ Jobs are split into partitions, and each partition is read by only one worker | Adding workers simply makes RabbitMQ faster |
| One review gets stuck for 60 s | ✅ Only that worker is busy; the others keep taking jobs | ❌ Every job behind it in that partition waits | Slow AI calls are common |
| A failed job should be tried again | ✅ Built in: the job goes back on the queue | You build it yourself | AI calls fail often |
| Jobs that keep failing go somewhere safe | ✅ Built-in "dead-letter queue" | You build it yourself | So we stop retrying forever |
| Replay old messages later | Not needed here | This is Kafka's strength | We'd pay for a feature we don't use |

**Answer: RabbitMQ.** It's the same reasoning as the YouTube transcoding jobs.

### Q12. How does the browser find out the review is ready?

**Context:** The browser got its "accepted" result and moved on. About 30 s later, a review worker saves the review in the DB. The browser has no idea that happened, so we need a way for it to find out.

| Option | Good fit? | Why |
|---|---|---|
| **Polling**: the browser asks the API server "is review #123 ready?" every 3 s | ✅ | Simple; LeetCode already does exactly this to show submission results |
| SSE | ⚠️ | Works, but keeps a connection open 30 s just to send one message |
| WebSocket | ❌ | Extra infrastructure and stateful servers for a one-time result |

### Q13. A review worker crashes, or the AI call fails. What happens to that review?

**Context:** Picture the review worker from Q10. It took the job "review submission #123" from RabbitMQ and called the AI provider, and then either the provider returned an error, or the worker machine itself crashed. We don't want that review silently lost, and we don't want to retry it forever and keep paying.

The key idea: RabbitMQ doesn't delete a job when a worker *takes* it. It waits for the worker to say **"done"** (an *ack*). If the worker disappears without saying done, RabbitMQ gives the job to another worker.

| Situation | What happens | Why |
|---|---|---|
| Normal case | Worker takes the job → calls the AI → saves the review in the DB → **then** tells RabbitMQ "done" | "Done" only after the review is safely saved |
| Worker crashes midway | It never said "done", so RabbitMQ hands the same job to another review worker | Nothing is lost |
| AI provider returns an error | Worker puts the job back and it's tried again after 1 s, then 5 s, then 30 s | Most provider errors are temporary |
| Still failing after 3 tries | Job moves to a separate "failed jobs" queue (dead-letter queue) | Stop wasting money; an engineer can look later |
| What the user sees | "Review unavailable, try later" | Honest, and their accepted submission is untouched |
| Watch out | Before saving, the worker checks "is there already a review for #123?" | If a job ever runs twice, we must not save two reviews |

---

## D. AI provider down or slow

### Q14. The AI provider is down or very slow. What does the user see?

**Context:** The AI provider is an outside company. When they have an outage, which happens, our AI features break too. The design question is how far that damage spreads into the rest of LeetCode.

| Feature | What the user sees | Why |
|---|---|---|
| Hint | After ~10 s: "Hints are unavailable right now" | Better than an endless spinner |
| Code review | "Review pending"; the jobs just wait in the review queue | The queue absorbs the outage |
| Submit, judge, leaderboard | **Work normally** | They never call the AI provider |

AI is an **add-on**, and its failure must never break the core LeetCode features.

### Q15. The provider has been failing for a minute. Should we keep calling it?

**Context:** If the provider is down, every hint request on our API server waits 10 s and then fails. Thousands of users keep clicking, so thousands of requests pile up waiting, our API server runs out of capacity, and now even *normal* pages get slow. We're harming ourselves by calling something we already know is broken.

| Idea | In plain words | Why |
|---|---|---|
| Timeout | Give up on a call after 10 s (hint) or 60 s (review) | Don't wait forever |
| Circuit breaker | If most recent calls failed, **stop calling** the provider for a while and reply "unavailable" instantly | Protects our own servers and money |
| Test again later | After ~30 s, let a few calls through; if they work, go back to normal | Recovers automatically |
| Pause the review workers | While the provider is down, the workers stop taking jobs | Jobs wait safely in the queue instead of failing into the dead-letter queue |

### Q16. Can we switch to a backup when the provider is down?

**Context:** Instead of showing "unavailable", we could keep the feature alive some other way. Each option has a price.

| Option | Good | Bad |
|---|---|---|
| A second provider as backup | Feature stays up | Answers may differ in style; two contracts to manage |
| A smaller, cheaper model | Fast and cheap | Weaker hints |
| Serve only saved hints (Q7) | Free and instant | Covers only common mistakes |
| Turn the feature off | Simple and honest | No AI until recovery |

Typical choice: for hints, try the backup, else turn the feature off. For reviews, just let them wait in the queue.

---

## E. Cheating detection (advanced)

### Q17. What counts as cheating in a contest, and why detect it?

**Context:** A contest has 100k users and a live leaderboard. A few cheaters at the top push honest users down, and the ratings stop meaning anything.

| Type | What it looks like |
|---|---|
| Copying | Two users submit almost the same code, just with renamed variables |
| Pasting AI answers | A full solution appears in seconds, in a style unlike the user's past code |
| Impossible speed | A brand-new account solves a hard problem in 2 minutes |
| Why care | Leaderboard and ratings become meaningless, and honest users leave |

### Q18. How does the cheating checker find out about each new submission?

**Context:** We add a new service, the **cheating checker**, which needs to look at every contest submission. We don't want to change the submit flow to also call it. Luckily, the leaderboard design already has a pipe that announces every new submission.

| Step | What happens | Why |
|---|---|---|
| 1 | A judge worker saves the submission in the DB | The DB is the single source of truth |
| 2 | CDC watches the DB's change log and publishes a "new submission" event to Kafka | The app doesn't have to write to two places |
| 3 | The leaderboard worker already reads these events to update Redis | Existing setup |
| 4 | The cheating checker reads the **same** events | No change to the submit flow at all |

### Q19. For these submission events, Kafka or RabbitMQ?

**Context:** This is different from the review jobs in Q11. "Submission #123 was saved" is not a job for one worker. It's an **announcement** that several services care about: the leaderboard worker, the cheating checker, and maybe analytics later. Each one needs its own copy of every announcement.

| What we need | Kafka | RabbitMQ | Why it matters |
|---|---|---|---|
| Leaderboard worker **and** cheating checker both see every event | ✅ Both just read the same topic | ⚠️ Each service needs its own copy-queue | Adding a new reader later is trivial in Kafka |
| Re-check a past contest | ✅ Events stay stored for days | ❌ Deleted once read | See Q21 |
| Fits our existing CDC pipe | ✅ It's already Kafka | Extra glue needed | Reuse what we have |

**Answer: Kafka.** So a job for one worker goes to RabbitMQ (Q11), and an announcement for many readers goes to Kafka.

### Q20. The cheating checker is slow. Does it slow down the leaderboard?

**Context:** Checking for cheating is heavy work, like comparing code against thousands of others. The leaderboard worker just adds a score, which is instant. Both read the same Kafka topic. Does the slow one hold the fast one back?

| Point | Answer | Why |
|---|---|---|
| Each reader keeps its own bookmark (offset) in Kafka | The leaderboard can be at event 9,000 while the checker is at 500 | Kafka keeps the events, so nobody waits for anyone |
| The checker falls far behind | Run more checker instances | Scale it alone, without touching the leaderboard |

### Q21. A week later we build a better detector. How do we re-check an old contest?

**Context:** Last week's contest is over. Today we deploy a smarter detector and want to run it over every submission from that contest. With RabbitMQ those messages would be gone. With Kafka they're still stored.

| Step | What happens | Why |
|---|---|---|
| 1 | Start the new detector as a new reader with its own bookmark | It doesn't disturb the existing checker |
| 2 | Move its bookmark back to the contest's start time | Kafka lets you jump to a point in time |
| 3 | It re-reads every submission from that contest | Kafka kept them (e.g. for 30 days) |
| Catch | Older than 30 days → read from the DB instead | Kafka isn't permanent storage |

### Q22. How should submission events be split across Kafka partitions?

**Context:** Kafka splits a topic into **partitions** so several machines can process it in parallel. When CDC publishes an event, a **key** on the event decides which partition it lands in, and the same key always goes to the same partition, in order. Choosing the key wrongly can overload one partition.

| Key | What happens | Good fit? |
|---|---|---|
| **userId** | All of one user's submissions land in one partition, in order, and users spread evenly | ✅ The checker sees each user's full timeline (speed, history) |
| contestId | All 100k users of a contest land in **one** partition | ❌ One overloaded partition |
| problemId | Good for comparing all solutions to a problem, but a popular problem overloads one partition | ⚠️ Do copy-checking as a separate job |

---

## F. Recommendations (advanced)

### Q23. What are "similar problem" recommendations, and what data do they need?

**Context:** A user just struggled with a dynamic programming problem: many failed attempts, then gave up. The best next step is a few problems practising the same idea, ideally a bit easier.

| Point | Answer |
|---|---|
| Example | "You struggled with this DP problem, so try these 5" |
| Data needed | Problem text and tags, plus the user's history: failed, passed, attempts |
| Where it comes from | Problems table + submission history in the DB |

### Q24. How do we find "similar" problems?

**Context:** Tags are too rough. "DP" covers hundreds of problems that feel completely different. We want problems that are similar in **meaning**, and an AI model can measure that.

| Step | In plain words | Why |
|---|---|---|
| 1 | An AI model turns each problem's text into a list of numbers (an "embedding") | Problems with similar meaning get similar numbers |
| 2 | Store those numbers in a database that can search by closeness (e.g. pgvector in Postgres) | So we can ask "which problems are closest to this one?" |
| 3 | For a given problem, take the 10 closest and remove ones the user already solved | Similar idea, not done yet |
| Size | Only ~3,000 problems, so do it once and redo only when a new problem is added | Very cheap |

### Q25. Compute recommendations live on every page load, or once a night?

**Context:** Every time a user opens the home page, we want to show their recommendations. We can calculate them right then, or calculate them in advance and just read the saved result.

| Question | Answer | So… |
|---|---|---|
| Do a user's weak areas change every second? | No, they change slowly | Once a night is enough |
| Cost | Once per user per night vs on every page visit | Nightly is far cheaper |
| Flow | A nightly job reads yesterday's submissions → picks the top 5 per user → saves them | The page just reads a saved list, instantly |
| Live touch (optional) | Right after a failed submission, show "try this easier similar problem" | Uses the saved similarity data, with no AI call |

---

## G. Wrap-up

### Q26. The full picture: which part uses which queue, and why?

**Context:** We've added four AI features to LeetCode. Each one made its own choice about queues. Putting them side by side shows the pattern.

| Part | Flow | Queue | Why |
|---|---|---|---|
| Submit → judge | API → submission queue → judge workers → Docker | SQS / RabbitMQ | A job; absorbs the contest-end spike |
| Leaderboard | DB → CDC → Kafka → leaderboard worker → Redis sorted set | **Kafka** | An announcement; replay; many readers |
| AI hint | API → AI provider, streamed to the browser with SSE | **None** | The user is waiting, and it's short |
| AI code review | API → review queue → review workers → AI provider | **RabbitMQ** | A slow job done once; retries; dead-letter queue |
| Cheating detection | Same Kafka events, its own reader | **Kafka** | Same announcement; reads at its own speed; replay |
| Recommendations | Nightly job → similarity search → saved list | None | Changes slowly |

Rule of thumb: **a job for one worker → RabbitMQ. An announcement many services care about → Kafka. The user waiting on screen → no queue.**
