![Air Selangor](https://github.com/user-attachments/assets/df03fc34-f758-4c7f-9503-f4c084eb212d)

[![GitHub Repo stars](https://raw.githubusercontent.com/zubir2k/homeassistant-airselangor/badges/stars.svg)](https://github.com/zubir2k/homeassistant-airselangor/stargazers)
[![hacs_badge](https://raw.githubusercontent.com/zubir2k/homeassistant-airselangor/badges/hacs-default.svg)](https://github.com/hacs/default)
[![hacs_badge](https://raw.githubusercontent.com/zubir2k/homeassistant-airselangor/badges/hacs-integration.svg)](https://github.com/hacs/integration)
[![Download Count](https://raw.githubusercontent.com/zubir2k/homeassistant-airselangor/badges/installs.svg)](https://analytics.home-assistant.io/)
[![Buy](https://raw.githubusercontent.com/zubir2k/homeassistant-airselangor/badges/belanja-coffee.svg)](https://zubirco.de/buymecoffee)
[![GitHub Release](https://raw.githubusercontent.com/zubir2k/homeassistant-airselangor/badges/release.svg)](https://github.com/zubir2k/homeassistant-airselangor/releases/)

An **unofficial**, community-built Home Assistant custom integration for [Air Selangor](https://www.airselangor.com) water accounts. Track your water bills, usage, balance and payments for every water account linked to your Air Selangor login.

## Features

- **One login, all accounts**: discovers every water account linked to your Air Selangor user
- **12 months of bills**: usage (m³) and amount (RM) per bill, as sensor attributes
- **Energy dashboard ready**: bill history is imported as long-term statistics (`airselangor:<account>_water` in m³ and `airselangor:<account>_cost` in MYR), so you can add it to the **Water** section on day one ([how it's shown](#energy-dashboard))
- **Household usage**: litres per person per day against Air Selangor's 180 L target (uses the household size set in the app)
- **Balance and payments**: outstanding balance, credit, due date, last payment
- **Re-auth flow**: if your password changes, Home Assistant asks for the new one

## Installation
#### With Marketplace/HACS
[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=zubir2k&repository=homeassistant-airselangor&category=integration)

> [!Tip]
> If you are unable to use the button above, manually search for Air Selangor in Marketplace/HACS.

#### Manual
1. Copy the `airselangor` directory from `custom_components` in this repository and place inside your Home Assistant's `custom_components` directory.
2. Restart Home Assistant
3. Follow the instructions in the `Setup` section

> [!WARNING]
> If installing manually, in order to be alerted about new releases, you will need to subscribe to releases from this repository.

## Setup
[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=airselangor)

> [!Tip]
> If you are unable to use the button above, follow the steps below:
> 1. Navigate to the Home Assistant Integrations page (Settings --> Devices & Services)
> 2. Click the `+ ADD INTEGRATION` button in the lower right-hand corner
> 3. Search for `Air Selangor`

Enter the login ID (IC / passport / company number) and password you use on airselangor.com. If more than one water account is linked, pick the ones to add. Change the selection later from the integration's **Configure** button.

> ⚠️ Air Selangor locks the login after 5 wrong passwords, so double-check before submitting.

## Entities (per water account)

| Entity | Unit | Notes |
|---|---|---|
| `sensor.<name>_latest_bill_usage` | m³ | Attributes: `bill_history` (12 bills), previous bill |
| `sensor.<name>_latest_bill_amount` | MYR | |
| `sensor.<name>_average_monthly_usage` | m³ | Average over the bills returned |
| `sensor.<name>_usage_per_person` | L/person/day | Attributes: household size, 180 L target, `above_target` |
| `sensor.<name>_outstanding_balance` | MYR | Attribute: payment status |
| `sensor.<name>_account_credit` | MYR | Overpayment carried forward |
| `sensor.<name>_due_date` | date | |
| `sensor.<name>_bill_date` | date | |
| `sensor.<name>_last_payment_amount` | MYR | Attributes: method, bank, reference |
| `sensor.<name>_last_payment_date` | date | |
| `sensor.<name>_account_status` | – | Diagnostic: account number, address, smart meter, e-bill |
| `binary_sensor.<name>_payment_due` | – | On when there is a balance to pay; attribute `overdue` |
| `button.<name>_refresh` | – | Diagnostic: fetch the latest data now |

Data is fetched right after you add the account (and on every Home Assistant start), then once every 24 hours. Bills are monthly, so values only change after a new bill or a payment.

For an update on demand, whatever your billing date:

- press the **Refresh** button on the account's device, or
- call the `airselangor.refresh` action (optionally with `config_entry_id` to limit it to one login), e.g. in an automation on your bill date:

```yaml
action: airselangor.refresh
```

## Energy dashboard

### Setting it up

Don't use the sensors above in the Energy dashboard. They show the *latest bill*, not a running total. Use the long-term statistics the integration imports instead:

1. **Settings → Dashboards → Energy → Water consumption → Add water source**
2. Under *Water usage*, pick **Air Selangor &lt;account&gt; water** (`airselangor:<account_number>_water`, m³).
3. Under *Cost*, choose **Use an entity tracking the total costs** and pick **Air Selangor &lt;account&gt; cost** (`airselangor:<account_number>_cost`, MYR).

The last 12 bills are imported on first setup, so the dashboard has a year of history straight away.

### How monthly bills are shown

Air Selangor reads ordinary meters **once a month**, and the portal only shows bill totals. There's no daily or hourly data, so the integration has to estimate how each bill splits across its days.

**1. Each bill is spread evenly over its billing period.** A bill covers the day after the previous bill date up to its own bill date. For example:

| Bill date | Covers | Usage | Shown per day |
|---|---|---|---|
| 21 Aug | 22 Jul – 21 Aug (31 days) | 35 m³ | 1.13 m³ |
| 21 Sep | 22 Aug – 21 Sep (31 days) | 51 m³ | 1.65 m³ |

Every day in a period gets the same value, so a busy weekend and a week away look the same. Cost is spread the same way.

**2. What each view tells you**

| View | Accuracy |
|---|---|
| Day / hour | Not meaningful. Each day's share is one flat value, recorded at 00:00 |
| Week | Total is a fair estimate, but the bars are flat |
| Month / year | Close to real. This is the view to use |

**3. Calendar months mix two bills.** Billing periods rarely start on the 1st. In the example, *August* = 1–21 Aug from the August bill (23.7 m³) + 22–31 Aug from the September bill (16.5 m³) = **40.2 m³**. No bill says 40, but over a full year the totals still add up to your bills exactly.

**4. Data is about a month behind.** Days after your latest bill date stay empty until the next bill is issued. When the daily poll (or a manual refresh) picks up the new bill, the whole period fills in at once. To catch it sooner, run `airselangor.refresh` from an automation a day or two after your usual bill date.

**5. Smart meters.** If Air Selangor fits your premises with a smart meter and starts publishing interval readings, real daily data could replace the estimate. The *Account status* sensor has a `smart_meter` attribute. Please open an issue if yours shows `true`.

## How it works

The integration communicates securely with the Air Selangor portal over HTTPS using your own login credentials to fetch billing and account details.

This is an unofficial community integration and is not officially affiliated with Air Selangor.

## 🗑️ Removal

1. Go to **Settings > Devices & services**, select **Air Selangor**, open the three-dot menu on the entry, and click **Delete**.
2. Open **HACS** (or **Settings > Marketplace** on HA 2026.11+), find **Air Selangor**, and select **Remove**.
3. Restart Home Assistant.

## 📢 Disclaimer & Data Source

### Important Notice & Reliability Disclaimer

This integration retrieves account, billing, payment and household usage information from the online services of **Pengurusan Air Selangor Sdn Bhd (Air Selangor)**, using your own login. Please note:

* **Unofficial Integration & No Liability:** This is an independent, community-driven project and is **not affiliated with, endorsed by, sponsored by, or officially connected to Air Selangor**. It is provided "as is" without warranty of any kind. The maintainer assumes no legal liability for any inaccuracies, delayed updates or billing discrepancies.
* **Verify Critical Information:** Bills, balances, due dates and payment statuses should always be cross-checked against official Air Selangor channels, including the **[Air Selangor Official Portal](https://www.airselangor.com/)** and the Air Selangor mobile app.
* **Upstream Dependencies & Availability:** Proper functioning depends on the availability of upstream endpoints, portal changes, and local network conditions. Session timeouts, upstream schema changes, or service downtime from Air Selangor are beyond the control of this custom component.
* **Your Data Stays With You:** Your login is stored only in your own Home Assistant instance and is sent only to Air Selangor. Nothing is collected by the maintainer.

*By using this integration, you acknowledge and agree that the developer holds no liability for missed notices, delayed updates, or billing discrepancies.*

### Trademarks

"Air Selangor" and the Air Selangor logo are trademarks of Pengurusan Air Selangor Sdn Bhd. The name and logo are used here for identification purposes only, to show which service this integration works with, and do not imply endorsement. If you represent Air Selangor and have concerns, please [open an issue](https://github.com/zubir2k/homeassistant-airselangor/issues).

## 🎖️ Credits & Acknowledgements

* Water account data comes from [Air Selangor](https://www.airselangor.com/) (Pengurusan Air Selangor Sdn Bhd), accessed with each user's own login.

## 📢 Join us

<a href="https://home-assistant.my/projects.html">
  <picture>
    <source media="(prefers-color-scheme: dark)"
      srcset="https://home-assistant.my/badge/ha-malaysia-dark.png">
    <source media="(prefers-color-scheme: light)"
      srcset="https://home-assistant.my/badge/ha-malaysia.png">
    <img alt="Home Assistant Malaysia"
      src="https://home-assistant.my/badge/ha-malaysia.png" width="220">
  </picture>
</a>
