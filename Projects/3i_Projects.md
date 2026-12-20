# 3i Projects: Venue View 360 (VV360)

VV360 is a loyalty rewards management application built with C#, SQL Server and ASP.NET. It brings together ticketing data and reward redemptions for a venue. Short version for interviews: [Self Introduction](../Self%20Introduction.md).

Both clients follow the same pattern: **load ticket data → store and process it in the VV360 DB → serve it to the point of sale (POS) → write redemptions back**. The main difference is how the ticket data arrives.

| | Cavs | Six Flags |
|---|---|---|
| Ticketing source | Veritix server | Ticketing provider's FTP server |
| How data is loaded | VV360 API calls the services hosted on the Veritix server at regular intervals | SSIS jobs check the FTP server at regular intervals |
| POS application | Micros | Clarity |
| What is redeemed | SV and coupons | Coupons |
| Data exchange | Flat files, in a format compatible across the interface | Flat files, in a format compatible across the interface |

*SV is not explained in the original notes; it probably means "stored value".*

---

## Cavs

On a game day at the venue:

1. **Load**: tickets are sold and their data is loaded into the Veritix server. At regular intervals, the VV360 API calls the services hosted there to pull the tickets sold and the details of the members who own them.
2. **Process**: the data is saved in the VV360 DB and processed, for example by applying rules for tickets, members or memberships.
3. **Redeem**: members scan their ticket to redeem SV or coupons in the Micros POS application. Micros calls the web services hosted by the VV360 API to get the data saved in step 2, processes it, and pushes the result back to the VV360 DB.

```text
Veritix server ──> VV360 API ──> VV360 DB (rules applied)
                                   ▲  │
                        redemption │  │ ticket and member data
                                   │  ▼
                          VV360 web services <──> Micros POS <── member scans ticket
```

---

## Six Flags

On a day at the venue:

1. **Load**: the ticketing provider collects the ticket information and stores it as flat files on an FTP server. SSIS jobs built for the Six Flags VV360 app check that server at regular intervals and load the files into the VV360 DB.
2. **Process**: the loaded data is then processed.
3. **Redeem**: members or ticket holders scan their ticket to redeem a coupon, if one applies, in the Clarity POS application. Clarity calls the web services hosted by the VV360 API to get the data saved in step 2, processes it, and pushes the result back to the VV360 DB.

```text
Ticketing provider ──> FTP server ──> SSIS jobs ──> VV360 DB
                                                     ▲  │
                                          redemption │  │ ticket data
                                                     │  ▼
                                            VV360 web services <──> Clarity POS <── member scans ticket
```
