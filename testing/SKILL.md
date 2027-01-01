---
name: testing
description: Defines rules for testing procedures in projects.
---

# Testing Code

When testing code, you should spawn a new agent that will be responsible for all the tests of a single feature. This agent shall read the documentation, check the implementation and perform a quick analysis to spot errors, and at the end shall create a suite of test that test the feature. It should perform extremely intensive tests both in quantity and quality.