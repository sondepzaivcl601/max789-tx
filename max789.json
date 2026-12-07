const express = require('express');
const fs = require('fs');
const path = require('path');

const SOURCE = 'https://taixiu.maksh3979madfw.com/api/luckydice/GetSoiCau';
const OUT = path.join(__dirname, 'max789.json');
const PORT = process.env.PORT || 3000;
const REFRESH_MS = 5000;
const HISTORY_LIMIT = 20;

let cache = { latest: null, history: [] };
let lastError = null;

function toMax789(item) {
  return {
    ket_qua: item.BetSide === 0 ? 'TAI' : 'XIU',
    phien: item.SessionId,
    tong: item.DiceSum,
    update_at: (item.CreatedDate || '').replace('T', ' ').slice(0, 19),
    xuc_xac_1: item.FirstDice,
    xuc_xac_2: item.SecondDice,
    xuc_xac_3: item.ThirdDice
  };
}

async function fetchData() {
  const res = await fetch(SOURCE, {
    headers: { Accept: 'application/json', 'User-Agent': 'Mozilla/5.0' }
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  const list = await res.json();
  if (!Array.isArray(list) || list.length === 0) {
    throw new Error('API khong tra ve mang hop le');
  }
  const mapped = list.map(toMax789);
  return {
    latest: mapped[0],
    history: mapped.slice(0, HISTORY_LIMIT)
  };
}

async function refresh() {
  try {
    const data = await fetchData();
    cache = data;
    lastError = null;
    fs.writeFileSync(OUT, JSON.stringify(data, null, 2), 'utf8');
    console.log(`[${new Date().toISOString()}] phien ${data.latest.phien} - ${data.latest.ket_qua}`);
  } catch (e) {
    lastError = e.message;
    console.error('Refresh loi:', e.message);
  }
}

const app = express();

// 1. Phien moi nhat
app.get('/api/tx/max789', (req, res) => {
  if (!cache.latest) {
    return res.status(503).json({ error: 'Chua co du lieu', detail: lastError });
  }
  res.json(cache.latest);
});

// 2. 20 phien gan nhat
app.get('/api/tx/max789/history', (req, res) => {
  if (!cache.history.length) {
    return res.status(503).json({ error: 'Chua co du lieu', detail: lastError });
  }
  res.json(cache.history);
});

// 3. Health
app.get('/api/tx/max789/health', (req, res) => {
  res.json({
    ok: !!cache.latest,
    lastError,
    phien: cache.latest?.phien ?? null,
    historyCount: cache.history.length
  });
});

app.listen(PORT, () => {
  console.log(`API chay tai http://localhost:${PORT}/api/tx/max789`);
  refresh();
  setInterval(refresh, REFRESH_MS);
});
