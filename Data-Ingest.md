Status boards without data to present are useless.  Status boards that never update that data are useless.  The Tranquility server acts as the central nexus for distributing that data to your status boards, but how do you get data into the system and keep it up to date?

## Consuming Webhooks

The simplest approach is to configure your data source to send data updates to Tranquility as they happen – this is commonly referred to as a "Webhook".  Fundamentally, Webhooks are an HTTP POST made by the data source to a server under your control, with a POST body that contains the changed data.

Webhooks are typically fired as a side-effect of changing the data, meaning that a) calculating *when* to fire the Webhook is "free" and b) there's no bandwidth wasted transferring data that hasn't changed.  The downside is that your data source must already have support for Webhooks.  While many public services do (including GitHub, Stripe, Facebook, Intercom, and many more), getting data out of sources that don't have support will require a little more work.

<!-- For an example of how to consume data from a Webhook, click here. -->

## Data over HTTP

Because Tranquility can consume data from Webhooks, you can also publish data with a simple HTTP POST request.  This can be very useful when you control your data source (e.g. you need a light touch way of gathering metrics from your application), or when your data updates are manual (e.g. tracking your startup's "days since last spilled drink").

<!-- For an example of how to publish data over HTTP, click here. -->

## Polling for Updates

While pushing data to the Tranquility server is always preferable, it may not be practical – the server may not be Internet-reachable, or your data source may not support Webhooks.  For these cases, Tranquility supports a built-in HTTP polling mechanism, which can be configured to periodically fetch data from a remote web service.  Because of the potential for abuse, the built-in poller will not request remote data more frequently than once a minute.

<!-- For an example of how to configure HTTP polling, click here. -->

<!--
## Build a Data Proxy
-->