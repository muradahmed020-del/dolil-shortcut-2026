# Security Specification — Online Saved Deeds (`/savedDeeds/{docId}` & Legacy `/latestDeeds/{userId}`)

## 1. Data Invariants
1. **Strict Ownership Per User**:
   - `/savedDeeds/{docId}` documents belong strictly to `ownerId == request.auth.uid` (and the app retains at most the 5 most recent deeds per user).
   - `/latestDeeds/{userId}` (legacy single slot) belongs strictly to `userId == request.auth.uid`.
2. **Verified Authentication Required**: Unauthenticated users and users with unverified emails (`request.auth.token.email_verified != true`) are denied all read, write, and delete operations.
3. **Zero Cross-User Access & Query Enforcement**:
   - On `/savedDeeds/{docId}`, `allow list` strictly requires `isSignedIn() && resource.data.ownerId == request.auth.uid` so queries without `where('ownerId', '==', uid)` are rejected at the rule level. `allow get` strictly checks `existing().ownerId == request.auth.uid`.
   - On `/latestDeeds/{userId}`, `allow list: if false` and `allow get` requires `request.auth.uid == userId`.
4. **Strict Field Allowlist & Type/Size Bounds**: No extra ("shadow") keys are permitted at top level or inside `deed`. All string, number, list, and map fields enforce explicit bounds.
5. **Immutable Identity, Referential & Temporal Integrity**: `ownerId` must equal `request.auth.uid` on create and remain unchanged on update. `deedId` must equal `deed.id`. `createdAt` must equal `request.time` on create and remain immutable on update. `updatedAt` must equal `request.time` on every create and update.

## 2. The "Dirty Dozen" Adversarial Payloads (All Must Result in `PERMISSION_DENIED`)
1. **Unauthenticated Write**: Creating `/savedDeeds/user1__deed1` with `request.auth == null`.
2. **Unverified Email Write**: Creating `/savedDeeds/user1__deed1` with `email_verified: false`.
3. **Cross-User Spoofed Update**: User `attacker` trying to `update` or `delete` victim's `/savedDeeds/victim__deed1`.
4. **Cross-User Read**: User `attacker` trying to `get` `/savedDeeds/victim__deed1`.
5. **Unfiltered Collection Scraping**: Authenticated user running `list` on `/savedDeeds` without `where('ownerId', '==', request.auth.uid)`.
6. **Spoofed `ownerId` Field**: User `attacker` writing `/savedDeeds/attacker__deed1` with `ownerId: "victim"`.
7. **Shadow Field Injection**: Valid payload plus `"isAdmin": true` or `"extraNote": "ghost"`.
8. **Client-Spoofed Timestamp on Create**: Writing `createdAt: "2020-01-01T00:00:00Z"` instead of `request.time`.
9. **Mutating `createdAt` or `ownerId` on Update**: Updating `createdAt` to `request.time` or changing `ownerId`.
10. **Path ID Poisoning**: Targeting `/savedDeeds/invalid$id!with*badchars` or >128 chars.
11. **Oversized `directEditPages` Array / Unbounded String**: Sending `directEditPages` with >40 entries or `title` > 300 chars or `remarks` > 20,000 chars.
12. **Native Type Poisoning**: Sending `deed` as a JSON string (`"{\"id\":\"1\"}"`) instead of a native Map, or `draftingDurationMs` as a negative number or string.
