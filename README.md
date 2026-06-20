[Flickr Video Downloader](https://apify.com/bytepulselabs/flickr-video-downloader?fpr=data)

## What is Flickr Video Downloader?

Flickr Video Downloader automates the **download of videos from Flickr**. Just add one or more Flickr photo/video URLs to get all the publicly available videos you need.

## Why download Flickr videos?

Flickr videos can provide valuable content for archiving, help you save important footage, allow offline viewing, enable you to analyze visual content, or preserve important moments before they potentially disappear from the platform.

## How to download Flickr videos

Flickr Video Downloader is designed to be fast and easy to use so there aren't too many parameters or settings. Just follow the steps below:

1. Create a free Apify account.
2. Open [Flickr Video Downloader](https://apify.com/bytepulselabs/flickr-video-downloader?fpr=k8fqp).
3. Add one or more Flickr video URLs.
4. Click "Save & Start" and wait for the datasets to be extracted.
5. Download your data in JSON, XML, CSV, Excel, or HTML.

## Input example

The input for Flickr Video Downloader should be a **Flickr photo/video URL**. You can add one or multiple URLs.

![Flickr Video Downloader input](https://images.apifyusercontent.com/7UPc3cbXPXCW6tDoPeC2icaLmSMucbgMtKnqF83tlhc/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L2ZsaWNrci12aWRlby1kb3dubG9hZGVyL2lucHV0LmpwZw.webp)

Here's a sample of downloading video from Flickr.

In JSON it looks like this:

```
{
  "urls": [
    { "url": "https://flickr.com/photos/flickr/14740171524/" }
  ],
  "proxy": {
    "useApifyProxy": false
  }
}
```

## Output example

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get:

![Flickr Video Downloader output](https://images.apifyusercontent.com/nir6a87FdcbddM0oL_eU-fefYF96BA5QfltNAZ9oMzM/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L2ZsaWNrci12aWRlby1kb3dubG9hZGVyL291dHB1dC5qcGc.webp)

Here is the same data but in JSON. You can download the dataset extracted by Flickr Video Downloader in various formats such as JSON, HTML, CSV, or Excel.

```
{
  "id": "14740171524",
  "url": "https://flickr.com/photos/flickr/14740171524/",
  "videoUrl": "https://api.apify.com/v2/key-value-stores/2sORfdsGD9YEOpOC3/records/14740171524.mp4"
}
```

## Integrate Flickr Video Downloader and automate your workflow

Last but not least, Flickr Video Downloader can be connected with almost any cloud service or web app thanks to [integrations](https://apify.com/integrations?fpr=k8fqp) on the Apify platform.

These include:

- [Make](https://docs.apify.com/platform/integrations/make?fpr=k8fqp)
- [Zapier](https://docs.apify.com/platform/integrations/zapier?fpr=k8fqp)
- [Slack](https://docs.apify.com/platform/integrations/slack?fpr=k8fqp)
- [Airbyte](https://docs.apify.com/platform/integrations/airbyte?fpr=k8fqp)
- [GitHub](https://docs.apify.com/platform/integrations/github?fpr=k8fqp)
- [Google Drive](https://docs.apify.com/platform/integrations/drive?fpr=k8fqp)
- and [much more](https://docs.apify.com/platform/integrations?fpr=k8fqp).

Alternatively, you can use [webhooks](https://docs.apify.com/platform/integrations/webhooks?fpr=k8fqp) to carry out an action whenever an event occurs. For example, you can get a notification whenever Flickr Video Downloader successfully finishes a run.

## Want to download videos from other platforms?

Looking for video downloaders for other social media platforms? We offer specialized video downloaders for Instagram, X (Twitter), and other platforms. Each downloader is optimized for its specific platform to ensure fast, reliable downloads with minimal configuration.

| ![Bluesky Video Downloader](https://images.apifyusercontent.com/W9tUJ2U6TZDmrG99zjKhftLSaVZtxp51ZkDQvKwb0NE/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L2JsdWVza3ktdmlkZW8tZG93bmxvYWRlci9sb2dvLnBuZw.webp) [Bluesky Video Downloader](https://apify.com/bytepulselabs/bluesky-video-downloader?fpr=k8fqp) | ![Facebook Video Downloader](https://images.apifyusercontent.com/s-j8S4L-lDnsbF4AH60bUVWGc4jdjm8w78NPFuUSeeQ/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L2ZhY2Vib29rLXZpZGVvLWRvd25sb2FkZXIvbG9nby5wbmc.webp) [Facebook Video Downloader](https://apify.com/bytepulselabs/facebook-video-downloader?fpr=k8fqp) |
| --- | --- |
| ![Flickr Video Downloader](https://images.apifyusercontent.com/1Cp_TJNRoU2ZpT3VvaAOvMZTO3EIlW-LUiFIF54_qsQ/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L2ZsaWNrci12aWRlby1kb3dubG9hZGVyL2xvZ28ucG5n.webp) [Flickr Video Downloader](https://apify.com/bytepulselabs/flickr-video-downloader?fpr=k8fqp) | ![Instagram Video Downloader](https://images.apifyusercontent.com/vEryPZUfO__JXG845NfCwsmA6bOoYMApP8kIK1jpvdQ/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L2luc3RhZ3JhbS12aWRlby1kb3dubG9hZGVyL2xvZ28ucG5n.webp) [Instagram Video Downloader](https://apify.com/bytepulselabs/instagram-video-downloader?fpr=k8fqp) |
| ![LinkedIn Video Downloader](https://images.apifyusercontent.com/61oAhxQyL3mAfElCf025fIm6kUdLijguzcr9z4IgM9I/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L2xpbmtlZGluLXZpZGVvLWRvd25sb2FkZXIvbG9nby5wbmc.webp) [LinkedIn Video Downloader](https://apify.com/bytepulselabs/linkedin-video-downloader?fpr=k8fqp) | ![Pinterest Video Downloader](https://images.apifyusercontent.com/j3uJ0D0IidUGsjShTbiWfuWt6bCIg3qHFDhsin-ItHw/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L3BpbnRlcmVzdC12aWRlby1kb3dubG9hZGVyL2xvZ28ucG5n.webp) [Pinterest Video Downloader](https://apify.com/bytepulselabs/pinterest-video-downloader?fpr=k8fqp) |
| ![Reddit Video Downloader](https://images.apifyusercontent.com/B8edPLgS_l7h4-oynfiTgZ4csITL9Ks-mHlM0mLDKn0/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L3JlZGRpdC12aWRlby1kb3dubG9hZGVyL2xvZ28ucG5n.webp) [Reddit Video Downloader](https://apify.com/bytepulselabs/reddit-video-downloader?fpr=k8fqp) | ![Snapchat Video Downloader](https://images.apifyusercontent.com/9a6Viqqdk8yjcagGy_BumF2i1_iB-F3giCbhefKzrt8/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L3NuYXBjaGF0LXZpZGVvLWRvd25sb2FkZXIvbG9nby5wbmc.webp) [Snapchat Video Downloader](https://apify.com/bytepulselabs/snapchat-video-downloader?fpr=k8fqp) |
| ![TikTok Video Downloader](https://images.apifyusercontent.com/Wub0gXO1PD2bz8x2BiRlF8s9Y0HCJiJsO9_7IHg1rRs/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L3Rpa3Rvay12aWRlby1kb3dubG9hZGVyL2xvZ28ucG5n.webp) [TikTok Video Downloader](https://apify.com/bytepulselabs/tiktok-video-downloader?fpr=k8fqp) | ![Tumblr Video Downloader](https://images.apifyusercontent.com/n3qhmgQxNItj54VEWtpKZCjBLD0KY1NBc3mwz5FiPj0/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L3R1bWJsci12aWRlby1kb3dubG9hZGVyL2xvZ28ucG5n.webp) [Tumblr Video Downloader](https://apify.com/bytepulselabs/tumblr-video-downloader?fpr=k8fqp) |
| ![Twitch Video Downloader](https://images.apifyusercontent.com/5ZZiHKA9zxVIRvxqeZDxUHTDC4GMKgErBxcShEvBb_4/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L3R3aXRjaC12aWRlby1kb3dubG9hZGVyL2xvZ28ucG5n.webp) [Twitch Video Downloader](https://apify.com/bytepulselabs/twitch-video-downloader?fpr=k8fqp) | ![VK Video Downloader](https://images.apifyusercontent.com/SEu_lO8OErN5dQczN_uyvBOZdjtxDs6FwrXoS4svrls/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L3ZrLXZpZGVvLWRvd25sb2FkZXIvbG9nby5wbmc.webp) [VK Video Downloader](https://apify.com/bytepulselabs/vk-video-downloader?fpr=k8fqp) |
| ![X Video Downloader](https://images.apifyusercontent.com/cR8BLM1MFeEC40Z7d_GrItf7a7k8Usd_DufNglbdRYg/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L3gtdmlkZW8tZG93bmxvYWRlci9sb2dvLnBuZw.webp) [X (Twitter) Video Downloader](https://apify.com/bytepulselabs/x-video-downloader?fpr=k8fqp) | ![YouTube Video Downloader](https://images.apifyusercontent.com/dBpzQSZ2qXnORohD7bylVbcdMM7ElyqACITcZXHcCaw/w:1800/cb:1/aHR0cHM6Ly9wdWItMjExYjE3YzgxNGFmNGZiNjk5M2IxZDkxMjNhZWVkMjEucjIuZGV2L3lvdXR1YmUtdmlkZW8tZG93bmxvYWRlci9sb2dvLnBuZw.webp) [YouTube Video Downloader](https://apify.com/bytepulselabs/youtube-video-downloader?fpr=k8fqp) |

## Your feedback

We're always working on improving our Actors' performance. If you have any technical feedback for Flickr Video Downloader or simply found a bug, please create an issue on the Actor's [Issues tab](https://apify.com/bytepulselabs/flickr-video-downloader/issues?fpr=k8fqp) in Apify Console.

## FAQ

### How can I use Flickr Video Downloader with the Apify API?

The Apify API gives you programmatic access to the Apify platform. [The API](https://apify.com/bytepulselabs/flickr-video-downloader/api?fpr=k8fqp) is organized around RESTful HTTP endpoints that enable you to manage, schedule, and run Apify actors. The API also lets you access any datasets, monitor actor performance, fetch results, create and update versions, and more.

To access the API using Node.js, use the `apify-client` NPM package. To access the API using Python, use the `apify-client` PyPI package.

Check out the [Apify API reference](https://docs.apify.com/api/v2?fpr=k8fqp) docs for full details or click on the [Flickr Video Downloader API tab](https://apify.com/bytepulselabs/flickr-video-downloader/api?fpr=k8fqp) for code examples.

### How much does it cost to use Flickr Video Downloader?

Flickr Video Downloader uses the **Pay-per-event** pricing model, so your costs can be easily calculated: it will cost you **$0.006 for every time the Actor starts**. An additional **$0.06 is charged per every 10 MB video download**.

Given that with the [Apify Free plan](https://apify.com/pricing?fpr=k8fqp), you get **$5 in credits monthly for free**, this tool might be your best free Flickr video downloader of all.