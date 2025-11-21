# Razorpay Payment Demo App

This is a simple test application that shows how to integrate the Razorpay Payment Gateway.  
It is built only for learning and testing purposes.

## 🚀 Features
- Simple UI with a Pay button
- Razorpay checkout popup
- Test payment only
- No backend used

## 🧰 Requirements
- Razorpay Test API Key
- Internet connection

## 🧩 How It Works
1. User clicks the **Pay** button  
2. Razorpay checkout opens  
3. Test card/UPI can be used  
4. Payment status is shown after completion

## 📝 Sample Integration Code
```javascript
var options = {
    key: "YOUR_RAZORPAY_TEST_KEY", 
    amount: "50000", 
    currency: "INR",
    name: "Test Payment",
    description: "Razorpay Payment Demo",
    handler: function (response) {
        alert("Payment Successful! ID: " + response.razorpay_payment_id);
    },
    prefill: {
        name: "Your Name",
        email: "test@example.com",
        contact: "9876543210"
    }
};

var rzp1 = new Razorpay(options);

document.getElementById("pay-btn").onclick = function(e){
    rzp1.open();
    e.preventDefault();
}
