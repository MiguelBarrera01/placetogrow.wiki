# Scheduled Tasks and Jobs in Placetogrow

Placetogrow uses a variety of scheduled tasks and background jobs to ensure efficient and automated management of payments, subscriptions, and other critical processes. Below, you'll find details about these tasks, how they work, and how they contribute to the overall functioning of the application.

## Overview
The application makes use of Laravel's **task scheduling** and **queue system** to handle processes in the background, improving user experience and performance. These tasks are mainly focused on:
- **Collecting subscription payments**
- **Verifying the status of pending payments**
- **Sending notifications and alerts**

## 1. Collecting Subscription Payments
This is one of the key tasks in Placetogrow, responsible for processing subscription renewals.

### Command: `subscriptions:collect-payments`
- **Location**: `App\Console\Commands\CollectSubscriptionPaymentsCommand`
- **Description**: This command selects active subscriptions that have reached their next payment date and dispatches a job to collect the payment.
- **Schedule**: This command is typically scheduled to run daily.

#### How It Works
1. The command queries the database for **active subscriptions** where the `next_payment_date` is equal to or earlier than the current date.
2. If there are no subscriptions due, it outputs a message: "No subscriptions due for payment."
3. For each subscription found, it dispatches a job called `CollectSubscriptionPaymentJob` to the **high priority queue**.

### Job: `CollectSubscriptionPaymentJob`
- **Location**: `App\Jobs\CollectSubscriptionPaymentJob`
- **Purpose**: This job handles the actual process of charging the subscription.
- **Retry Logic**: It dynamically sets the number of retries and backoff interval based on the settings of the associated microsite.
- **Key Steps**:
  1. Loads subscription details, including customer and microsite information.
  2. Creates a new payment request using `CreatePaymentAction`.
  3. Calls the third-party payment gateway to attempt the charge.
  4. If the charge fails, it retries based on the configured retry logic.
  5. If the charge succeeds, it updates the subscription's `next_payment_date` and status.
  6. If the subscription reaches its end date, it is marked as inactive.

#### Retry Logic Details
- The job attempts to collect the payment up to **3 times** (default) or as defined in the microsite settings.
- If the job fails after maximum retries, it logs an error and updates the subscription status to "Inactive".

#### Example Output
- **Success**: "Payment successfully collected for subscription: [Subscription Reference]"
- **Failure**: "Failed to collect payment for subscription: [Subscription Reference]"

## 2. Other Scheduled Tasks

Placetogrow includes several scheduled tasks that automate key system processes. Below are the main tasks configured:

### Payment Verification Task
- **Command**: `check:payments`
- **Description**: Verifies the status of pending payments and updates them in the system.
- **Schedule**: Runs every 10 minutes.

### Subscription Status Check
- **Command**: `check:subscriptions`
- **Description**: Checks the status of active subscriptions and updates them if necessary.
- **Schedule**: Runs every 10 minutes.

### Invoice Status Update
- **Command**: `invoice:update-status`
- **Description**: Updates the status of invoices based on their expiration date.
- **Schedule**: Runs daily.

### Late Fees Calculation for Invoices
- **Command**: `dispatch:late-fees`
- **Description**: Calculates and applies late fees to invoices that are still pending after their due date.
- **Schedule**: Runs daily.
  
#### Command: `app:dispatch-invoice-late-fees-command`
- **Location**: `App\Console\Commands\DispatchInvoiceLateFeesCommand`
- **Purpose**: This command retrieves all microsites that deal with invoice payments, and for each, dispatches a job to calculate late fees for any unpaid invoices.
  
#### Job: `CalculateLateFeesJob`
- **Location**: `App\Jobs\CalculateLateFeesJob`
- **Purpose**: This job handles the actual process of calculating and applying late fees to invoices within a given microsite. Depending on the settings of the microsite, the fee could be a fixed amount or a percentage of the total invoice.

##### Late Fee Application Process:
1. The job retrieves pending invoices for the microsite.
2. It checks if late fee settings are configured.
   - If no late fee settings are found, no fee is applied.
   - If settings are found, the job calculates the late fee either as a fixed amount or a percentage of the total invoice.
3. The invoice is updated with the new late fee and total amount.

## How to Manage Scheduled Tasks
In a local development environment, you can manually start the task scheduler using:

```sh
php artisan schedule:work
```

In a production environment, ensure that Laravel's scheduler is running as a cron job to automate task execution.

## Additional Notes
- **Logging**: All scheduled tasks and jobs include logging to help track their execution and any issues that may arise.
- **Queue Configuration**: Jobs are processed using the queue connection specified in the `.env` file. For production, it is recommended to use a robust driver like **Redis** or **database**.

