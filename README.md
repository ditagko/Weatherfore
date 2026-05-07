# Weatherfore
Real-time weather predictions using Make.com and Telegram. Live on Telegram

# AI Weather Telegram Bot (No-Code Automation)

A fully automated Telegram bot that provides real-time weather updates using Make.com, Open-Meteo API, and Google Gemini AI.

## Overview
This project demonstrates how to build a functional weather assistant without writing traditional code. It connects multiple APIs to fetch, process, and deliver weather data to users instantly.

##  How it Works
1. **Telegram Module**: Receives the city name from the user.
2. **HTTP (Geocoding)**: Converts the city name into coordinates.
3. **HTTP (Weather API)**: Fetches live data (temperature, humidity, wind) from Open-Meteo.
4. **Telegram (Response)**: Sends the final weather report back to the user.

##  Requirements
To replicate this project, you will need:
- A [Make.com](https://www.make.com/) account.
- A Telegram Bot Token (from @BotFather).

## 🔧 Setup
1. Download the `blueprint.json` file from this repository.
2. Create a new Scenario in Make.com.
3. Select **Import Blueprint** and upload the file.
4. Update the connections with your own API Keys.
5. Turn the scheduling **ON**.
