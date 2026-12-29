# Step 1. Invoicing

# NDIS Item Codes and Price Limits 2027

**Unregistered provider | National (not remote) | One-to-one standard support**

## Help with Daily Living

_Assistance With Self-Care Activities_

| When                  | Item number     | Price limit    |
| --------------------- | --------------- | -------------- |
| Weekday day           | 01_011_0107_1_1 | $69.00 /hr     |
| Weekday evening       | 01_015_0107_1_1 | $76.00 /hr     |
| Weekday night (awake) | 01_002_0107_1_1 | $77.00 /hr     |
| Saturday              | 01_013_0107_1_1 | $97.00 /hr     |
| Sunday                | 01_014_0107_1_1 | $125.00 /hr    |
| Public holiday        | 01_012_0107_1_1 | $153.00 /hr    |
| Sleepover             | 01_010_0107_1_1 | $293.00 /night |

## Community Access

_Access Community Social and Rec Activities

| When            | Item number     | Price limit |
| --------------- | --------------- | ----------- |
| Weekday day     | 04_104_0125_6_1 | $58.00 /hr  |
| Weekday evening | 04_103_0125_6_1 | $64.00 /hr  |
| Saturday        | 04_105_0125_6_1 | $82.00 /hr  |
| Sunday          | 04_106_0125_6_1 | $106.00 /hr |
| Public holiday  | 04_102_0125_6_1 | $130.00 /hr |

No night or sleepover item for community access.

## Finding and Keeping a Job

### Getting a job

_Employment Assistance_

| When | Item number     | Price limit |
| ---- | --------------- | ----------- |
| Any  | 10_016_0102_5_3 | $83.00 /hr  |

### Support on the job

_Supports in Employment_

| When            | Item number     | Price limit |
| --------------- | --------------- | ----------- |
| Weekday day     | 04_801_0133_5_1 | $58.00 /hr  |
| Weekday evening | 04_802_0133_5_1 | $64.00 /hr  |
| Saturday        | 04_803_0133_5_1 | $82.00 /hr  |
| Sunday          | 04_804_0133_5_1 | $106.00 /hr |
| Public holiday  | 04_805_0133_5_1 | $130.00 /hr |

## Transport

### Travel to and from the client (provider travel)

Bill two separate lines:

| What                                     | Item number              | Rate                            |
| ---------------------------------------- | ------------------------ | ------------------------------- |
| Travel time                              | Same item as the support | Same hourly rate as the support |
| Km, standard car: Help with Daily Living | 01_799_0107_1_1          | up to $0.99 /km                 |
| Km, standard car: Community Access       | 04_799_0125_6_1          | up to $0.99 /km                 |

- Label the travel time line "Provider travel".
- Time limit each way: 30 minutes in cities and large regional towns (MMM 1–3), 60 minutes in regional and rural areas (MMM 4–5). Ask about remote areas.
- Parking and tolls can be added to the km item at cost.
- Agree travel charges with the client in writing before billing them.
- Ask before billing the trip home, or travel for employment supports.

### Transport with the client (activity based transport)

| Vehicle                         | Item number     | Rate      |
| ------------------------------- | --------------- | --------- |
| Standard car (community access) | 04_590_0125_6_1 | $0.99 /km |

- Agree transport costs with the client first.
- Bill driving time under the hourly support code.

## Time Bands

- **Weekday day:** 6 am to 8 pm.
- **Weekday evening:** starts at or after 8 pm and ends by midnight.
- **Weekday night:** starts before 6 am, or ends after midnight.
- **Crossing time bands:** if one worker delivers the whole shift, the higher rate applies to all of it.

## Before Invoicing

- **Plan-managed and NDIA-managed clients:** these limits apply.
- **Self-managed clients:** these limits don't apply. Use the agreed rate.
- **Invoice details:** your name and ABN, invoice number and date, client name and NDIS number, date of each support, item number, hours or km, rate, line total and invoice total.
- Use the invoice template (Invoice-Template.md).
- If a shift detail, distance or travel time is missing, ask. Never estimate.

## Saving the Invoice
- Save each invoice as a new file in `**/NDIS-Skills/Human/Outbox/`.
- Name it `Invoice {{Invoice_number}} - {{client_name}} - YYYY.MM.DD.md`, using the invoice date.
- Use the next number after the highest existing invoice number across all clients. If you can't tell, ask.
- Never overwrite an existing invoice or the template.
- After saving, give the file name and location. If saving fails, say so and show the invoice.
