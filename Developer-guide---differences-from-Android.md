*This page is intended to provide helpful details to developers.*

## Differences between Android and Fire TV development
While the APIs between Android and Fire TV are very similar, the development experience is not the same:
- There is no Fire TV emulator: there is an Android TV emulator but it's behavior may differ from a Fire TV device
- You must connect to adb over Wifi: see the README for more details.
- Fire TV devices have lower specs than high-end Android smartphones. The high-end Fire TV device has 8GB of storage space and 2GB of RAM
- The [Amazon Fire TV Remote App](https://play.google.com/store/apps/details?id=com.amazon.storm.lightning.client.aosp) can be used to control the device: make sure you test with it!

### Accessibility (a11y)
Screen readers on Android typically uses TalkBack but the Fire TV uses VoiceView. Some useful Amazon developer docs for accessibility implementation are [here](https://developer.amazon.com/docs/fire-tv/implement-accessibility-fire-os.html#path-of-an-accessibility-event), but this behaves differently from the [Android docs](https://developer.android.com/guide/topics/ui/accessibility/custom-views.html).

## Fire TV device info and gotchas
- [Comprehensive device specs](https://developer.amazon.com/docs/fire-tv/device-specifications.html)
- [How to identify devices + device codes](https://developer.amazon.com/docs/fire-tv/identify-amazon-fire-tv-devices.html)

The device specs could come in handy when debugging (what OS version does this device run? How much RAM does it have?). Here are some additional notes:
- Some TVs maybe unable to power the Fire TV over USB because they go into standby
- 802.1x wifi authentication is unsupported
- Performance of the device may change if it's powered by a TV or power adapter. Via [the 3rd generation product page](https://www.amazon.com/all-new-amazon-fire-tv-4k-uhd-streaming-media-player/dp/B01N32NCPM/ref=sr_1_1): *If you are using your TV to power Fire TV instead of the included power adapter, you may experience issues with 4K content playback. We recommend using the included power supply for best performance of your device.*