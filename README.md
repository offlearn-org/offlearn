# OffLearn

**A free offline learning assistant for Windows, macOS and Linux servers.**
Website: **[offlearn.org](https://offlearn.org)**

OffLearn answers questions from a library kept on the machine itself and shows
the passages each answer came from. If the library has nothing relevant, it
says so. Phones, tablets and Chromebooks can use it through a web browser,
from a computer or server running it. Once installed, it needs no internet
connection, has no accounts and sends nothing anywhere.

## What's included

- English Wikipedia: the opening section of every article, over seven million
- A first-aid guide, with emergency numbers and helplines for 195 countries and territories
- School packs for maths, English and geography, including worked maths problems

## What it does

- Answers questions from the library, and shows the passages each answer came from
- Works out maths exactly, from arithmetic and percentages to fractions and equations, and shows the working
- Sets practice questions and marks the answers
- Helps with writing: rewording, checking or translating a piece of text, labelled as its own work rather than the library's
- Puts emergencies first: the emergency number for your country, then the first-aid steps
- Answers a message about crisis or abuse with a helpline for your country

It is meant for homes, schools, libraries and organisations where internet
access is slow, expensive or unavailable. It runs on a single computer, or on
a server that a whole school or office can reach from any web browser.
Phones, tablets and Chromebooks cannot run it themselves but can use it
from a server; this was checked in Chrome on Android and Safari on iOS.

## Install

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/)
(Windows, macOS) or [Docker Engine](https://docs.docker.com/engine/install/)
(Linux), then run:

```
docker run -d --name offlearn -p 127.0.0.1:8800:8800 --restart unless-stopped ghcr.io/offlearn-org/offlearn:full
```

Wait about a minute, then open http://localhost:8800 and choose your country.

| | |
|---|---|
| Operating system | Windows 10 or 11 (64-bit), macOS (Apple silicon or Intel), or a 64-bit Linux server (x86 or ARM) |
| Memory | 8 GB in the computer; OffLearn itself uses about 3 GB of it |
| Disk space | About 18 GB |
| Download | About 6 GB, once |

Serving a whole network, installing on a computer without internet from a USB
copy, updating and troubleshooting:
**[offlearn.org/download](https://offlearn.org/download)**.

## More

- [Test results](https://offlearn.org/results): measured results with dates and known misses, and the platforms each release was checked on
- [About](https://offlearn.org/about): what OffLearn is, its aim, and what it does not do
- [Terms and licences](https://offlearn.org/licences): by downloading OffLearn you agree to its terms of use
- [Privacy](https://offlearn.org/privacy-policy)
- Questions, corrections and wrong emergency numbers: the [contact form](https://offlearn.org/contact)

OffLearn is a study aid. It is not medical or legal advice, and it is not an
emergency service: in an emergency, call your local emergency number.
