# Kilowatt Ledger

Work out what each appliance in a home actually costs per month, and which one is eating the bill. One HTML file, no account, no server, nothing sent anywhere.

## Why

Electricity bills are the one recurring cost where the number arrives after the decision. A household knows it pays "about two thousand" a month but not that the air conditioner is 40 percent of it. Once you can see the split, the useful question becomes answerable: which appliance would actually change the bill if I used it less.

## What it does

- List appliances with watts, hours per day and days per month
- Get units (kWh), cost per appliance, monthly and yearly totals
- Set the tariff as slabs, because Indian domestic tariffs are slab-based: the first 100 units at one rate, the next 200 at another, and so on
- See the top loads as a bar chart
- Nothing is stored, nothing is uploaded, the page works offline

## How the maths works

Units per appliance are `watts x hours per day x days per month / 1000`.

The bill is not a flat rate, so the tool applies the slab rates to the total units, taking only the units that fall inside each slab. It then reports an average rate across those slabs and uses that average to attribute cost to each appliance, so the appliance costs add up to the variable part of the bill exactly. The fixed charge is added once, at the end, and is not attributed to any appliance, because it does not vary with use.

## Run it

Open `index.html`. That is the whole install.

## Screenshot

`shot.png` shows the example household: fans, lights, a fridge, an air conditioner, a laptop and a water heater, with the air conditioner as the biggest load.

## Licence

MIT.
