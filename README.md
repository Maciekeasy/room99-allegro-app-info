# Easycommerce checker opinii – Allegro Integration

## Purpose / Cel działania

This application monitors the number of customer reviews on Allegro product listings and sends automated email notifications when new reviews appear.

Aplikacja monitoruje liczbę opinii klientów na ofertach Allegro i wysyła automatyczne powiadomienia e-mail, gdy pojawią się nowe opinie.

## How it works / Jak działa

1. Scheduled triggers run multiple times per day (early morning and afternoon).
2. For each tracked offer, the app queries the Allegro REST API (`/sale/offers/{id}/rating`) to retrieve the current review count.
3. The result is compared against the previously stored count.
4. If new reviews are detected, a summary is written to a Google Sheets spreadsheet and an email notification is sent.
5. Once per day, yesterday's count is overwritten with today's count to prepare for the next comparison cycle.

## Endpoints used / Używane endpointy

| Endpoint | Purpose |
|---|---|
| `GET /sale/offers/{offerId}/rating` | Fetch review count and score for a single offer |
| `GET /sale/offers` | Fetch the full list of active offers |
| `GET /sale/product-offers/{offerId}` | Fetch publication status of an offer |

## Owner / Właściciel

**Company:** EasyCommerce  
**Contact:** maciej.moszkowski@easycommerceweb.pl  
**Website:** https://easycommerceweb.pl
