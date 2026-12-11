---
title: Configuring Analytics
description: Learn how to configure analytics within MaskSync open source and turn it off or not based on your preferences
id: analytics
hide_title: false
slug: /guides/analytics
---

## Analytics

This section details the analytics tracking MaskSync uses to learn more information about its users.

### Posthog

We use Posthog to capture usage analytics. This is helpful for us to understand how users are using MaskSync and how we can improve the product.

Today, they are only captured in a very minimal sense within MaskSync app. We have plans to also start capturing analytics in the CLI.

You can see what information is captured by checking out the [posthog-provider](https://github.com/sidneiweber/masksync/blob/main/frontend/apps/web/components/providers/posthog-provider.tsx) component that wraps each page's React components.

Analytics are used simply to get a better view into how people use MaskSync.

### Unify

Unify is similar to Posthog in that it is also used to capture user information. We send the same usage information to Unify that we send to Posthog.

You can see what information is captured by checking out the [unify-provider](https://github.com/sidneiweber/masksync/blob/main/frontend/apps/web/components/providers/unify-provider.tsx) component that wraps each page's React components.

### Disabling Analytics

Analytics are off by default and no analytics keys ship with the app. To turn them on, set `NEOSYNC_ANALYTICS_ENABLED=true` and provide your own `POSTHOG_KEY`.

To fully disable analytics, set the `NEOSYNC_ANALYTICS_ENABLED=false` environment variable on the frontend (and eventually CLI, backend).
All analytics are keyed off of this environment variable to make it easy to disable.

One can also disable analytics by removing the `POSTHOG_KEY` and `KOALA_KEY`.
