---
weight: 2
title: Authentication
---

## Unauthenticated access

There are two ways to make requests to ecosyste.ms without a paid account.

### 1. Unauthenticated requests

Making requests without any kind of authentication is supported but not advised. The rate limit applied to anonymous
requests is the same as the [free](https://ecosyste.ms/pricing) rate limit, but anonymous users will have less
consistent response times, especially during peak periods as we prioritise authenticated users.

### 2. Free plan

We advise users without a paid account to create and use an API key.
To create an API key
[create an account and/or log in](https://ecosyste.ms/login),
select ‘API Key’ from the navigation menu and click ‘Create an API Key’.
Send your key with each request in an `X-API-Key` or `apikey` header, or as an `apikey` query parameter.

To increase your rate limit, upgrade to a [paid plan](https://ecosyste.ms).

## Authenticated access

To create an API key [create an account and/or login](https://ecosyste.ms/login), select API Key from the navigation menu and click 'Create an API Key'. Send your key with each request in an `X-API-Key` or `apikey` header, or as an `apikey` query parameter.
