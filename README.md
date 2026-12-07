# Instamojo for MyBill

Cards, UPI, netbanking and wallets in India through Instamojo payment requests, confirmed by an API status check.

This is the official Instamojo payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Instamojo website: https://www.instamojo.com
- Instamojo API documentation: https://docs.instamojo.com

## What it does

- Signed webhook notifications

## Supported currencies

INR

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Instamojo** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Instamojo credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Client ID | text | Yes |
| Client Secret | password | Yes |
| Private Salt | password | No |

- **Client ID** — From API & Plugins in the Instamojo dashboard. Test mode needs keys from test.instamojo.com.
- **Private Salt** — Needed to verify webhooks. Without it the webhook is not sent and payments are confirmed on return only.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-instamojo/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
