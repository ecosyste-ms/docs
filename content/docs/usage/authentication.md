---
weight: 2
title: Authentication
---

## Unauthenticated access

While anonymous use is supported it is not advised.

The rate limit applied to anonymous requests is the same as the free rate limit (see [Pricing](https://ecosyste.ms/pricing)). Anonymous users will have less consistent response times, especially during peak periods as we prioritise authenticated users.

To increase your rate limit upgrade to a [paid plan](https://ecosyste.ms/pricing).

## Authenticated access

To create an API key [create an account and/or login](https://ecosyste.ms/login), select API Key from the navigation menu and click 'Create an API Key'. Send your key with each request in an `X-API-Key` or `apikey` header, or as an `apikey` query parameter.