Welcome to the product-search wiki!

# Purpose

This system is an end-to-end monorepo that provides the ability to:
- Input products
- Search for products

This monorepo provides:
- front-end web service
- backend service
- database schema and migration scripts
- infrastructure code

# Details

## Features

This supports adding of Product(s) and full-text searching for added products.

## Product definition
A Product consists of:
- Name (string, 128 max)
- Category (string, 128 max)
- SKU (string, 8-10 chars)

## Search

Support full-text search on all three Product fields.

## Roles and Permissions

This currently doesn't support roles, permissions or access control.

## Security

We do not support authentication, encryption, or safelists. Input will be sanitized for malicious input.

# Design

## RPC framework
[Twirp](https://twitchtv.github.io/twirp/docs/intro.html) and protobuf

## Front-end

The front-end will be a simple React single-page-app (SPA).