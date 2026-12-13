# Revenue statistics contract (P15)

Agreed implementation contract, 2026-12-13. This API adds backend support; the landlord dashboard UI is a separate task.

- `GET /api/v1/statistics/revenue`, landlord only. Identity comes from the verified JWT. A supplied building must belong to the landlord, otherwise 403 (including unknown IDs).
- `from` and `to` are either both supplied or both omitted. Omission selects six invoice periods ending in the current month in Vietnam (UTC+7). Inclusive range, at most 24 months, valid years 0001-9999.
- `debtPeriod` defaults to `to` and must be in the selected range. `debtPage` defaults to 1; `debtPageSize` defaults to 20, maximum 100.
- Only non-deleted `issued` invoices are counted, scoped through their contract and building owner. Pending, void and legacy paid invoices are excluded. Historical invoices survive soft deletion of a room/contract/building; archived owned buildings can still be selected.
- Group by invoice period, not receipt date. Empty periods are included. All VND amounts are integer decimal strings.
- `issuedTotal` is invoice face value. `collectedAmount` is allocations plus signed adjustments before refunds. `refundedAmount` is declared excess refunds. `netCollectedAmount = collectedAmount - refundedAmount`, including unrefunded excess (UI label: collected after refunds). `outstandingAmount` sums `max(total-collected, 0)` per invoice. `excessAmount` sums `max(collected-total-refunded, 0)` per invoice. Do not offset another invoice's debt with excess.
- `unpaidCount`, `partialCount`, `paidCount` partition the invoices, following Payment's calculator (`collected >= total` checked first). `overpaidCount` is a subset of paid with unrefunded excess > 0.
- Debts contain unpaid and partial invoices in `debtPeriod`, sorted by outstanding descending then invoice UUID ascending, with offset pagination.
- Tenancy reads `GET /internal/payments/invoice-collections?invoiceIds=<comma-separated UUIDs>` directly through the internal HTTP client. Payment returns `{items: [{invoiceId, collectedAmount, refundedAmount}]}` in the standard response envelope. No callback to Tenancy and no cross-database joins. Maximum 100 submitted IDs (duplicates normalized and removed); every requested ID returns totals, including zero totals for IDs without ledger entries. The service token is mandatory; this route is outside `/api/v1` and is never routed publicly. Only Tenancy's authorized invoice IDs are submitted.
- Ledger and refund totals are aggregated separately and joined to the requested IDs in one SQL snapshot per batch. Multiple batches do not promise a global snapshot across services.
- If any Payment batch fails, times out, or has missing/duplicate/unexpected/malformed items, the whole collection portion is unavailable. Return HTTP 200 with `collectionUnavailable: true`; preserve period invoice counts/issued totals; set collection amounts/counts and `debts` to null. Never use partial totals or missing rows as zero. If no invoices exist, no Payment call is required and all periods have available zero values.
- Gateway routes `/statistics` to Tenancy, with no new public authentication rule.
- Validation follows the existing error envelope: 422 `VALIDATION_FAILED` for invalid ranges/pagination/batch IDs, `INVALID_UUID` for a malformed public `buildingId`, and `UNEXPECTED_FIELD` for unrecognized query fields. Internal authentication errors return 401. The internal success code is `INVOICE_COLLECTIONS_FETCHED`.

## Deployment and verification

Deploy Payment before Tenancy, then gateway. No database migration is required. Local verification covers the agreed arithmetic, exact large sums, periods/pagination, owner/status SQL filtering, batch SQL with multiple receipt/refund rows, protected internal HTTP, public role/ownership validation, real internal HTTP failures (missing items, timeout and stopped peer), and gateway proxy forwarding. The landlord UI and staging deployment are outside this change.

Example: invoice totals 3,000,000 / 2,500,000 / 2,000,000; collections 3,000,000 / 1,000,000 / 2,300,000; refunds 0 / 0 / 300,000. Issued 7,500,000; collected 6,300,000; refunded 300,000; net collected 6,000,000; outstanding 1,500,000; paid 2, partial 1, unpaid 0, overpaid 0.
