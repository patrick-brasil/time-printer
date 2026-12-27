# Time Printer

Upload a video once, pick a time, and it posts.

This is a web app. Its source code is private.

## The problem

Posting at the right time means being there at that time. My other systems also needed a way to post what they make.

## Where each platform stands

| Platform | Status |
| --- | --- |
| YouTube | Live, and used by my other systems |
| TikTok | Built, waiting on platform approval or setup |
| Facebook | Built, waiting on platform approval or setup |
| Instagram | Built, waiting on platform approval or setup |

## How a post goes out

```mermaid
sequenceDiagram
    participant U as Person or my other system
    participant T as Time Printer
    participant Y as YouTube
    U->>T: Upload the video once
    U->>T: Pick a time
    Note over T: Waits until that time
    T->>Y: Post the video
```

## What is proven, and what is not

YouTube posting works and is in use.

Posting to TikTok, Facebook and Instagram is not live, so I don't count it as working. I also have no published numbers on users, uptime or failed posts.

## Want to see it? Reach out

Patrick Brasil

pepe@p2e.com.br

407-955-9666
