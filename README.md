# Set up automatic tracking on iPhone

[العربية](README.ar.md)

iPhone apps can't read your text messages. Instead, Apple's **Shortcuts** app can hand Qorpa each bank message, bank app alert and Apple Pay payment the moment it arrives. You set this up once, in about two minutes.

**Your privacy**
- Everything happens on your iPhone. Shortcuts gives the message to Qorpa on the phone; nothing is uploaded.
- Qorpa drops one-time codes (OTPs) and offers as they arrive and never keeps them.
- Messages from personal phone numbers are ignored.
- Qorpa doesn't use AI. Your messages are never sent to any AI model.

## Before you start
- Install Qorpa from the App Store and **open it once**. Qorpa's actions only appear in Shortcuts after that.
- Open the **Shortcuts** app (it comes with every iPhone; reinstall it from the App Store if you deleted it).
- In Shortcuts, search for "Qorpa". You should see **Log bank message**, **Log bank notification** and **Log Apple Pay payment**.

The steps below use the labels of **iOS 27**. On iOS 26, see [iOS 26](#ios-26) at the end.

## 1. Bank messages (SMS)
1. Open **Shortcuts › Library › Automation** and tap **+**.
2. Choose **Message**.
3. It reads "When I receive a message where **Sender** is …". Tap the blue word **Sender** and change it to **Message**.
4. In the box next to it, type your currency code, for example `AED`. It now reads:
   > When I receive a message where **Message** contains **AED**
5. Tap **›** next to the trigger and turn **off** **Confirm Before Run**. Otherwise iPhone asks you every time.
6. Add the action **Log bank message** (search "Qorpa"). If its **Text** field is empty, tap it and choose **Shortcut Input**.
7. Tap **Done**.

**Arabic bank messages:** make a second automation, the same way, with the Arabic word your bank uses:

| Your currency | Word to type |
|---|---|
| AED, MAD | درهم |
| SAR, QAR, OMR, YER | ريال |
| KWD, BHD, JOD, IQD, LYD, TND, DZD | دينار |
| EGP, SDG | جنيه |
| LBP, SYP | ليرة |

Why "contains AED" and not the bank's name? In Shortcuts, **Sender** only lists your contacts, and banks send from names like "ADCB" that aren't contacts. Matching the currency catches every bank message, and Qorpa ignores anything that isn't a transaction.

## 2. Apple Pay
1. **Library › Automation › +** and choose **Wallet**.
2. Pick the cards you pay with.
3. Tap **›** and turn **off** **Confirm Before Run**.
4. Add **Log Apple Pay payment**. Merchant, amount and card are filled in from the payment.
5. Tap **Done**.

## 3. Bank app alerts (optional)
Use this if your bank sends app notifications instead of SMS, or for Tabby and Tamara.
1. **Library › Automation › +** and choose **Notification**.
2. Tap the app field and pick your bank app.
3. Tap **›** and turn **off** **Confirm Before Run**.
4. Add **Log bank notification**.
5. Tap **Done**.

## 4. Check it works
- Your next bank message or Apple Pay payment shows a short alert like "AED 45.00 · Carrefour".
- Open Qorpa: the payment is in **Activity**, and **Settings › Set up auto-capture** says "It works".
- Allow Qorpa's notifications when asked, or you won't see the alert (tracking still works).

## Something's not right?
- **Nothing happens:** open **Library › Automation** and check that each Qorpa automation is switched **on**.
- **iPhone asks before running:** turn off **Confirm Before Run** (step 5 above).
- **"Log bank message" has no text:** tap **Text** and choose **Shortcut Input**.
- **No Qorpa actions in Shortcuts:** open Qorpa once, then reopen Shortcuts. Restart the iPhone if they still don't appear.
- **Some messages are missed:** check the message really contains the word you typed (for example `AED` vs `Dhs`). Add another automation for the other word.

## Turning it off
Open **Shortcuts › Library › Automation**, then switch off or delete the Qorpa automations. Qorpa then receives nothing.

## iOS 26
The steps are the same with these differences:
- Automations are in the **Automation** tab at the bottom of Shortcuts.
- For bank messages choose **Message** and set **Message Contains** to your currency word.
- Instead of turning off Confirm Before Run, choose **Run Immediately**.
- The **Notification** trigger may not exist on iOS 26. Skip step 3 if you don't see it.

---
Labels can change a little between iOS versions. If a step doesn't match what you see, [tell us](../../issues) and we'll update this guide.
