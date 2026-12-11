# Overview

```
Module Name: AdKernel ADN Bidder Adapter
Module Type: Bidder Adapter
Maintainer: prebid-dev@adkernel.com
```

# Description

Connects to AdKernel Ad Delivery Network over OpenRTB 2.5.
Banner, video and native formats are supported.


# Bid Params

| Name          | Scope    | Description                                       | Example  | Type     |
|---------------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------|----------|----------|
| `exchange` | required | Exchange ID. Takes precedence over `pubId` when both are provided. Currently supported only by the Prebid.js adapter.  | 1111| number|
| `pubId`     | required (legacy) | Legacy publisher ID. Used by the Prebid.js adapter only when `exchange` is not provided. Required by the current Prebid Server adapter. | 2222   | number|
| `host`      | optional         | Ad network host. Defaults to `tag.adkernel.com`. Applies only to the Prebid.js adapter.| `tag.adkernel.com`| string   |

For Prebid.js, provide at least one of `exchange` or `pubId`.
For Prebid Server, provide `pubId`; `exchange` is not currently supported.

# Test Parameters
```
var adUnits = [{
    code: 'banner-ad-div',
    mediaTypes: {
        banner: {
            sizes: [
                [300, 250],
                [300, 200] // banner sizes
            ],
        }
    },
    bids: [{
        bidder: 'adkernelAdn',
        params: {
            exchange: 50357,
            host: 'dsp.adkernel.com'
        }
    }]
}, {
    code: 'video-ad-player',
    mediaTypes: {
        video: {
            context: 'instream', // or 'outstream'
            playerSize: [640, 480] // video player size        	
        }
    },
    bids: [{
        bidder: 'adkernelAdn',
        params: {
            exchange: 50357,
            host: 'dsp.adkernel.com'
        }
    }]
}];
```
