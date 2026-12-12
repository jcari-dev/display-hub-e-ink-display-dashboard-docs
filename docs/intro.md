---
sidebar_position: 1
---

# Overview

![All Modules Sample](/img/all_modules_sample.jpg)

**Display Hub** puts the things you check every day on a small e-ink screen driven by a Raspberry Pi. You choose and arrange modules in a drag-and-drop web page, and the Pi draws them on the display.

## Modules

- **Traffic**: incidents from the [TomTom Traffic API](https://developer.tomtom.com/traffic-api/documentation).
- **News**: English headlines from The New York Times and Reuters RSS feeds.
- **Stocks**: latest price and daily change through [yfinance](https://pypi.org/project/yfinance/), which reads Yahoo Finance.
- **Weather**: current conditions from the [Open-Meteo API](https://open-meteo.com/).
- **Email**: unfinished. It shows sample text and never connects to a mailbox.

## Highlights

- **Set up from a web page.** Drag modules into place and save; no config files to edit.
- **One-command start.** With Docker and Docker Compose installed, `setup.sh` builds and starts everything.
- **Runs on a Raspberry Pi** with a Waveshare e-paper display. Supported models are listed in the docs.

## Purpose

E-ink displays are **incredible pieces of technology** that are sleek, energy-efficient, and versatile. Yet, they’re often underutilized because of the complexity involved in setting them up. With **Display Hub**, my goal was to break down those barriers. By creating a tool that is not only functional but also **user-friendly** and **accessible**, I want to empower users to unlock the full potential of their e-ink screens.

This project is about more than just showcasing technical skills. It's about proving that even **complex technologies** can be simplified, inspiring more people to explore and enjoy the possibilities of e-ink displays. Whether you're tracking weather, monitoring stocks, or reading news, Display Hub makes it possible with just a few clicks.  

Thank you for exploring Display Hub. I hope it sparks as much joy for you as it has for me while building it!
