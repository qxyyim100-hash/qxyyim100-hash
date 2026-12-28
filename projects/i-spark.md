[← Muhammad Qayyim](../README.md)

# i-SPARK · Intelligent Secure Parcel Box

**Gold Award** · Innovation and Creativity Exhibition (ICE II 2025) · Politeknik Ungku Omar

How can someone confirm what arrived while they were away? Our team built a parcel box that combines an automatic alert with a live camera view. I worked on connecting the sensing and camera hardware to the dashboard and Telegram.

## From a delivery to a notification

| Step | Component | What the recipient gets |
| --- | --- | --- |
| Detect | Ultrasonic sensor | A change in the measured distance inside the box triggers an event. |
| Record | ESP32 and Firebase | The delivery history shows when the event occurred. |
| Notify | Telegram | The recipient receives an alert. |
| Verify | ESP32-CAM and web dashboard | The recipient can open a live view of the contents. |

## What I learned

A sensor can tell us that the distance changed. The camera helps us see why, provided there is enough light under the lid. Keeping those two signals separate lets the recipient check an alert before assuming a parcel arrived.

For a future version, I would queue events locally during a network outage and send them when the connection returns. I would test that each queued event appears only once and retains its original timestamp.

[Explore the system design and test plan](https://github.com/qxyyim100-hash/qayyim) · [Watch our prototype demo on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7543049317088026625/)
