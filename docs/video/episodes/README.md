# Episode bank (ranked)

Ranked by: proof already published (no new work), fit with the claim ("the engineer who
evaluates"), proven format (LinkedIn audit Nov 14, 2026), and how few open decisions it depends on.
Every number below is printed on the linked page today. Episode issues are filed only for
episodes Brahim approves to produce.

| Rank | Episode | Format | Hook (frame 1) | Stake / number | Turn (proof moment) | Payoff | CTA | Platform, language | Why it ranks here | Needs |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **01 Dark-mode boarding pass** | F3 | "My boarding pass wouldn't scan." | late, at security, sent back to check-in | dark mode = light bars on dark; the reader expects dark on light | one switch to light mode, it beeps, flight kept | "Why readers need a foreground-colour setting" | LinkedIn EN, IG EN, FB FR | his best post ever (1,682 impressions) as a machine-vision story people forward | none |
| 2 | 02 The K-Means loop | F2 | "This input makes scikit-learn loop forever." | an infinite loop in a library millions use | the empty-cluster handling; issue #28055 | fix #28165 shipped in 1.4.1 (Feb 2024) | the write-up | LinkedIn EN, X EN | open-source proof, Act 2 | none |
| 3 | 03 Seven in ten rain calls | F1 | "7 in 10 rain forecasts were false alarms." | 30 days of Montréal forecasts | graded against the station next door | temperature 1.3 °C off a day ahead | the study | LinkedIn EN, FB FR, IG EN | evaluation as a habit ("the engineer who evaluates") | none |
| 4 | 04 Transit or car | F1 | "61 minutes by transit, 45 by car." | 1,960 timed trips | the river crossing costs +18 min | transit keeps up on 23% of weekday trips | the map | IG EN, FB FR, LinkedIn EN | data study, local audience | none |
| 5 | 05 How Big Tech posts | F1 | "I read 2,585 posts from 99 Big Tech companies." | 30 days | when and what they post | five lessons | the study | LinkedIn EN | reaches the engineers at the companies it studies | none |
| 6 | 06 Hydro-Québec outages | F1 | "6,437 outages in two months." | ETA accuracy | graded the public feed | regional reliability map | the study | FB FR, LinkedIn EN | data study, winter timing | none |
| 7 | 07 Two ellipses | F3 | "Where do two rotated ellipses cross?" | a quartic | Ferrari's method | exact solution, interactive | the article | LinkedIn EN, X EN | math + C++ depth | none |
| 8 | 08 A chatbot over pool schedules | F2 | "The pool schedule PDF that nobody can read." | one file per pool | RAG with LlamaIndex, answers with a link to the source | a cited answer | the article | LinkedIn EN | Act 3 (Gen AI) proof | none |
| 9 | 09 Algiers to Montréal | F4 | "Ranked 5th of 1,400. Then I started over." | ENP Algiers 17.5/20 → Polytechnique 3.87/4 | aperture match cut, Algiers → Montréal | the resume page | the resume | IG EN/FR, FB Darija, LinkedIn EN | the whole arc in 30 s | D2 |
| 10 | 10 Day-self, night-self | F5 | "By day I write C++. By night I grade the weather." | hours, not secrets | the night-self publishes the measurement | one study live | ibraverse.ca | IG EN, FB FR | shows the habit behind the proof | D1 |

Community voice (F6) waits for a real question in comments; none is filed here.

## Recommended episode 01

**Dark-mode boarding pass.** It needs no decision, the proof page and its two real screenshots
already exist (`content/tech/barcode-flight/`), the story is a past trip (no routine, no real-time
location), it uses no employer material once the line naming a product from his job is dropped, and it is
his best-performing story format. Full pack: `01-dark-mode-boarding-pass/`.
