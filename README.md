# Jesse McInnes

**Software Engineer & Founder at [Twin Technologies](https://twintechnologies.co/)** · Queensland, Australia

I build AI assistants and real-time messaging systems, from the React inbox to the background jobs that keep conversations in sync. I work mostly with TypeScript, Python and PostgreSQL.

## Selected engineering work

### [Reducing memory use during video uploads](https://github.com/twinagency/twin-dashboard/pull/95)

A single 512 MiB upload pushed a Node.js process to about **638 MB** in a local test. The HTTP client kept a copy of the video in case it needed to follow a redirect. I disabled redirects for those storage writes. Peak memory fell to **126–131 MB** in [tests with one and two uploads](https://github.com/twinagency/twin-dashboard/blob/4adc4d6065a26540fe5a5f43f1a327a31edeb2a6/scripts/check-creator-storage-transport.cjs).

### [Keeping inbox sync moving when a job fails](https://github.com/twinagency/twin-onlyfans-backend/pull/16)

A failed job kept jumping to the front of a PostgreSQL queue. I changed the worker to prioritise jobs with fewer attempts. The [regression test](https://github.com/twinagency/twin-onlyfans-backend/blob/0e1e4020d2a0cadf8f75080b3344df6d712051bf/service/tests/test_onlyfans_recovery_fairness_pg.py) shows two fresh jobs running before the failed job resumes from its saved position.

### [Stopping late responses from showing the wrong files](https://github.com/twinagency/twin-dashboard/pull/325)

Switching folders quickly could show one folder’s files under another’s name. I changed both React views to clear stale results, ignore late responses and retry the selected folder. [See the tests for delayed, failed and out-of-order requests.](https://github.com/twinagency/twin-dashboard/blob/b37f3d0c1273d633c795a436f881247c6e7ba5c4/scripts/check-onlyfans-vault-folder-lifecycle.cjs)

## Projects

- [Twin Dashboard](https://github.com/twinagency/twin-dashboard) · A Next.js workspace for teams managing conversations and AI assistants.
- [Twin Hotels](https://github.com/jesse98/twin-hotels) · A bilingual site with interactive hotel workflows in English and Mandarin.

---

[Contact me through Twin](mailto:contact@twinagency.co?subject=Engineering%20enquiry%20for%20Jesse) · [More dashboard work](https://github.com/twinagency/twin-dashboard/pulls?q=is%3Apr+author%3Ajesse98+is%3Amerged)
