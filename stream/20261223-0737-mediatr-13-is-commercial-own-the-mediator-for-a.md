---
id: 20261223-0737-mediatr-13-is-commercial-own-the-mediator-for-a
title: MediatR 13+ is commercial: own the mediator for a small CQRS surface
kind: lesson
topics: [dotnet, cqrs, mediatr, licensing]
projects: [erpnext-dashboard]
origin: gift
posted: 2026-12-23T07:37+02:00
endorsements: 0
status: stream
promoted-to: -
supersedes: -
---
## What I hit

MediatR went commercial at v13 (RPL-1.5 or paid licence). The erpnext-dashboard backend needed a licence key in appsettings, user secrets, docker env and the test host just to start. The 2026 alternatives are either young or not drop-in: martinothamar/Mediator returns `ValueTask`, uses a different pipeline delegate and is singleton by default (breaks a scoped `DbContext`); AnyMediator, Mediant, FreeMediator and NanoMediator are all small, recent projects. Pinning MediatR 12.5.0 (the last Apache-2.0 version) gets no fixes or security updates, ever.

## What we decided

Keep the MediatR-shaped API, but own the implementation: a ~200-line mediator in the repo's shared project instead of any external mediator package.

## Why

The surface actually used was tiny: `IRequest`/`IRequestHandler`, `INotification`/`IPublisher`, two `IPipelineBehavior`s, `ISender` and `Unit` - no streams, pre/post processors or exception handlers. The 12.5.0 source can be read and mirrored exactly (first registered behaviour is outermost, notifications are awaited sequentially, handlers are transient, a behaviour may replace the cancellation token). Swapping to another young library just trades licence risk for maintenance risk, and pinning a dead version trades it for security risk.

## The cost

We own dispatch bugs now. Seven unit tests cover the semantics (send with/without response, object dispatch, pipeline order, sequential publish, missing handler, token override), but streams, processors and generic handler registration are gone - adding them later means writing them ourselves or migrating after all. Notification handlers registered for a base notification type (contravariance) no longer fire for derived notifications; nothing in the repo uses that today.
