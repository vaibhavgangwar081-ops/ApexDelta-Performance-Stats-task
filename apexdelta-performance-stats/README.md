# ApexDelta Ventures: Performance Stats Section

Four responsive stat cards in plain HTML and CSS. All values are dummy data.

| Metric | Value |
|---|---|
| Net P&L | Rs 15,442.05 |
| Win rate | 73.9% |
| Max drawdown | Rs -1,377.35 |
| vs Nifty 50 | +4.2% |

## What I changed and why
While exploring the beta I noticed overlapping numbers and uneven spacing in the performance metrics, so this section focuses on fixing those.

| Change | Why |
|---|---|
| Net P&L shown as the main card | It is the first number a trader looks for |
| Card grows on hover, tap or keyboard focus (CSS only) | Lets the user focus on one metric |
| Number size follows card width (`cqi`) | Long values stay inside their card |
| Green and red only for gain and loss, gold as the accent | Quick reading within one accent theme |

## Responsive behaviour
Below 704px (44em) the cards stack. From 704px, Net P&L spans the top and three cards sit below.

## Long-number test
An automated Chromium script put `Rs -1,23,45,678.90` in the Net P&L card, and separately in the Max drawdown card, at 375, 768 and 1440px, including hover states. There was no horizontal overflow and no clipped digits. Not tested: Firefox, Safari, physical devices.

## Run
Open `index.html` in a browser.

## Screenshots
![Desktop](assets/1440px.png)
![Hover state](assets/hover.png)
![Tablet](assets/768px.png)
![Mobile](assets/375px.png)
![Long number](assets/stress-375px.png)

## Author
Vaibhav Patel
