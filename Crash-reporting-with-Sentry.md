> **If there is anything in this document that is not clear, is incorrect, or that requires more detail, please file a request through a [Github](https://github.com/mozilla-mobile/firefox-tv/issues).**

Firefox for Fire TV uses [Sentry](https://sentry.io) for crash and exception reporting. This kind of reporting gives Mozilla invaluable insight as to why Firefox crashes or incorrectly behaves. It is one of the key methods we use to improve the product in terms of stability.

This page explains how Sentry works, how the various parts interact and what kind of data it sends back to Mozilla.

## High-Level Summary
[Sentry](https://sentry.io) is an open source crash reporting and aggregation platform. Both the client SDK, [github.com/getsentry/sentry-java](https://github.com/getsentry/sentry-java), and the server, [github.com/getsentry/sentry](https://github.com/getsentry/sentry), are open source.

The server is hosted and maintained by Mozilla. There are no third-parties involved, all crash reports to directly from Firefox for Fire TV to the Sentry server hosted by Mozilla.

On the client side Sentry is invisible. There are no parts to interact with. It reports crashes and fatal errors back to Mozilla in the background. Sentry is enabled when the *Send Usage Data* switch in the *Firefox for Fire TV* settings is enabled by the user. By default this switch is enabled, it is an *opt-out* mechanism.

On the server side there is a dashboard that the Firefox for Fire TV team uses to look at incoming crash reports. The dashboard lets us inspect the crash report in detail and for example see where in the application the crash happened, what version of the application was used and what version of Fire OS was active. Below is an overview of all the attributes that are part of a crash report.

## Sentry Reports

A typical Sentry crash report contains three categories of data: device, application, crash.

### Device Information

Sentry collects basic information about the device the application is running on. Both static (device type) and dynamic (memory in use, boot time).

```
"contexts": {
    "device": {
      "screen_resolution": "1920x1080",
      "battery_level": 100.0,
      "orientation": "landscape",
      "family": "AFTN",
      "model_id": "NS6212",
      "type": "device",
      "low_memory": false,
      "simulator": false,
      "free_storage": 3967590400,
      "storage_size": 5735825408,
      "screen_dpi": 320,
      "free_memory": 543588352,
      "memory_size": 1392164864,
      "online": true,
      "charging": true,
      "model": "AFTN",
      "screen_density": 2.0,
      "arch": "armeabi-v7a",
      "brand": "Amazon",
      "manufacturer": "Amazon"
    },
// ...
    "os": {
      "rooted": false,
      "kernel_version": "Linux version 3.14.29 (build@14-use1b-b-42) (gcc version 4.9.2 20140904 (prerelease) (crosstool-NG linaro-1.13.1-4.9-2014.09 - Linaro GCC 4.9-2014.09) ) #1 SMP PREEMPT Fri Jan 19 00:36:45 UTC 2018",
      "version": "7.1.2",
      "build": "NS6212",
      "type": "os",
      "name": "Android"
    }
},
```

### Application Information

Sentry collects basic information about the Firefox for Fire TV app.

```
    "app": {
      "app_identifier": "org.mozilla.tv.firefox",
      "app_name": "Firefox",
      "app_start_time": "2018-03-30T16:55:03Z",
      "app_version": "2.1",
      "type": "app",
      "app_build": 11
},
```