# Instamojo integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `instamojo`
- Class: `Modules\PaymentGateways\Instamojo\InstamojoGateway`
- Installed path: `modules/payment-gateways/instamojo/InstamojoGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `client_id` (text), required — Client ID. From API & Plugins in the Instamojo dashboard. Test mode needs keys from test.instamojo.com.
- `client_secret` (password), required — Client Secret
- `salt` (password) — Private Salt. Needed to verify webhooks. Without it the webhook is not sent and payments are confirmed on return only.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
