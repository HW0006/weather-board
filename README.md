# Weather Board 天氣板

A bilingual (English + 繁體中文) weather board for 9 cities: San Jose, Palo Alto, Taipei, Taichung, Syracuse UT, Berlin, Boston, Madrid, and New York City.

雙語（英文＋繁體中文）天氣板，涵蓋 9 個城市：San Jose、Palo Alto、台北、台中、Syracuse UT、Berlin、Boston、Madrid、New York City。

- Live data: Open-Meteo forecast + air quality, fetched in the browser; US weather alerts from the National Weather Service.
- 即時資料：瀏覽器即時抓取 Open-Meteo 預報＋空氣品質；美國警報來自 National Weather Service。
- Rules: umbrella at rain chance ≥30% (wettest-hour chance), jacket when the high is below 65°F, long sleeves below 77°F (25°C).
- 規則：降雨機率 ≥30%（最濕時段機率）帶傘、最高溫低於 65°F 帶外套、低於 77°F（25°C）穿長袖。
- If live data hasn't loaded, the board shows a prominent "Saved forecast — not live" banner with the saved date instead of presenting old data as today.
- 若即時資料尚未載入，天氣板會顯示明顯的「舊預報 — 非即時」橫幅並標明保存日期，不會把舊資料當成今天。

Single-file static page: open `index.html` in any browser.
單一檔案靜態頁面：用任何瀏覽器開啟 `index.html` 即可。
