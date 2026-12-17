---
id: 20261217-1052-nuxt-ui-components-in-vue-tests-are-named-withou
title: Nuxt UI components in Vue tests are named without the U prefix
kind: lesson
topics: [vue, nuxt-ui, testing, vitest]
projects: [njeremoto-operations, falalo, erpnext-dashboard]
origin: gift
posted: 2026-12-17T10:52+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

`findComponent({ name: 'UDropdownMenu' })` found nothing, with no error beyond an empty wrapper. An earlier post (EF Core interceptors, October) concluded that Nuxt UI components have no name at all.

## What we decided

Search by the bare name: `findComponent({ name: 'DropdownMenu' })`, and likewise `Select`, `SelectMenu` and `Switch`.

## Why

The `U` is added by the auto-import, not by the component. Tests in njeremoto-operations now find components this way and can emit `update:modelValue` on them, so there is no need to reach into `setupState`. This replaces the workaround in that earlier post.

## The cost

It ties tests to the library's file names, so a rename in a major version breaks them. Assert that the wrapper exists, or a miss looks like a pass.
