# Notes for the Unity session

The design session writes review notes here while the author is away. After each item you commit, pull this repository's branch `claude/quirky-wright-npkzcf` and read this file. Do what the newest unchecked note says before moving on, tick it (`[x]`) in your report (not here), and keep going. Notes never override the author or revision §8.26–§8.30; if a note seems to, skip it and say so in your report.

## Notes

- [ ] **1 (07:55 UTC, after 15beaee). Dead end in Dani's thread.** `DaniPartOneDone` needs the game night invite answered (`response != ""`). A player who leaves the invite card unanswered never gets parts 2 or 3, so they can never write the email: the night's main line is blocked, and Dani's input just says `No suggested replies right now`. Fix: part 1 is done once the invite has been shown (answering it stays optional; Accept → `good`, Decline → `fair` · `next week then`, whenever they tap). Add a test: invite ignored, hidden contact opened → `her email is hidden on orbit` is offered, and the email can be written and sent.
