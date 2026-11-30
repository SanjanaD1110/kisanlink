# KisanLink: Pooled Farm-to-Fork Marketplace with Price Transparency

*Smart India Hackathon problem: Multiple intermediaries reduce farmers' earnings and increase consumer prices*

**Name:** Sanjana D  
**Ref No:** 26018683

---

## 1. Problem Understanding

In India, perishable produce such as mango, tomato, banana and leafy vegetables usually passes through several hands before it reaches a consumer: village trader, commission agent, mandi wholesaler, transporter, retailer. Each layer adds a margin, but the farmer rarely sees the final price and often has no bargaining power, because perishables must be sold fast. The result is two-sided loss: farmers earn less, and consumers pay more.

Three root causes drive this:

- **Information gap:** farmers do not know real-time prices in other markets or what consumers pay.
- **Logistics gap:** a small farmer cannot afford to transport 50 kg to a city, so they depend on a trader.
- **Trust gap:** buyers and farmers have no verified, traceable way to deal directly.

## 2. Proposed Solution

**KisanLink** is a mobile-first (Android + web) platform that shortens the chain from *5 layers to 2*: **Farmer → Village Aggregation Point (VAP) → Consumer/Retailer**. It does not try to remove middlemen by force. It replaces their three functions (price discovery, pooling, transport) with transparent technology.

### Core idea: Demand-Pooled Direct Selling

1. Farmers list produce (crop, quantity, harvest date, photo) in their local language by voice or text.
2. Nearby farmers' listings are **pooled** at a Village Aggregation Point (an FPO centre, cooperative or local shop) so that small lots become one truckload.
3. Buyers (households, apartment communities, restaurants, small retailers) place orders against pooled stock.
4. A shared delivery route is auto-planned, so transport cost is split across many orders.
5. Payment is split automatically by UPI: the farmer's share is released on delivery confirmation.

```mermaid
flowchart LR
    F[Farmers list produce] --> V[Village Aggregation Point]
    V --> P[Pooled stock]
    B[Buyers place orders] --> P
    P --> R[Route engine batches delivery]
    R --> D[Delivery confirmed by QR scan]
    D --> U[UPI auto-split payment]
```

## 3. Key Features

- **Live price board:** shows the mandi price, the consumer price and KisanLink's price side by side, so farmers see what they are really missing.
- **Fair price split receipt:** every order shows where each rupee goes (farmer, transport, platform fee, aggregation point). This is the transparency feature that sets the project apart.
- **Voice-first, multilingual UI:** Tamil, Hindi, Telugu and English, with voice input for low-literacy users.
- **Harvest-date freshness tag + QR traceability:** buyers scan a QR code to see the farm, the farmer and the harvest date.
- **Smart pooling and route engine:** groups orders by pincode and cluster, then plans the cheapest delivery route.
- **Price forecast and sell-timing alert:** a simple ML model suggests whether to sell now or wait a day or two, based on historical mandi prices.
- **Offline-friendly:** listings can be created through an SMS/IVR fallback and synced later.

## 4. System Architecture

| Layer | Components |
|---|---|
| Client | React Native app (farmer, buyer), React web dashboard (aggregation point, admin) |
| API | Node.js / Express (or FastAPI) REST services |
| Data | PostgreSQL (orders, users, listings), Redis (live prices cache) |
| Intelligence | Python service: price forecasting (time-series model), clustering for pooling, route optimisation |
| Integrations | UPI payment gateway, Agmarknet / open government mandi price data, SMS gateway, Maps API |
| Trust | QR code generation, ratings, order and payment audit log |

**Flow:** Farmer lists produce → pooled at VAP → buyer orders → route engine batches delivery → delivery confirmed by QR scan → UPI auto-split payment.

## 5. Illustrative Price Split

*Numbers below are illustrative, to show the concept, not measured data.*

| Item | Traditional chain (₹/kg) | KisanLink (₹/kg) |
|---|---|---|
| Farmer receives | 20 | 32 |
| Intermediary margins (3 layers) | 25 | 0 |
| Transport | 5 | 4 |
| Aggregation point + platform fee | 0 | 4 |
| **Consumer pays** | **50** | **40** |

The goal in this example is a higher farmer share and a lower consumer price at the same time, because the margin that disappears is split between both.

## 6. Uniqueness

- Focuses on **pooled last-mile logistics**, not just a listing app, which is the real reason small farmers depend on traders.
- **Per-order fair price split receipt** makes the whole chain visible to both sides.
- **Village Aggregation Points** include existing local players (FPOs, co-operatives, small traders) as paid partners instead of excluding them, which improves adoption.
- **Voice-first and SMS fallback** serves farmers without smartphones or strong literacy.

## 7. Feasibility and Technology Plan

All components rely on existing technology: UPI, open mandi price data, maps and routing APIs, standard ML libraries. A pilot can start with one crop in one district, for example a mango-growing area during season, with 3 to 5 aggregation points and a local delivery vehicle.

**Roadmap**

- **Phase 1 (MVP):** listings, price board, ordering, UPI split, one district.
- **Phase 2:** pooling and route engine, QR traceability, price forecast.
- **Phase 3:** more crops and districts, FPO onboarding, retailer and institutional bulk buyers (hostels, canteens, restaurants).

## 8. Expected Impact

- **Farmers:** higher share of the final price, faster payment, better selling decisions.
- **Consumers:** fresher produce at lower prices, with traceability.
- **Society:** less post-harvest waste because of faster movement, and stronger FPOs and rural micro-entrepreneurs.

## 9. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Farmers distrust the app | Onboard through FPOs, offer voice UI and instant UPI payment |
| Traders resist | Make them aggregation point partners with a transparent fee |
| Spoilage in transit | Freshness tags, short routes, cluster-based dispatch |
| Low connectivity | SMS/IVR fallback and offline-first sync |
| Order volume too small to pool | Start with one crop and pre-orders from apartment communities and institutions |

## 10. Conclusion

KisanLink tackles the real cause of the problem: small farmers depend on intermediaries because they lack price information, transport and trust. By pooling produce, sharing logistics and showing every rupee of the price split, the platform increases farmer earnings and reduces consumer prices together.# kisanlink
KisanLink: a pooled farm-to-fork marketplace that cuts middlemen from 5 layers to 2 using village aggregation points, shared logistics and a per-order fair price split, so farmers earn more and consumers pay less
