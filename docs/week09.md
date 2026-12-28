# Week 9 — Attachments and MIME Safety

**Goal:** Add reliable attachment handling without storing large binary payloads in PostgreSQL. MinIO is the local S3-compatible object store; PostgreSQL remains authoritative for attachment metadata and ownership.

**Time budget:** ~20 hours, solo.

## Exit Criteria
- Attachment metadata is linked to messages and authorized mailbox owners.
- Uploads enforce size limits and validate content rather than trusting filenames or client-supplied MIME types.
- Object bytes live in MinIO; PostgreSQL stores object key, size, checksum, media type, and lifecycle state.
- Downloads require mailbox authorization and do not expose object-store credentials.
- Partial upload, database failure, and object-store failure cases are recoverable and tested.
- Tests cover unauthorized access, malformed metadata, oversized files, checksum mismatch, and cleanup.

## Intentionally Out of Scope
- Production malware scanning guarantees.
- Public presigned URLs without an expiry and authorization policy.
- Storing attachment bytes directly in PostgreSQL.
- Complex file preview/conversion pipelines.

## Day-by-Day Plan

### Day 1 — Lifecycle and Threat Model (~3 hours)
- Define attachment lifecycle states and transitions.
- Define ownership and authorization for sender, recipient, and mailbox copies.
- Threat-model path traversal, spoofed MIME, oversized payloads, archive bombs, key guessing, and orphaned objects.
- Decide whether uploads are staged against drafts or existing messages.
- Write API contracts and failure behavior.
**Done when:** Lifecycle, authorization matrix, limits, and failure semantics are documented.

### Day 2 — MinIO Infrastructure (~3 hours)
- Add MinIO to Docker Compose with persistent development storage and a health check.
- Configure bucket creation and least-privilege application credentials via environment variables.
- Validate startup and behavior when MinIO is unavailable.
- Keep secrets out of source control and logs.
- Document setup and reset commands.
**Done when:** A clean environment starts MinIO and the application can perform an authenticated object write/read.

### Day 3 — Schema and Storage Adapter (~3 hours)
- Add attachment metadata migration with foreign keys, unique object keys, size, checksum, detected media type, and lifecycle state.
- Define transaction boundaries; PostgreSQL and object storage do not share an atomic transaction.
- Implement an object-storage adapter behind an application interface.
- Generate opaque object keys; never derive storage paths from user filenames.
- Test put, get, delete, and failure mapping.
**Done when:** Metadata constraints and adapter behavior are independently tested.

### Day 4 — Upload and Validation (~3.5 hours)
- Implement authenticated upload for drafts or composition.
- Enforce request and per-file size limits.
- Inspect file signatures/content where practical; treat extensions and declared MIME types as untrusted.
- Calculate and persist a checksum.
- Ensure failed writes cannot be marked stored or attached.
- Test empty, oversized, malformed, mismatched, and interrupted uploads.
**Done when:** Only validated, completely stored objects become attachable.

### Day 5 — Message Integration and Downloads (~3 hours)
- Link stored attachments to messages transactionally.
- Enforce sender/recipient authorization on metadata and download endpoints.
- Stream downloads with safe Content-Disposition and validated media type.
- Avoid leaking object-store endpoints, credentials, or cross-user existence information.
- Test sender, recipient, unrelated user, deleted message, and deleted attachment access.
**Done when:** Authorized users can download attachments and unrelated users cannot.

### Day 6 — Cleanup and Failure Recovery (~3 hours)
- Handle upload success followed by database failure using compensation or reconciliation.
- Detect metadata referencing missing objects and objects with no metadata.
- Add bounded cleanup jobs with observable, safe retries.
- Test MinIO outage/restart, interrupted upload, duplicate request, and cleanup retry.
- Document the non-atomic storage boundary.
**Done when:** Orphan and missing-object scenarios are detectable and recoverable.

### Day 7 — Integration and Documentation (~1.5 hours)
- Run unit, API, database, and end-to-end attachment tests.
- Update API docs, architecture diagram, environment example, and README.
- Record limits, allowed types, checksum algorithm, retention, and risks.
- Review logs for filenames, content, tokens, and sensitive data.
- Commit verified changes.
**Done when:** Another developer can configure MinIO, upload, send, retrieve, and test an attachment.

## Deliverables
- [ ] MinIO Compose service, persistent volume, and health check.
- [ ] Attachment metadata migration and constraints.
- [ ] Object-storage adapter and validated configuration.
- [ ] Authenticated upload and download endpoints.
- [ ] MIME/content validation, limits, and checksums.
- [ ] Authorization and failure-path tests.
- [ ] Orphan/missing-object reconciliation.
- [ ] Updated architecture and API documentation.

## Week 10 Preview
Add authenticated WebSocket notifications while keeping PostgreSQL as the source of truth. Clients must recover after disconnects and missed events.
