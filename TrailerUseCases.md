_This page documents use cases for trailers -- not strictly a HTTP extension, since they're already defined, but poorly supported._

## ETags for dynamic content

A server that generates dynamic content may not be able to assign ETags (and other caching metadata) until the response is complete. For example, an ESI implementation might want to send an ETag without buffering the response. If client caches were to respect ETags and other caching metadata sent in trailers, they would not need to buffer.

(this use case has been brought up by Varnish users)

## Content Signatures

Again, putting a signature in the trailers allows servers to avoid buffering content.

