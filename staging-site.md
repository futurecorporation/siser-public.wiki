# TOC
- [TOC](#markdown-header-toc)
- [Site information](#markdown-header-site-information)
  - [Public Landing Page](#markdown-header-public-landing-page)
  - [Customer Portal](#markdown-header-customer-portal)
  - [Admin Portal](#markdown-header-admin-portal)
- [Staging Site Specifical Configuration](#markdown-header-staging-site-specifical-configuration)
  - [DigitalRiver Plan Configuration](#markdown-header-digitalriver-plan-configuration)
  - [PLEASE BE NOTICED](#markdown-header-please-be-noticed)
- [Features limitation](#markdown-header-features-limitation)
  - [Coupon](#markdown-header-coupon)
  - [Financial Report](#markdown-header-financial-report)
  - [Plan](#markdown-header-plan)
  - [Subscription](#markdown-header-subscription)
  - [Mult-language](#markdown-header-mult-language)
  - [Payment Method](#markdown-header-payment-method)
  - [BillingInfo](#markdown-header-billinginfo)
- [Business Logic](#markdown-header-business-logic)
  - [BillingInfo vs Profile](#markdown-header-billinginfo-vs-profile)
  - [Subscription](#markdown-header-subscription-1)
    - [State Diagram](#markdown-header-state-diagram)
    - [Active Subscription](#markdown-header-active-subscription)
    - [LDS License Count](#markdown-header-lds-license-count)
    - [Purchase Subscription](#markdown-header-purchase-subscription)
  - [Payment Method](#markdown-header-payment-method-1)
    - [Active PaymentMethod](#markdown-header-active-paymentmethod)


# Site information

## Public Landing Page
URL: https://software.leonardodesignstudio.com/landing

When user has already signed in, accessing this page will be redirected to https://software.leonardodesignstudio.com/cart.

## Customer Portal
URL: https://software.leonardodesignstudio.com/

CART page: https://software.leonardodesignstudio.com/cart

You can go to the cart page via "Menu / My Subscription / New Subscription button"

## Admin Portal
URL: https://admin.software.leonardodesignstudio.com/

You can checkout one user's subscription via "Menu / Users / View button"


# Staging Site Specifical Configuration

## DigitalRiver Plan Configuration

To speed up the test, billing interval is set to 3 days. (in production environment, the interval is 1 month)

Plan Interval: 3 days
Billing offset: 1 days
Reminder offset: 1 days
collection period: 2 days

Picture Here
 
## PLEASE BE NOTICED
Due to ongoing features development, there may be significant changes to the database schema and data. Sometimes, the data on the test website may be reset.

# Features limitation

## Coupon
Not supported

## Financial Report
Not supported because not available on DigitalRiver's test site.

## Plan
Update price will not affect existing subscriptions.

## Subscription
Update active subscription's price is not supported.

## Mult-language
Multi-language is not fully supported.

## Payment Method
When purchasing new subscription, using current payment method is not supported.
Replacing current payment method with PayPal is not supported.

## BillingInfo
Billing address (state / postcode / city) does not support validation currently.

# Business Logic

## BillingInfo vs Profile
The user profile information is from Cognito and the software site will not be able to update them.
The BillingInfo is initially from Cognito and later managed and stored on the software site. 

The BillingInfo will be used to calculate the tax rate.

## Subscription

### State Diagram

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


### Active Subscription
One user can have only one active subscription at at time. If new subscription is activated, the previous subscription will be stopped immediately event though its period is not ended.

### LDS License Count
License count  = machine count * 2

When all machines of one user are transferred to another person, the user's license count will be 0, even though he has an active paid license.

### Purchase Subscription
User must make his BillingInfo valid before he can purchase a new subscription.

Users with an active paid subscription can not purchase a new subscription?? They shall cancell current subscription and waiting until the current subscription exipres.

Users can not create a new order when there is an pending or processing subscription. They must wait until the subscription failed or activated.

## Payment Method

### Active PaymentMethod
One user can have only one payment method. Once one payment method is created, eighter via payment method manager page or purchase new subscription page, the existing payment method will be deleted.

