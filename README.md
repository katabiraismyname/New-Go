# PhoneBridge

PhoneBridge is an early-stage project exploring a network built from participating phones. The idea is for each phone to act like a small relay, passing data to nearby phones so that information can travel beyond the range of one device, without using the internet or mobile network for the phone-to-phone links.

## The vision

Solomon Katabira imagines people installing an app that allows their phones to help form a shared, independent network. As more people participate, the network could reach more places and potentially find another route when a phone leaves or a link fails. More phones do not automatically make each individual radio signal stronger.

The longer-term goal is to explore whether such a network could reach websites and other online services without relying on the existing internet. This is a research goal, not a working feature: a service computer would need a physical path to the network and compatible communication. Services such as banking or messaging may also require access permission or changes on their side. No communication is possible when all paths are disconnected.

## How the idea could work

1. A person requests information on their phone.
2. Their phone passes the request to a nearby participating phone.
3. Other participating phones relay the request across the network.
4. If an unbroken, compatible path reaches the destination computer, it can respond through the network.

Nearby devices might use technologies such as Wi-Fi or Bluetooth, subject to phone capabilities and operating-system restrictions. Routing, privacy, consent, security, battery use, coverage and performance all need investigation. A phone cannot connect to a distant phone without a suitable communication path.

## First experiment

Test whether three phones can pass a simple message from A to C through B, without an internet connection. Record the devices used, setup, distance, results and limits. This is a proposed experiment, not a completed test or a functioning app.

## Project status

Concept and research stage. There is no working application in this repository yet. Mesh networking and phone-to-phone communication already exist; the project will investigate what improvements or new approach PhoneBridge can contribute.
