# InApp purchasing implementation for Google Play Billing

Handles purchases and restores for non-consumable and consumable products.

Subscriptions are supported with some limitations: the first `SubscriptionOfferDetails` in the list of offers in `ProductDetails` is used.

## Usage

### Dependencies

*android:*

     implementation "com.badlogicgames.gdxpay:gdx-pay-android-googlebilling:$gdxPayVersion"


### ProGuard configuration
Just one line:

      -keep class com.android.vending.billing.**

### Instantiation

Add this to your `AndroidLauncher`'s `onCreate` method:

    game.purchaseManager = new PurchaseManagerGoogleBilling(this);

## Purchase items

Google Billing allows multiple products in the same purchase. You can change this setting at Play Console - In App Products - Product Setting - Allow Users to purchase multiple products in one purchase. This library forces handling only one product per transaction, so keep this setting "FALSE", or change as you need.

## Failed subscription payments (in-app messages)

When a subscription renewal fails (grace period, account hold), Google Play can show the user a message to fix the
payment method. Call this on a screen the account holder sees:

    purchaseManager.showInAppMessages(result -> {
        // runs on the Android main thread
        if (result.getResponseCode() == InAppMessageResult.InAppMessageResponseCode.SUBSCRIPTION_STATUS_UPDATED) {
            purchaseManager.purchaseRestore(); // payment fixed: fetch the subscription again
        }
    });

The listener is not called when Google Play could not show messages (the failure is logged).
See [In-app messaging](https://developer.android.com/google/play/billing/subscriptions#in-app-messaging).

## Testing
* Upload your compile build with this lib included as an closed alpha build first. This is needed to even being able to add IAPs in the console.
* Add your IAPs and mark them as active
* Add testers to your closed alpha build so they see the new IAPs and also add these testers as "licensed testers" (Settings -> Account details -> Licensed) so they are not being charged
* Testers must join the alpha test channel and can test (in my experiences they can also test with a debug build)
