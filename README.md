
# WRDB · AI virtual wardrobe for iOS

Photograph your clothes. WRDB recognizes them, organizes your closet, and recommends outfits from what you actually own.

**[Join the TestFlight beta](https://testflight.apple.com/join/ZrMhcRRj)** · **[wrdb.site](https://wrdb.site)** · heading to the App Store

<p>
  <img src="assets/home.png" width="240" alt="WRDB home screen with a daily AI outfit recommendation" />
  <img src="assets/wardrobe.png" width="240" alt="WRDB wardrobe screen with a 55-item closet grid" />
  <img src="assets/social.png" width="240" alt="WRDB social feed with an outfit shared as a post" />
</p>

## Architecture

The product code is private; this is how it fits together.

```mermaid
flowchart LR
    subgraph iOS["iOS app · Swift + SwiftUI"]
    end
    subgraph Cloud["Serverless backend"]
    end
    V[Computer vision<br/>clothing recognition + styling]
    N[wrdb.site · Next.js]
    DA --> S
    DA --> W
    W --> V
    N --> S
```

- **iOS app:** Swift and SwiftUI with Clean Architecture. Dependencies point inward: Presentation → UseCases → Domain, with the Data layer implementing Domain protocols. UseCases are pure logic over protocols, so they test without a network or a simulator.
- **Backend:** Supabase for PostgreSQL, auth, and edge functions; Cloudflare Workers for the endpoints in front of the AI work.
- **AI:** computer-vision models for clothing recognition and styling recommendations, integrated with cloud AI services.
- **Web:** the product site is Next.js.

## Stack

`Swift` `SwiftUI` `Core ML` `Supabase` `PostgreSQL` `Cloudflare Workers` `Next.js` `Computer Vision`

## About this repo

WRDB is a commercial product in active development, so the application code lives in private repositories. This repo exists so the architecture and the product are visible; if you want to go deeper, [get in touch](https://alexmatosolive.com).

Built in Barcelona by [Alex Matos Olive](https://alexmatosolive.com) (Co-founder & CTO) and the WRDB team.
