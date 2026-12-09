# Kashmira WorkTrack

A business management system built for a growing business. It brings employees, products, pricing and daily work records into one place, so nobody has to chase paper registers.

> Source code is private (client work). This repository shows what the project does.

## Screenshots

![Production logs](screenshots/worktrack-1.jpg)
*Production logs*

![Task realisation](screenshots/worktrack-2.jpg)
*Task realisation*

## Why I built it

As a business grows, employee details, product information, prices and day-to-day work records spread across notebooks and chats. WorkTrack puts them in one system, so the owner can see who did what and what it cost.

## What it does

- Employee management and tracking
- Product and inventory records
- Product pricing management
- Work allocation and monitoring, with production logs
- One central place for business data
- Organised reports and record keeping
- Built so new modules can be added as the business grows

## How the pieces fit

```mermaid
flowchart LR
    E[Employees] --> W[Work allocation]
    P[Products and pricing] --> W
    W --> L[Production logs]
    L --> T[Task realisation]
    L --> R[Reports]
    T --> R
```

## What changed for the business

- Better visibility into daily operations
- Employee and product information found faster
- Less paperwork and fewer manual errors
- Easier pricing and product management

## What I learned

Turning how people actually work into screens and records. The useful features came from watching the daily routine, not from a feature list.
