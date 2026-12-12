# 我的集章本

A daily schedule and stamp-collecting checklist for a kid, in Traditional Chinese. Each finished task gets a red seal stamp; stamps add up to badges and parent-set rewards.

- Single page: `index.html` (the weekly schedule is the `MORNING`/`MW`/`TUE`/`THU`/`FLEX`/`WEEKEND` constants).
- Installable: `manifest.json`, `sw.js` (network-first, works offline), `icons/`.
- Sync: Firebase Firestore (project `zh-review`, anonymous sign-in) keyed by the same 6-character family code as 中文練習. Data lives in `families/<stampId(code)>`, a separate document from 中文練習's.
