# Payment Flows in Placetogrow

Placetogrow supports three types of payment flows: **Basic Payments**, **Invoice Payments**, and **Subscription Payments**. Each flow enables users to complete transactions securely through a third-party payment gateway. Below is a detailed explanation of each payment flow, along with sequence diagrams to clarify the interactions between the user, Placetogrow system, and the payment gateway.

## General Overview
- Users **do not need to log in** to make payments.
- Admins can create and manage microsites for each type of payment.
- Users can filter and select microsites from the homepage, based on categories.
- All payments are processed through a third-party payment gateway, ensuring security and compliance.
- After each payment attempt, users are redirected back to the application, where the transaction status is verified and updated.

## 1. Basic Payment Flow
This flow allows users to make a payment without a predefined amount.

### Step-by-Step Process
1. **Select a Microsite**: The user selects a basic payment microsite from the list.
2. **Fill in Information**: The user fills out the required fields, as configured by the admin (e.g., name, email, payment amount).
3. **Initiate Payment**: 
   - The user clicks the "Pay" button.
   - The system sends a request to the payment gateway to obtain a redirect link.
4. **Redirect to Gateway**: 
   - If the request is successful, the user is redirected to the payment gateway.
   - If the request fails, an error message is shown to the user.
5. **Complete or Cancel Payment**:
   - The user completes or cancels the payment on the gateway’s site.
   - The user is redirected back to Placetogrow with the transaction result.
6. **Verify Payment Status**:
   - Placetogrow verifies the transaction status with the gateway.
   - The internal payment status is updated based on the gateway's response.
7. **Scheduled Task for Pending Payments**:
   - If the payment is left pending, a scheduled task runs periodically to check the status of pending payments and update them accordingly.

### Sequence Diagram
![Basic Payment Sequence Diagram](https://i.postimg.cc/65jj88Hc/Basic-Payment.png)

## 2. Invoice Payment Flow
This flow allows users to pay specific invoices by providing identity and reference information.

### Step-by-Step Process
1. **Select a Microsite**: The user selects an invoice payment microsite.
2. **Fill in Information**:
   - The user enters their identity document number, invoice reference, and any additional fields set by the admin.
3. **Check Invoice**:
   - The user clicks the "Check Invoice" button.
   - The system validates if the invoice exists and is eligible for payment.
4. **Initiate Payment**:
   - The user clicks the "Pay" button.
   - The process follows the same steps as in the Basic Payment Flow, where the user is redirected to the gateway to complete or cancel the transaction.
5. **Complete or Cancel Payment**:
   - Upon returning to Placetogrow, the system verifies the transaction status.
   - If the payment is approved, the invoice status is updated to "Paid".
   - If the payment is not approved, the invoice retains its previous status.

### Sequence Diagram
![Invoice Payment Sequence Diagram](https://i.postimg.cc/vZ4KyNg8/image.png)

## 3. Subscription Payment Flow
This flow enables users to subscribe to specific plans with recurring charges.

### Step-by-Step Process
1. **Select a Microsite**: The user selects a subscription payment microsite.
2. **Choose a Plan**: 
   - The user selects a subscription plan offered by the microsite.
3. **Fill in Information**: The user fills in required information as configured by the admin (e.g., personal details).
4. **Initiate Payment**:
   - The process mirrors the Basic Payment Flow, with the user being redirected to the payment gateway.
5. **Complete or Cancel Payment**:
   - Upon returning to Placetogrow, the system verifies the transaction status.
   - If the payment is approved, the subscription status is updated to "Active".
   - If the payment fails, the subscription remains inactive.
6. **First Charge and Email Notification**:
   - If the transaction is successful, a job is dispatched to process the initial charge.
   - An email is sent to the user, confirming the successful subscription.

### Sequence Diagram
![Subscription Payment Sequence Diagram](https://i.postimg.cc/G3SJRhkY/image.png)

## Additional Notes
- **Security**: All transactions are securely processed through a third-party payment gateway.
- **Automated Tasks**:
  - For each flow, scheduled tasks run periodically to check pending payments and update their status.
- **Notifications**: Email notifications are sent for successful transactions, especially for subscriptions.
