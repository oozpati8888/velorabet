const express = require("express");
const path = require("path");
require("dotenv").config();

const app = express();
const PORT = 3000;

app.use(express.json());

// VeloraBet-Dateien im Browser bereitstellen
app.use(express.static(__dirname));

let liveCache = null;
let cacheTime = 0;

let todayCache = null;
let todayCacheTime = 0;

// Echte Live-Fußballspiele von API-Football abrufen
app.get("/api/live", async (req, res) => {
const now = Date.now();

// Cache: nicht bei jedem Seitenaufruf die API belasten
if (liveCache && now - cacheTime <20 * 60 * 1000) {
return res.json(liveCache);
}

try {
const response = await fetch(
"https://v3.football.api-sports.io/fixtures?live=all",
{
headers: {
"x-apisports-key": process.env.FOOTBALL_API_KEY
}
}
);

if (!response.ok) {
const apiError = await response.text();

console.error(
"API-Football Fehler:",
response.status,
apiError
);

return res.status(response.status).json({
error: "API-Football konnte die Live-Daten nicht liefern."
});
}

const data = await response.json();

// Türkische Spiele zuerst anzeigen
const matches = (data.response || []).sort((a, b) => {
const aTurkey = a.league.country === "Turkey" ? 1 : 0;
const bTurkey = b.league.country === "Turkey" ? 1 : 0;
return bTurkey - aTurkey;
});

liveCache = {
updatedAt: new Date().toISOString(),
matches
};

cacheTime = now;


res.json(liveCache);
} catch (error) {
console.error("Live API Fehler:", error.message);

res.status(500).json({
error: "Live-Daten konnten nicht geladen werden."
});
}
});

app.listen(PORT, () => {
console.log(`VeloraBet läuft: http://localhost:${PORT}`);
});

app.get("/api/today", async (req, res) => {
const now = Date.now();

// Cache: 30 Minuten
if (todayCache && now - todayCacheTime < 30 * 60 * 1000) {
return res.json(todayCache);
}

try {
// Heutiges Datum in türkischer Zeitzone
const dateParts = new Intl.DateTimeFormat("en-CA", {
timeZone: "Europe/Istanbul",
year: "numeric",
month: "2-digit",
day: "2-digit"
}).formatToParts(new Date());

const year = dateParts.find(p => p.type === "year").value;
const month = dateParts.find(p => p.type === "month").value;
const day = dateParts.find(p => p.type === "day").value;

const today = `${year}-${month}-${day}`;

const response = await fetch(
`https://v3.football.api-sports.io/fixtures?date=${today}&timezone=Europe%2FIstanbul`,
{
headers: {
"x-apisports-key": process.env.FOOTBALL_API_KEY
}
}
);

if (!response.ok) {
return res.status(response.status).json({
error: "API-Football konnte die heutigen Spiele nicht laden."
});
}

const data = await response.json();

const matches = (data.response || []).sort((a, b) => {
const aTurkey =
a.league?.country === "Turkey" ||
a.league?.country === "Türkiye" ? 1 : 0;

const bTurkey =
b.league?.country === "Turkey" ||
b.league?.country === "Türkiye" ? 1 : 0;

return bTurkey - aTurkey;
});

todayCache = {
date: today,
updatedAt: new Date().toISOString(),
matches
};

todayCacheTime = now;

res.json(todayCache);

} catch (error) {
console.error("Today API Fehler:", error.message);

res.status(500).json({
error: "Die heutigen Spiele konnten nicht geladen werden."
});
}
});

const fixturesCache = {};

app.get("/api/fixtures", async (req, res) => {
const date = req.query.date;

if (!date || !/^\d{4}-\d{2}-\d{2}$/.test(date)) {
return res.status(400).json({
error: "Bitte ein Datum im Format YYYY-MM-DD angeben."
});
}

const now = Date.now();

if (
fixturesCache[date] &&
now - fixturesCache[date].time < 20 * 60 * 1000
) {
return res.json(fixturesCache[date].data);
}

try {
const response = await fetch(
`https://v3.football.api-sports.io/fixtures?date=${date}`,
{
headers: {
"x-apisports-key": process.env.FOOTBALL_API_KEY
}
}
);

if (!response.ok) {
return res.status(response.status).json({
error: "Spielplan konnte nicht geladen werden."
});
}

const data = await response.json();

const matches = (data.response || []).sort((a, b) => {
const aTurkey =
a.league.country === "Turkey" ||
a.league.country === "Türkiye";

const bTurkey =
b.league.country === "Turkey" ||
b.league.country === "Türkiye";

return Number(bTurkey) - Number(aTurkey);
});

const result = {
date,
total: matches.length,
matches
};

fixturesCache[date] = {
time: now,
data: result
};

res.json(result);
} catch (error) {
console.error("Spielplan-API Fehler:", error.message);

res.status(500).json({
error: "Spielplan konnte nicht geladen werden."
});
}
});




