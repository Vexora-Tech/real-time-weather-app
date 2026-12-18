# Real-Time Weather App

A weather app that fetches current conditions for any city from the OpenWeatherMap API, built with React, Vite, Axios and Tailwind CSS.

## Features

- Search weather by city name
- Current conditions in metric units (°C)
- Loading state while fetching
- Friendly error handling, including "city not found"

## Tech stack

- React 19
- Vite
- Axios
- Tailwind CSS 4
- OpenWeatherMap Current Weather API

## Run locally

You need a free API key from [OpenWeatherMap](https://openweathermap.org/api). Set it as the `API_KEY` constant in `src/App.jsx`, then:

```bash
npm install
npm run dev
```

## Project structure

```text
src/
  App.jsx                  Search state, API call, loading/error handling
  components/SearchBar.jsx City search input
  components/WeatherCart.jsx Weather result card
```
