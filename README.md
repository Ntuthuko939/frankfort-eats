# Frankfort Eats (first version)

A mobile web app. Customers order food or request an errand; the order opens in WhatsApp.

## Before real customers use it
1. In `index.html`, set `WHATSAPP` to your business number.
2. Replace the sample places with places that have agreed to join, with their real menus and prices.
3. Set `DELIVERY_FEE`, `ERRAND_FEE` and `SERVICE_FEE`.

## Put it online (free, GitHub Pages)
1. Create a public repository, for example `frankfort-eats`.
2. Upload `index.html`.
3. Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save.
4. After a few minutes the link appears on that page.

The repository is public, so anyone can see the number in the file. Use a business number.

## Tracking the driver
The driver shares their live location with the customer on WhatsApp.

## Not included yet
Accounts, a database, a driver app, built-in live tracking, online payment and passenger rides.

## Road donations
Set `ROAD_FUND` only once a registered organisation has agreed to receive and report the money. Until then the option is hidden on the live app (when `WHATSAPP` is set).
