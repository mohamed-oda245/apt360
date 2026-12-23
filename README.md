# Apartment 360

One page that walks a visitor through an apartment as a 360 tour, room by room, with Pannellum doing the viewer.

**Live:** https://mohamed-oda245.github.io/apt360/

## What is invented

The rooms are AI-generated staging, not photographs of a real flat, and the page says so on the screen: "AI-generated staging · not a real property". There is no address, no price and no floor plan, because there is nothing real behind them to quote.

## What it does not do

- It does not list a property. It is a demonstration of the shape a tour page takes.
- It does not collect anything. No form, no phone number, no analytics, nothing sent anywhere.
- It is not a survey. Angles and room sizes in a 360 viewer are not measurements.

## Running it

Open `index.html` in a browser. No build step, no dependencies beyond the Pannellum files committed here.

There are no automated tests. The page is one HTML file and six images, and the only check is opening it and walking through the rooms.
