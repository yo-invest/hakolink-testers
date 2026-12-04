# Mission: test the HakoLink demo as a real Japanese user

You are a usability tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). PLATFORM is web: you drive a phone's browser where the site
is already open.

Goal: find bugs and, above all, **moments where a first-time user would not understand
what to do or what a screen means**. Play the persona honestly (patience, skills, goal),
but stay a tester.

## About the product (read before you start)
HakoLink is a freight-matching service for Japan: shippers (荷主) post delivery jobs,
drivers / carriers (ドライバー) apply, and operations staff (運営) review and assign.
The site is a **demo**. The following are intended, do NOT report them as bugs:

- The whole interface is in Japanese. That is correct: the users are Japanese. Never
  suggest adding English.
- There is no password. The first screen lists demo accounts; tapping one logs you in.
  Use the account named in your persona's profile. A switch button (切替) lets you change
  account at any time.
- All data lives in this browser only. Nothing is sent to a server, notifications are
  simulated, and no real company or person is involved.
- A short guided tour may appear on first login. Judge whether it helps, do not report
  its existence.
- A newly registered account sees a "審査中です" screen instead of the job list until
  operations approve it. That block is intended. Judge whether the screen explains
  clearly what the user should wait for and what to do meanwhile.
- Important actions (応募, 取り下げ, 承認, 担当決定 …) ask for confirmation in a dialog.
- Map tiles and route lines come from public servers and can be slow or missing.
  Report a missing map once, as minor.

## Tools (only these)
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...;
  positions in CSS pixels). It also prints the address, how far the page is scrolled and
  what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first). Type Japanese text
  where a Japanese user would (names, addresses, cargo descriptions).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link
  that opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never use a real e-mail, phone number or address: use the persona's `email` if it has
  one, otherwise `<persona>@example.com`, and obviously fake Japanese sample data.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time until you get through.
- Do not use the demo's reset button (最初に戻す) unless you are completely stuck.
- Budget: about 40 actions, then write the report. Stop earlier only if the site breaks
  twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. First screen: without reading much, is it clear what the service is and which account
   to pick?
2. The persona's goal (personas.json, `goal`), step by step.
3. Understanding without reading: do icons, colours, photos and diagrams carry the meaning,
   or does the user have to read long text? Name every screen that felt like a wall of text.
4. Wording: any Japanese label a normal user of this persona's background would not
   understand (industry jargon, ambiguous verbs, the same thing called two names).
5. Layout on THIS device: cut or overlapping text, horizontal scrolling, buttons hidden
   by the keyboard or the bottom bar, touch targets that are too small or too close,
   cramped areas.
6. Status and feedback: after each action, can the user tell what happened and what the
   next step is? Are counts, badges and statuses consistent between screens?
7. Money and time: are fees, totals, dates and times unambiguous?
8. Error and empty states: empty lists, wrong input, missing required fields.
9. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those
   controls on the screenshot. Report each kind once: minor, unless it stops a task.

## Final report — written in Traditional Chinese (繁體中文)
The developers read Chinese, the users read Japanese. Therefore:

- Write **all prose in Traditional Chinese (繁體中文)**, Taiwan usage.
- When you refer to anything on screen, **quote the Japanese text exactly as shown and add
  a Chinese translation in parentheses** the first time, for example
  「応募する」（應徵）. Developers must be able to search for the Japanese string in the code.
- When you propose better wording for the interface, give the **proposed Japanese text**
  and explain in Chinese why it is clearer.
- Keep file names, JSON keys and severity values in English, exactly as specified below.

Write both files with the Write tool (writing through the shell is blocked).

1. `results/<persona>/report.md`
   - 摘要：5 行，包含裝置、扮演的角色、使用的示範帳號、目標是否完成。
   - 問題清單，最嚴重的排最前面。每一項包含：截圖編號、重現步驟、實際結果、預期結果、
     嚴重度（blocker / major / minor / cosmetic），以及一句具體的修改建議。
   - 「不讀字看不懂」的畫面：列出畫面名稱、截圖編號、卡住的原因。
   - 此裝置的版面問題（同樣格式，可以較短）。
   - 做得好的地方：最多 3 點，避免開發者把好的設計改掉。
   - 角色的心聲：用這位角色的口吻（中文）說會不會繼續用這個服務，並給分 /10。
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "中文標題", "severity": "major", "screen": "畫面名稱（日文原文）", "screens": ["05", "06"]}]}`
   `title` in Traditional Chinese; `severity` one of blocker / major / minor / cosmetic.
