<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-cloud3-restfulcall.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# RESTful Calls and Wireshark

A RESTful URL names a thing, and the HTTP verb says what to do with it. Today we read URLs as nouns, then watch a real HTTP request cross the network with Wireshark.

**By the end of today you can:**

- Name the noun and the verb in a RESTful call
- Find arrays and objects inside a JSON result
- Read a captured HTTP exchange and name the protocol layers that carry it

<details><summary>Speaker notes</summary>

The first half is quick and conceptual. The second half is hands-on and needs Wireshark installed, so ask students to install it before class if possible.

</details>

## A URL Is a Noun

Look at this address: <https://twitter.com/NSF/status/1299367852374450185>

**Discuss:**

- Which part of the URL is the tweet ID?
- How do we know which user made the tweet?
- Which CRUD verb and which HTTP verb does this URL carry? What is the noun?
- What changes in the URL to get a different tweet from the same user?

<details><summary>Speaker notes</summary>

The ID is the last number and the user is the second segment. Reading the page is a Read, which is GET. The tweet is the noun. A different tweet changes only the ID.

</details>

## A RESTful Exchange

![A RESTful exchange diagram](https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/images/restfulexchange.png)

**Do:** Open the [Weather Client Example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FWeatherClientExample.zip&title=Weather%20Client%20Example) and change it to print the length of daylight (between sunrise and sunset) in hours, minutes and seconds. The times are Unix epoch time: the number of seconds since January 1, 1970.

<details><summary>Speaker notes</summary>

Subtract sunrise from sunset, then divide by 3600 for hours and by 60 for minutes. Epoch time is just a count of seconds, so the arithmetic is ordinary.

</details>

## Capture a Request

So far an HTTP request has been one line of code that returns JSON. Let's watch the packets.

**Do:**

1. Install [Wireshark](https://www.wireshark.org/download.html) and accept the defaults, including the packet-capture driver.
2. Open it and double-click your active network interface (the one whose sparkline is moving, often `Wi-Fi`, `en0` or `eth0`).
3. In the display filter bar, type `http` and press Enter.
4. In a terminal, run the command below. We use `http://` and not `https://` so the traffic stays readable.
5. Click the red square to stop the capture.

```
curl http://httpbin.org/get
```

<details><summary>Speaker notes</summary>

Expect a few students to pick the wrong interface. If a laptop shows no packets, have a partner capture and share the screen. The scrolling before the filter shows how chatty a machine is.

</details>

## Read the Layers

Click the packet whose Info column says `GET /get HTTP/1.1`. The middle pane shows the packet layer by layer.

| Layer | What you see | What it is for |
|---|---|---|
| Frame | Size in bytes, arrival time | Wireshark's record of the capture |
| Ethernet II | Two MAC addresses | Delivery to the next hop (your router) |
| Internet Protocol | Your IP address and the server's | Delivery across the Internet |
| TCP | Source port (a random high number), destination port 80, sequence numbers | A reliable byte stream; port 80 tells the server the stream is for the web server |
| HTTP | `GET /get HTTP/1.1`, `Host: httpbin.org`, `User-Agent: curl/...` | The request itself, in readable text |

The HTTP text rides inside TCP, which rides inside IP, which rides inside Ethernet. Each layer is addressed to a different reader.

**Discuss:** In your capture, what are the source and destination ports? Which one identifies the web server, and what is the other for?

<details><summary>Speaker notes</summary>

This is the protocol stack from the networking course, live. The destination is port 80, and the source is a random port that lets the reply find the right program.

</details>

## Follow the Conversation

Right-click the `GET` packet and choose **Follow, then HTTP Stream** (or TCP Stream). Wireshark shows the request in one color and the response in another: `HTTP/1.1 200 OK`, `Content-Type: application/json`, then the JSON body. Your client library parses this text for you.

Scroll up from the `GET`. You should see three TCP packets, `[SYN]`, `[SYN, ACK]` and `[ACK]`: the handshake that opened the connection. A DNS query for `httpbin.org` may come before those.

**Do:** In the transcript, mark the request line, one request header, the response status line and the `Content-Type` header.

**Discuss:** Which CRUD operation and which RESTful noun does the request line express?

<details><summary>Speaker notes</summary>

Have students name each part out loud. The handshake is a good place to say that TCP is why the page loads reliably.

</details>

## Your Own Requests

**Do:** Capture again while you run the Weather Client example. Find its request. What is the resource path, and which query parameters does it carry?

Then capture `curl https://httpbin.org/get` and filter on `tcp.port == 443`. You can still see the IP addresses, the ports and a `TLS Client Hello`. The HTTP request and the JSON are gone, replaced by `Application Data`.

**Discuss:** What does this tell you about (a) what an eavesdropper on public Wi-Fi can and cannot learn about your users, and (b) why production RESTful services always use HTTPS even though it makes debugging with Wireshark harder?

<details><summary>Speaker notes</summary>

To debug your own HTTPS service, use the browser's Network tab or a proxy such as mitmproxy, which can decrypt traffic you are allowed to see. See the [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) for more.

</details>

## Wrap-Up

**After class:** Continue with [RESTful Service Clients](liascript-cloud4-restclient.md).
