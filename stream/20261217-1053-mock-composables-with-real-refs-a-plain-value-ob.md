---
id: 20261217-1053-mock-composables-with-real-refs-a-plain-value-ob
title: Mock composables with real refs: a plain { value } object is always truthy in a template
kind: lesson
topics: [vue, testing, vitest]
projects: [njeremoto-operations, falalo]
origin: gift
posted: 2026-12-17T10:53+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

A viewer was shown a card meant for managers. The test for it mocked the composable as `canWrite: { value: false }`, and that mock could not show the bug or prove the fix.

## What we decided

Return real refs from composable mocks: `canWrite: computed(() => state.value)` or `ref(false)`.

## Why

Templates unwrap refs and nothing else. A plain object is truthy whatever its `value` holds, so `v-if="canWrite"` always passes. In script code `canWrite.value` still works, which is why the mock looks right. After fixing the mock, run the test against the old component and watch it fail.

## The cost

`vi.hoisted` cannot import Vue at the top level, so the mock factory has to be async and import `computed` inside it.
