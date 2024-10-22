# Microsite Creation and Management

In Placetogrow, an administrator with the appropriate permissions can create and manage microsites for different payment types. Microsites are specialized mini-websites designed to facilitate payments for **basic transactions**, **invoices**, or **subscriptions**.

## 1. Creating a Microsite

### Fields Required for Microsite Creation
When creating a new microsite, the following fields must be filled in:

- **Name**: The name of the microsite.
- **Category**: The category to which the microsite belongs.
- **Responsible Person's Name**: Name of the individual responsible for the microsite.
- **Responsible Person's Document Type**: Type of document for the responsible person (e.g., ID, passport).
- **Responsible Person's Document Number**: Document number of the responsible person.
- **Payment Currency**: The currency to be used for transactions (e.g., COP, USD).
- **Microsite Type**: Type of microsite (Basic, Invoices, or Subscriptions).
- **Logo**: The logo representing the microsite.

### Additional Fields for Invoice Microsites
If the selected type of microsite is "Invoices," an extra field is required:
- **Payment Time (Days)**: Sets the expiration period for all invoices associated with this microsite.

Once the fields are filled and submitted, the microsite is created with default configurations based on its type.

## 2. Microsite Details and Configuration

After creating a microsite, administrators can access its details page to configure various settings.

### Required Fields Configuration
Each microsite type has default required fields that cannot be modified:

- **Basic Microsite**: Requires basic user information (e.g., name, email, document type, document number).
- **Subscription Microsite**: Requires the same basic user information as the Basic Microsite.
- **Invoice Microsite**: Requires the invoice reference number and document number.

In addition to the default fields, administrators can add fields to collect additional information from users.

### Advanced Configurations
Microsites can be further configured based on their type:

#### Subscription Microsite
- **Retry Settings**:
  - **Retry Period**: The interval in hours or days to retry a failed subscription payment.
  - **Number of Attempts**: The maximum number of retry attempts allowed for subscription payments.
  
#### Invoice Microsite
- **Late Payment Fee**:
  - **Fee Type**: Choose between a fixed amount or a percentage of the total invoice amount.
  - **Fee Value**: Set the value of the fee, either as a fixed number or as a percentage.
  
#### Basic Microsite
- No advanced configuration options are available for this type of microsite.

## 3. Managing Microsite Content

Depending on the type of microsite, additional management pages become available:

### Subscription Microsite Management
- **Manage Plans**: Administrators can create, edit, or delete subscription plans associated with the microsite.
- **Plan Details**: Each plan includes information such as plan name, description, billing frequency, and price.

### Invoice Microsite Management
- **Manage Invoices**: Administrators can create, edit, or delete invoices associated with the microsite.
- **Import Invoices**: Administrators can import a CSV file containing invoice details to bulk-load invoices into the system.
  - The CSV should include fields like invoice number, customer name, due date, and amount.

