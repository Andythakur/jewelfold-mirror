<img src="assets/banner.png" alt="JewelFold Mirror, AI try-on kiosk" width="100%" />

# JewelFold Mirror

**An AI try-on kiosk for jewellery showrooms.**

A customer stands in front of a large screen and picks a piece on a touch panel. The Mirror takes a live photo and shows the best few images of that customer wearing the jewellery, styled in different settings. A talking assistant guides the whole visit.

> **Showcase page, prototype.** The interface runs on a self-hosted server; the real display hardware comes next. The source code is private.

## The idea

- **Main screen:** a 50 to 70 inch display that shows the customer and the try-on images
- **Touch panel:** a smaller, keyboard-like touchscreen for choosing pieces and options
- **Try-on:** a live photo becomes the best 5 to 7 styled images per selected piece (photo only, by design)
- **Beyond the stock:** the AI can also create new jewellery images that are not in stock
- **A host, not a menu:** the assistant talks, listens and sees the customer through the camera, and every option can be done by chat, by voice or by touch

## Three AIs working together

```mermaid
flowchart LR
    C[Customer] -->|touch, voice, camera| M[Manager AI<br/>routes every command]
    M --> A[Anna<br/>talks, listens, sees]
    M --> I[Image AI<br/>try-on and new designs]
    I --> S[Main screen:<br/>best 5 to 7 images]
    A --> S
```

| AI | Role |
|---|---|
| **Anna** | The conversational host, with a 3D face; chats, hears, speaks and sees |
| **Image AI** | Generates the styled try-on images and new designs ([Anna Design Studio](https://github.com/Andythakur/anna-design-studio)) |
| **Manager AI** | Receives every command and runs it across the other AIs smoothly |

## Interface

The look is "Platinum Noir": a premium dark interface built for big screens, readable from a distance and easy for any customer to use.

## Status

Prototype. The interface is running on the server, built and tested on a laptop with a 32-inch second display. Next: the real large display and touch panel, then live tests in a showroom.

---

<sub>Designed and built by <b>Anmol Thakur</b>, with AI coding agents. © 2026, all rights reserved.</sub>
