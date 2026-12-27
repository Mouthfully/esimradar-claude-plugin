---
name: set-up-travel-esim
description: Help someone install a travel eSIM, switch it on after landing, or fix one that has no signal or no internet. Use for eSIM setup on iPhone, Pixel or Samsung Galaxy, a QR code that fails, "Activating", or mobile data that does not work abroad.
---

# Set up or fix a travel eSIM

Find out which phone it is and where the person is: at home, or already abroad. Then give
only the steps for that case, one block at a time.

**Rule before all others: do not delete the eSIM to start again.** Most can be installed
only once, so a working plan can be lost.

## At home, before the trip

1. Check when the plan's days start. On most plans that is the first connection abroad,
   so installing early costs nothing. If they start at installation, install after
   landing, on wifi. If they start at purchase, buy on the day of travel. If the start is
   not clear, ask the provider before installing. An unused plan can also expire, or start
   by itself, some weeks or months after you buy it, even with the line off, so check that
   date. Turkey is an exception: many eSIM shops and apps do not open there, so buy and
   install before the flight, with enough data for the whole stay.
2. Check the phone: dial `*#06#`. An EID number means that it takes an eSIM. No
   EID is not yet a no: look for "Add eSIM" in the SIM settings. A phone locked to a carrier
   can refuse it.
3. On wifi, add the eSIM with the QR code or in the provider's app. It takes a few minutes.
4. Name the line after the country, and leave it off until landing unless the provider
   says otherwise.

| Phone | Add an eSIM |
|---|---|
| iPhone | Settings, Cellular, Add eSIM |
| Pixel | Settings, Network & internet, SIMs, Add SIM |
| Galaxy | Settings, Connections, SIM manager, Add eSIM |

Menus differ a little between versions. On some iPhones Cellular is called Mobile Data or
Mobile Service.

## After landing

1. Turn the travel line on.
2. Choose it for mobile data, and turn off automatic data switching (iPhone: Allow
   Cellular Data Switching), or the phone may use the home line.
3. Turn data roaming **on** for the travel line and leave it **off** for the home line, or
   the home carrier may charge.
4. Wait up to ten minutes, turn wifi off and open a web page.

## It does not work

| What the phone shows | First thing to do |
|---|---|
| "Activating", still at home | Nothing. It finishes in the country of the plan |
| "Activating", in the country | Data roaming on, airplane mode on for 15 seconds, then off |
| No bars | Check that the line and its data roaming are on, then airplane mode on for 15 seconds, then off |
| Bars, but nothing loads | Data roaming on, then the travel line for mobile data |
| Worked yesterday | Check that the travel line is still on. Then look in the provider's app: data left, days left, country covered |
| "This code is no longer valid" | If the line is already in the list of SIMs, it is installed. If not, ask the provider |
| The QR code does not scan | Ask the provider for the SM-DP+ address and the activation code. iPhone: Add eSIM, Enter Details Manually, two fields. Most Android phones want one line: `1$address$code` |

Test after each step with wifi off, and stop as soon as a page loads. Still nothing:

1. Restart the phone.
2. Turn off automatic network selection and pick a network of the plan. `get_esim_plan`
   can name them for a plan found earlier with these tools. Turn automatic on again later.
3. Compare the APN with the one in the provider's app or email. Never guess an
   APN. Take a photo of the screen first, and put the old value back if the new one does not
   help.
4. Turn off a VPN and any data saver.
5. Write to the provider, not to the carrier at home: country, network name at the top
   of the screen, time, what happens, and a screenshot of the line's settings.

A reset of the network settings comes last. It also erases wifi passwords and can turn data
roaming off again. Never choose an option that erases eSIMs.

## Limits

- You cannot see the phone, the order or the account. Do not say that something is fixed
  until the user says so.
- Never ask for a QR code, an activation code, a password or an ID. Whoever has the code
  can use the plan.
- For refunds or support, `get_esim_provider` says what is known about the company.
- Suggest a new plan only when the old one cannot be saved, or when the user asks. Then use
  `plan_esim_trip`, and add one line: eSIMradar may earn a commission when someone buys
  through its site, and that plays no part in which plans are returned or in their order.
