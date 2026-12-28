<img src=".github/assets/instruments.svg" width="100%" alt="Rahul Soni. A crescent, a contactless tag and a timer." />

I’m **Rahul Soni**. I build Android apps and web tools for tracking a cycle, protecting time to focus and getting through a course.

I like the parts of a product you notice on the second visit. Did it keep your place? Can you correct yesterday’s entry without losing what you added today?

## [Luna](https://github.com/rahul100ni/Luna)

A cycle companion for Android. You can start without an account, record just what you know and come back to a calendar that distinguishes recorded dates from estimates.

Say you mention a headache in chat, add a note while Luna replies and then tap **Undo** in chat. The note should still be there. [See how I test that](https://github.com/rahul100ni/Luna/blob/v1.2.24.2/test/v12241_blockers_regression_test.dart#L317-L375).

I use Flutter, Riverpod and SQLite for Luna. When two phones edit the same day, a [merge planner](https://github.com/rahul100ni/Luna/blob/v1.2.24.2/lib/core/services/vault_merge_planner.dart) compares the records field by field.

[Get Luna for Android](https://github.com/rahul100ni/Luna/releases/latest) · [Browse the source](https://github.com/rahul100ni/Luna/tree/v1.2.24.2)

## Other projects

**[Tether](https://github.com/rahul100ni/Tether)** · Kotlin, Android<br>I adapted an existing app blocker so a physical NFC tag can be part of a focus routine, with scheduled sessions and temporary breaks.

**[Course Tracker](https://github.com/rahul100ni/Course-Tracker)** · React, JavaScript<br>A lecture list with a stopwatch. Open the same course in two tabs and the tabs coordinate which one runs the timer. [Open the tracker](https://algorithms-iota.vercel.app/)

**[EduMate](https://github.com/rahul100ni/Edumate)** · React, TypeScript<br>A study workspace that brings notes, tasks and focus sessions together. Session history stays in the browser so you can look back at how you spent your study time. [Try EduMate](https://edumate-five.vercel.app/)

---

[Email me](mailto:khaufnaak.kalakaar@gmail.com) · [All repositories](https://github.com/rahul100ni?tab=repositories)
