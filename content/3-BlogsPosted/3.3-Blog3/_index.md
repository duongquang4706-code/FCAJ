---
title: "Blog 3 - Private S3 + CloudFront: five 403s and three traps when the API shares the domain"
date: 2026-11-28
weight: 3
chapter: false
---

# Blog 3: Private S3 + CloudFront: five 403s and three traps when the API shares the domain

### Post

- **Community:** AWS Study Group VN (Facebook)
- **Published:** 28/11/2026
- [**Link:**](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352385302193095)

### Summary

- Five 403s when moving a static site to private S3: missing `index.html` rewrite, function stages, `s3 sync` metadata, invalidation, OAC endpoint.
- Three traps when the API and images join the same distribution: Host header, `/notes` path collision, signed cookies.
- Fixes with real commands and function code.
- A header-based diagnosis table: `x-amz-cf-id` is CloudFront, `x-amzn-*` is API Gateway, `Server: AmazonS3` is S3.
- Lessons: adding an origin does not close the old path; `no-cache` is not enough if the cache policy has Minimum TTL > 0.

### What I learned

- AccessDenied says nothing; check layer by layer.
- Response headers reveal which layer failed.
- OAC, caching and functions are the easiest things to get wrong when building CloudFront by hand.
