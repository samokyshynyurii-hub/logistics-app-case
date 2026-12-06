# Device Logistics App — case study

**Scan → Activate → Label → Ship.** A desktop app that takes a company phone order from a Google Sheet all the way to a FedEx box.

> This is a case study of a production tool I built and maintain. The code and the data belong to the client and are confidential,
> so this repository contains **no code** — only a description and screens recreated with **sample data**
> (all names, phone numbers, IMEIs, addresses and tracking numbers are made up).

### ▶ Watch the 1-minute video
[![Watch the video](media/logistics-thumbnail.png)](media/logistics-demo.mp4)

## The client
A company that ships corporate phones and tablets to employees of several business clients across the US and Canada
(Verizon, T-Mobile, FirstNet and Telus lines).

## The problem
Every order went through five tools by hand: the order sheet, the inventory, the carrier portal
(activate the line, change the number), label templates and FedEx. It was slow, and it was easy to put the wrong device
or the wrong number into a box.

## What I built
One desktop app (Python) the whole team uses every day:

| | |
|---|---|
| **Barcode scanning station** | Scan the IMEI or the asset tag. The app checks inventory, condition and carrier and blocks mistakes *before* anything is written. |
| **Carrier portal bot** (Selenium) | Signs in with 2FA, resumes and renames the line, changes the number to a local one by ZIP code. Checks the IMEI first, so it never touches the wrong line. A Submit is never repeated blindly. |
| **4x6 device labels** | Printed silently on a thermal printer — no print dialog. |
| **FedEx API** | Preview → create, return labels, cancel. The tracking number goes straight back to the sheet. |
| **Today dashboard** | What to collect, what is ready, what is in transit; calendar and monthly chart. |
| **Inventory** | Devices by model and accessories with low-stock warnings; stock goes down by itself when a box ships. |
| **Client portal bot** | Fills the "shipped" form on a client's portal; a person checks and presses Save. |
| **Built for a team** | Box locking (two people can't ship the same box), a full action log, built-in "Read me" for every bot, auto-updates to every PC with test and release channels. |

## Result
- One screen instead of five tools; the whole team ships from it every day.
- Wrong device / wrong number mistakes are blocked before they reach a box.
- 30 releases in 4 weeks, driven by the team's feedback.

## Screens (sample data)
| Home | Today |
|---|---|
| ![Home](screenshots/1-home.png) | ![Today](screenshots/3-today.png) |

| Ship orders | Inventory |
|---|---|
| ![Ship orders](screenshots/2-ship.png) | ![Inventory](screenshots/4-inventory.png) |

## Tech
Python · Selenium · Google Sheets API + Apps Script web app · FedEx REST API · CustomTkinter · Windows printing (PDF → thermal printer) · Google Drive auto-updater

---

**Need something like this for your team?** I build automation for shipping, inventory and web portals.
[Hire me on Fiverr](https://www.fiverr.com/automate_yuri) · see also [ShipBot](https://github.com/samokyshynyurii-hub/shipbot-demo) (open-source demo).
