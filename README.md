# JJuma Pay for WooCommerce

JJuma Pay for WooCommerce is a payment and payout plugin that enables businesses to accept online payments, manage withdrawals, send money and process marketplace vendor payouts directly from WordPress.

The plugin integrates with WooCommerce and Dokan, providing a complete payment solution for online stores and multivendor marketplaces.

## Features

### Payment Gateway

- Secure JJuma hosted checkout.
- Mobile Money and card payments.
- Multiple currency support.
- WooCommerce Classic and Block Checkout support.
- Automatic payment verification.
- Automatic order status updates.
- Live and Test Mode.
- Webhook integration.

### Withdrawals and Payouts

- Withdraw funds to approved accounts.
- Send money to mobile money and bank accounts.
- Customer wallet management.
- Customer withdrawal requests.
- Manual and automatic vendor payouts.
- Withdrawal fee preview.
- Transaction history and status tracking.
- Balance reservation and duplicate withdrawal protection.

### Dokan Marketplace Integration

- Integration with native Dokan vendor orders and earnings.
- Vendor withdrawal dashboard.
- Manual or automatic withdrawal approval.
- Automatic submission of eligible payouts to JJuma.
- Withdrawal balance reservation.
- Balance restoration upon confirmed rejection.
- Withdrawal status synchronization.
- Clean, white labelled vendor interface.

### Email Notifications

The plugin integrates with WordPress email and existing SMTP configurations to deliver payment, wallet and withdrawal notifications.

### Supported Payout Countries

- Uganda
- Kenya
- Rwanda
- Tanzania
- Zambia
- Malawi
- Ghana

Available payment methods, networks and banks depend on the merchant's JJuma account permissions and country availability.

## Installation

1. Download the latest plugin ZIP file.
2. Log in to your WordPress administration dashboard.
3. Navigate to Plugins → Add New → Upload Plugin.
4. Upload, install and activate the plugin.
5. Navigate to WooCommerce → Settings → Payments.
6. Enable JJuma Pay.
7. Enter your JJuma API credentials and configure your webhook settings.
8. Save your settings.

## Withdrawal Management

Navigate to **WooCommerce → JJuma Withdrawals** to access:

- Withdraw to own account
- Send money
- Customer wallets
- Dokan vendors
- Withdrawal Requests
- Local history
- JJuma history
- Settings
- Help

## Dokan Setup

Install and activate Dokan alongside WooCommerce.

Navigate to WooCommerce → JJuma Withdrawals → Dokan vendors and enable vendor withdrawals.

Under Withdrawal Requests, select either Manual approval or Automatic payouts.

Vendors can request withdrawals directly from their marketplace dashboards without requiring individual JJuma accounts.

## Requirements

- WordPress 5.8 or higher
- WooCommerce 6.0 or higher
- PHP 7.4 or higher
- PHP OpenSSL
- Active JJuma merchant account
- Valid API credentials for live transactions
- Dokan for optional marketplace functionality
- HTTPS and reliable WordPress scheduled tasks

Test compatibility with your installed WordPress, WooCommerce, Dokan and PHP versions before production use.

## Security

- Server side payment verification.
- Encrypted payout recipient information.
- Webhook signature verification.
- Duplicate transaction protection.
- Separate live and test payment environments.
- Administrator controlled payout permissions.

## Testing

The built in payment simulator allows store administrators to simulate successful, failed and pending payments without collecting real money.

Test the plugin on a staging website before enabling live payments and automatic payouts.

Automatic WooCommerce refunds are not currently supported.

## Documentation and Support

- Website: https://jjuma.com
- Dashboard: https://dashboard.jjuma.com
- API Documentation: https://doc.jjuma.com

Detailed setup instructions are also available under the Help tab inside the plugin.

## Version

Current version: 1.5.9

## Developer

Developed and maintained by JJuma Global Solutions Limited.

Copyright © 2026 JJuma Global Solutions Limited.
