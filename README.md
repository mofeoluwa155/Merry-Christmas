# Merry Christmas — From Mofe

A responsive two-page Christmas greeting experience.

## Pages
1. Welcome: first name and favourite colour, with a live personalised preview.
2. Greeting: personalised Christian blessing and two animated gifts.

## Gifts
- Personalised 2027 calendar (correct dates, no holidays).
- Personalised 2026 Certificate of Achievement.

Both PDFs include the discreet **From Mofe** signature.

## Current data behaviour
This first version stores the visitor's name, chosen colour, download counts and feedback in the visitor's browser only. No visitor details are sent to a server and no IP addresses are collected. Connect a dedicated Supabase project and apply appropriate server-side access controls before adding central analytics.

## Run locally
Open `index.html` in a modern browser or serve this directory with a static web server.

PDF generation loads jsPDF from cdnjs on demand, so downloading gifts requires an internet connection.

## Admin centre
Not included in this public repository. It is planned as a separate private website.
