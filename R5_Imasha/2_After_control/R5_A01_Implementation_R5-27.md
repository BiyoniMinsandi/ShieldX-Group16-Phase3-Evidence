# R5 implementation

Branch `r5-booking-payment-integrity` at `24b824e` was compared with `639aacb`. All 21 changed files match the source manifest after normalizing line endings. The short source identifier in the test reports is the SHA-256 prefix of R5_source_SHA256.txt.

## Files changed

- `app/(guest)/booking/page.tsx`
- `app/(guest)/booking/success/page.tsx`
- `app/api/admin/financials/export/route.ts`
- `app/api/admin/guests/[id]/route.ts`
- `app/api/admin/notifications/route.ts`
- `app/api/admin/reservations/[id]/route.ts`
- `app/api/admin/search/route.ts`
- `app/api/bookings/route.ts`
- `app/api/bookings/status/route.ts`
- `app/api/payments/payhere/checkout/route.ts`
- `app/api/payments/payhere/notify/route.ts`
- `lib/admin-actions.ts`
- `lib/admin-auth.ts`
- `lib/booking-access.ts`
- `lib/email.ts`
- `lib/payhere-refund.ts`
- `lib/payhere.ts`
- `prisma/migrations/20261215000000_secure_payhere_orders/migration.sql`
- `prisma/schema.prisma`
- `tests/r5-payhere.test.ts`
- `tsconfig.json`

## Key excerpts

**lib/booking-access.ts**

```
const claims = jwt.verify(token, bookingAccessKey(), { algorithms: ['HS256'], audience });
```

**app/api/payments/payhere/notify/route.ts**

```
return await prisma.$transaction(async tx => {
```

**app/api/bookings/status/route.ts**

```
} else if (booking.status === 'CONFIRMED' && booking.paymentStatus === 'PAID' && booking.payHereOrder?.settledAt) {
```

**prisma/schema.prisma**

```
payhereId  String?       @unique
```

## Verification

PostgreSQL 16 on loopback port 5433 hosted separate baseline and candidate databases. The baseline used only the first three migrations. The isolated candidate applied the fourth migration. Prisma validation, both TypeScript checks and the production build passed. The build skipped lint under the existing Next configuration. The concurrency case may emit a Prisma transaction conflict before an automatic retry. The final assertions check database counts.

To reproduce the regression suite, use a disposable local PostgreSQL database named with an r5_ prefix and two or more seeded rooms. Set DATABASE_URL for that process. Run `npx prisma migrate deploy`, `npx prisma generate`, `node prisma/seed-rooms.cjs` and `npx tsx --test tests/r5-payhere.test.ts`. The synthetic records remain in that test database. No live provider is used.

## Handoff

R2 can reuse issueBookingAccess and verifyBookingAccess with receipt-specific operations. Receipt authorization and upload changes belong to R2. The checkout and status cookie grants no receipt scope. R4 signing settings remain required. PayHere checkout requires retrieval credentials in addition to merchant credentials. Reconcile unsettled events against authenticated provider records before making a manual adjustment. The confirmation lease and callback concurrency counter are local controls. The counter is per application process.

The configured project database on port 5432 was left untouched. The system's native PostgreSQL and Docker both listen on this port. The Docker hotel database has no Prisma migration table. No database credentials are included here.
