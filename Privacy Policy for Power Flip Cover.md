# Privacy Policy for Power Flip Cover

**Last updated: July 15, 2026**

This Privacy Policy describes how **Power Flip Cover** ("we", "our", or "the App") handles your information. 

We are committed to protecting your privacy. The App is designed as a utility tool to enhance the cover screen experience of Samsung Galaxy Z Flip devices and does not collect or transmit any user data.

---

## 1. No Data Collection or Sharing
* **Offline Operation:** The App does not declare the `android.permission.INTERNET` permission. This means the App cannot access the internet and is physically incapable of transmitting any of your data to external servers or third parties.
* **No Personal Data Collection:** We do not collect, store, upload, or share any personal information, location data, device identifiers, or usage statistics.

---

## 2. Explanation of Sensitive Permissions
To provide its core utility features on the cover screen, the App requires certain system-level permissions. All operations are processed entirely **locally** on your device:

* **Accessibility Service (`BIND_ACCESSIBILITY_SERVICE`):** Used to detect fold/unfold states, capture gesture inputs on the cover screen, and dispatch them to the screen layout. No user keystrokes, personal details, or screen contents are read, saved, or sent off the device.
* **Notification Listener (`NotificationListenerService`):** Used to read notifications and display them inside the notification panel/widget on your cover screen. This data is handled in memory locally and is never recorded or transmitted.
* **Media Projection (`FOREGROUND_SERVICE_MEDIA_PROJECTION`):** Used to mirror the main screen onto the Z Flip's outer cover screen (`CoverMirrorActivity`) via a local VirtualDisplay. No screen content is recorded, saved, or streamed over the internet.
* **System Overlay (`SYSTEM_ALERT_WINDOW`):** Used to display the customized launcher layout and widgets on the cover screen.
* **Auto-Rotate Service (`FOREGROUND_SERVICE_SPECIAL_USE`):** Uses the device accelerometer and display state to manage screen orientation while the cover display is active.

---

## 3. Third-Party Services
The App does not integrate any third-party SDKs, analytics tools (such as Firebase Analytics), crash reporting tools, or advertising networks that could track your activity or collect data.

---

## 4. Changes to This Privacy Policy
We may update our Privacy Policy from time to time. Any updates will be posted on this page with the revised "Last updated" date.

---

## 5. Contact Us
If you have any questions or suggestions about this Privacy Policy, please contact us at:
* **Email:** [Email của bạn hoặc thông tin liên hệ của bạn]
