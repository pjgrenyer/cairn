# Repositories

The haven directory contains a number of repositories which follow a reasonably standard naming
convention. We don't always refer to repositories by their full name.

## Core Apps

The `core apps` or `core repos` are `service-haven-holiday-checkout-gateway`,
`app-haven-holiday-checkout`, `service-haven-holiday-my-account`, and
`app-haven-holiday-myaccount`.

## Checkout

  * `checkout` typically refers to `service-haven-holiday-checkout-gateway` and/or `app-haven-holiday-checkout`
  * `checkout-service`, `service-checkout`, or `checkout service` refers to `service-haven-holiday-checkout-gateway`
  * `app-checkout` or `checkout app` refers to `app-haven-holiday-checkout`

## My Account

  * `myaccount`, `my-account` and `my account` refers to `service-haven-holiday-my-account` and/or `app-haven-holiday-myaccount`
  * `myaccount-service`, `service-myaccount`, `my-account-service`, `service-my-account`, `my account service` or `myaccount service` refers to `service-haven-holiday-my-account` with the slight caveat that some older endpoints may still come from `service-haven-holiday-checkout-gateway`
  * `app-myaccount`, `app-my-account`, `myaccount app`, or `my-account app` refers to `app-haven-holiday-myaccount`

## Owners

  * `owners` refers to any `*-owners-*` repository
  * `app-owners` or `owners app` refers to `app-haven-owners`
  * `owners-login` or `owners login` refers to `app-haven-owners-login`
  * `owners-document` or `owners document` refers to `service-haven-owners-document`
  * `owners-lettings`, `owners lettings` or just `lettings` could mean either `service-haven-owners-lettings` or `service-haven-owners-lettings-income`
  * `owners-income` or `owners income` refers to `service-haven-owners-lettings-income`
  * `service-haven-payments-barclaycard` is used by owners but typically isn't touched
  * `bloomreach-transactional-email` is used by some owners repos to send email
  * `bloomreach lambda` or `email lambda` refers to `lambda-haven-email-bloomreach`

## Other

  * The `pdf service` refers to `service-haven-pdf`
  * The wiki refers primarily to `wiki-haven-checkout.wiki` but could also refer to `app-haven-holiday-checkout.wiki`
  * `platform manifests` or just `manifests` refers to `platform-manifests`
  * `platform terraform` refers to `platform-terraform`

## Shared Repos

Both checkout and myaccount have some shared repositories:

  * `service-haven-shared-session-gateway` (`shared gateway`), needs to be running for our services, but typically never changes
  * `service-haven-holiday-affiliate-gateway` (`affiliate gateway`), used to handle affiliate marketing codes
  * `module-shared-haven-ui` (`shared ui`)
  * `module-shared-haven-ui-layout` (`shared layout`)
  * `module-shared-checkout-ui` (often also referred to as `shared ui`, otherwise `checkout ui`)
  * `module-shared-blapi` (`shared blapi`, or `blapi module`)
  * `module-shared-holiday-booking` (`booking module`) is a shared library to handle bookings
  * `module-haven-analytics` (`analytics module`)
  * `module-haven-logging` (`haven logging`, or `logging module`)
  * `module-haven-content` (`contentful`) is used to access data from Contentful
  * `module-haven-http-client` is a shared HTTP client implementation
  * `module-shared-messenger` used for SQS queues

## Deprecated

  * `app-haven-holiday-cyhh` - CYHH v1.0 app, The Search team owns the v2.0 app
  * `app-haven-holiday-cyhh-cartographer`
  * `app-haven-holiday-gift-card` - killed by The Business
  * `service-haven-holiday-gift-card` - killed by The Business
  * `service-haven-caravan-images` - was used by CYHH, no longer used
  * `service-haven-holiday-cyhh-gateway` - gateway for old v1.0 app
  * `service-haven-holiday-cyhh-vms`
