# Site information

### Public Landing Page
URL: https://software.leonardodesignstudio.com/landing

When user has already signed in, accessing this page will be redirected to https://software.leonardodesignstudio.com/cart.

### Customer Portal
URL: https://software.leonardodesignstudio.com/

CART page: https://software.leonardodesignstudio.com/cart

You can go to the cart page via "Menu/My Subscription/New Subscription button"

### Admin Portal
URL: https://admin.software.leonardodesignstudio.com/

You can check out one user's subscription via "Menu/Users/View button"

# Staging Site Specifical Configuration

### DigitalRiver Plan Configuration

To speed up the test, billing interval is set to 3 days. (in production environment, the interval is 1 month)

Plan Interval: 3 days
Billing offset: 1 days
Reminder offset: 1 days
collection period: 2 days

![dr-plan-image](./dr-plan.png)
 
### TEST Resource

Please check the following URL to find the test-card numbers and etc.

https://docs.digitalriver.com/digital-river-api/developer-resources/testing-scenarios#testing-standard-payment-methods

### PLEASE BE NOTICED
Due to ongoing features development, there may be significant changes to the database schema and data. Sometimes, the data on the test website may be reset.

# Features limitation

### Coupon
Not supported

### Financial Report
Not supported because APIs are not available on DigitalRiver's test site.

### Plan
Updating plan price will not affect existing subscriptions.

### Subscription
Updating the active subscription's price is not supported.

### Multi-language
Multi-language is not fully supported.

### Payment Method
When purchasing a new subscription, using the current saved payment method is not supported.
Replacing the current payment method with PayPal is not supported.

### BillingInfo
Updating Billing address (state / postcode / city) does not support validation.

# Business Logic

### BillingInfo vs Profile
The user profile information is from the Cognito and the software site will not be able to update them.
The BillingInfo is initially from Cognito and later managed and stored on the software site. 

The BillingInfo will be used to calculate the tax rate.

### Subscription

#### State Diagram

```mermaid
stateDiagram-v2
  [*]
  [*]           --> Draft         : create

  Draft
  Draft         --> Pending       : order-created
  Draft         --> [*]           : timeout|delete / destory
  Draft         --> [*]           : order-rejected

  Pending
  Pending       --> Processing    : order-accepted
  Pending       --> Failed        : failed/cancelled

  Processing
  Processing    --> Active        : payment-success
  Processing    --> Failed        : payment-failed

  Active
  Active        --> Active        : renew-success
  Active        --> Stopped       : renew-failed
  Active        --> Stopped       : cancel
  Active        --> Stopped       : new-subscription-activated

  Failed
  Failed        --> [*]

  Stopped
  Stopped     --> [*]
```

#### Active Subscription
One user can have only one active subscription at at time. If new subscription is activated, the previous subscription will be stopped immediately event though its period is not ended.

#### LDS License Count
License count  = machine count * 2

When all machines of one user are transferred to another person, the user's license count will be 0, even though he has an active paid license.

#### Purchase Subscription
Users must make their BillingInfo valid before they can purchase a new subscription.

Users with an active paid subscription can not purchase a new subscription. They shall cancel the current subscription and wait until the current subscription expires.

Users can not create a new order when there is a pending or processing subscription. They must wait until the subscription failed or is activated.

### Payment Method

#### Active Payment Method
One user can have only one payment method. Once one payment method is created, either via the payment method management page or the purchase new subscription page, the existing payment method will be deleted.


