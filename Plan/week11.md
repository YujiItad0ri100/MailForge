# Week 11: Attachments

**Exit check:** Files work in internal, inbound and outbound mail.

## Day 1: Design
- **Build:** Lifecycle, limits, ownership.
- **How:** Threats: path traversal, fake MIME type, orphan files.
- **Test:** Review.
- **Done when:** ADR written.

## Day 2: Storage
- **Build:** SeaweedFS S3 gateway behind `BlobStore`.
- **How:** `attachments(id,owner_id,message_id,draft_id,object_key,filename,mime,size,sha256)`; random keys.
- **Test:** Put, get, delete.
- **Done when:** Adapter tested.

## Day 3: Upload
- **Build:** Stream into a draft.
- **How:** Enforce size and count while streaming.
- **Test:** Oversize, interrupted.
- **Done when:** No row without a stored object.

## Day 4: Download
- **Build:** Authorized streaming.
- **How:** `Content-Disposition: attachment`, `nosniff`.
- **Test:** Foreign user 404.
- **Done when:** Access enforced.

## Day 5: SMTP
- **Build:** Inbound and outbound attachments; move raw MIME to storage.
- **How:** Store objects before commit, else 451. Stream into outbound MIME.
- **Test:** Checksums after round trip.
- **Done when:** Files survive intact.

## Day 6: Cleanup and UI
- **Build:** Orphan job; progress and remove in UI.
- **How:** Delete only unreferenced objects older than 24 h.
- **Test:** Shared file survives one delete.
- **Done when:** No leaks.

## Day 7: Failures
- **Build:** Stop storage during upload, send, receive.
- **How:** Add to chaos.
- **Test:** Run.
- **Done when:** Never claims false success.
