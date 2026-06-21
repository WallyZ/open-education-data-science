# TODO

The foundational data science program now follows the suite content-repo format and is ready for ingestion. Remaining work expands depth, labs, and media production.

## Foundation

- [x] Upgrade manifest to the full suite content-repo path contract. <!-- ms:evidence id=ds-manifest path=content-repo.json strings=complete-delivery-ready,generatedLectures,misconceptions -->
- [x] Add DS-101 course object with objectives, weekly plan, practice, essays, tests, projects, accessibility, remediation, and external source links. <!-- ms:evidence id=ds-course path=study-plans/courses/DS-101-data-science-evidence-and-modeling.md strings=Learning Outcomes,Weekly Plan,External Source Links -->
- [x] Add source shelf, delivery/progress guide, objective index, misconception library, assessment bank, learner fixtures, and lecture metadata. <!-- ms:evidence id=ds-support path=resources/reading-library.md;resources/course-delivery-practice-and-progress-guide.md;objectives/data-science-objectives.md;assessments/data-science-assessment-bank.md;misconceptions/misconceptions.md strings=no hidden testing,essay,adaptive -->
- [x] Add local verifier and pass `.\scripts\codex-verify.ps1`. <!-- ms:evidence id=ds-verify path=scripts/codex-verify.ps1 strings=complete-delivery-ready,External Source Links,errorCount -->

## Next Production Work

- [ ] Produce archived lecture media for DS-101 with checksums and publish-gate review. <!-- ms:evidence id=ds-media path=generated-lectures/intro-foundations strings=checksum,publish,operator --> <!-- ms:meta priority=p2 owner=@owner stale-days=30 automation-level=assisted human-checkpoint=review rollout-scope=single validation-profile=cloud safe-autofix=review updated=2026-06-21 -->
- [ ] Add dedicated courses for statistics, machine learning, data engineering, experiment design, visualization, and responsible AI. <!-- ms:evidence id=ds-expansion path=study-plans/courses strings=statistics,machine learning,data engineering,experiment,visualization,responsible AI --> <!-- ms:meta priority=p3 owner=@owner stale-days=45 automation-level=assisted human-checkpoint=review rollout-scope=single validation-profile=cloud safe-autofix=review updated=2026-06-21 -->
