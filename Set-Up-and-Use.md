### Quick Setup
To utilize the payment functionality on mipay, the 3rd party application will need to be set up as per the instructions below;

* Add the JitPack repository to your build file 
```
repositories {
    // ...
    maven { url "https://jitpack.io" }
}
```
* Add it in your `build.gradle` at the end of repositories


       
* Add **mipay** dependency

```
dependencies {
        //...
        compile 'com.github.interintel-opensource:mipay-android:v1.0.2'
        
}
```

### Usage

The following Payment methods are supported.
```
    Mipay.pmCARD            // CARD
    Mipay.pmM_PESA          // M-PESA
    Mipay.pmAIRTEL_MONEY    // AIRTEL MONEY
    Mipay.pmBANK            // BANK
    Mipay.pmMIPAY           // MIPAY

```

### Checkout
To obtain a `Reference`, a service user must have made a prior service request (SALE ORDER) to obtain a reference to use in the request.

A reference can only be used to make a payment request once, after which it is disabled.


#### Sample Code

```java

    // inside an activity
    String reference  = "1-INTINT-CVI35";
    Mipay.checkout(this,reference);

    // ... or with specifying a payment method 
    Mipay.checkout(this,reference,Mipay.pmM_PESA); // example for only m-pesa 
```


### Sale
To obtain `product_item_id`, the service user will be issued with the `product_item_id` Identifying the  
product. This code can be used multiple times.

#### Sample Code
```java

    // inside an activity
    // 
    int productItemID = 99781;
    int quantity = 10;
    Mipay.sale(this, productItemID, quantity);
    
    // ... or with specifying a payment method 
    Mipay.sale(this,productItemID, quantity, Mipay.pmM_PESA); // example for only m-pesa 
    
    // ...

    
```

### Order
Items on the cart, `cart_items`, will be obtained using the service (`ADD TO CART`)

#### Sample Code
```java

    // inside an activity
    int[] cartItems = {8374, 8375, 8378};
    Mipay.order(this, cartItems);
    
    // ... or with specifying a payment method 
    Mipay.order(this, cartItems, Mipay.pmM_PESA); // example for only m-pesa 
        
    // ...
    
```

To get the result, you need to handle the intent

```java
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        switch (requestCode) {
            case Mipay.REQUEST_CODE_MIPAY_PAYMENT:
                if (resultCode == Activity.RESULT_OK) {
                    String result = data.getStringExtra("message");
                    Log.i(TAG,result);
                    try {
                        JSONObject payload = new JSONObject(result);


                    } catch (JSONException e) {
                        e.printStackTrace();
                    }
                } else if (resultCode == Activity.RESULT_CANCELED) {
                    //Write your code if there's no result
                }

                break;

            default:
                break;
        }
    }

```