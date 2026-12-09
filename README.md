# TradeScope 1.1.0

Browser-based charting workspace for manual technical analysis. No broker execution, automated trading, Buy/Sell signals or copy trading.

## Что нового в 2.6.3

- Столбики объёма внизу графика снова видны по умолчанию. Скрыть или показать: «Ещё → Объём под графиком».

## Что нового в 2.6.1 — исправления

- Лонг/шорт, нарисованный на мелком таймфрейме, на старшем больше не сжимается до невидимой полоски: у позиции есть минимальная ширина на экране.
- Клик по объекту в списке «Объекты» прокручивает график к нему (если он за краем экрана) и снова показывает его, если он был скрыт на этом таймфрейме.

## Что нового в 2.6.0 — бумажная торговля на живом графике

- Кнопка «Бумажный счёт» в шапке (и «Ещё → Бумажная торговля»): виртуальный счёт на 10 000 $, без реальных денег и без ключей бирж.
- Ордера: рыночный, лимитный, стоп. Стоп-лосс и тейк-профит, расчёт количества по риску в % счёта.
- Позиции, ордера и уровни SL/TP видны линиями на графике; стоп и тейк срабатывают по живой цене, в том числе по тикерам не на экране (раз в 15 секунд).
- Вкладки «Позиции», «Ордера», «История»: P/L, комиссия (как в калькуляторе), экспорт CSV, перенос сделок в дневник с тегом «бумажная».

## Что нового в 2.5.1 — исправления
- Позиции «Лонг/Шорт» и другие объекты больше не прыгают и не меняют ширину при смене таймфрейма: точки между свечами раньше ставились в левый край графика.
- Подписи стопа и цели не прилипают к левому краю, когда позиция за пределами загруженной истории.
- В Replay закрытая сделка убирает свою позицию с графика (остаются отметки входа и выхода), поэтому позиции больше не копятся и не дублируются.

## Что нового в 2.5.0 — составные алерты, колонки списков, сектора США
- Составной алерт: до трёх условий (цена, RSI, EMA/SMA, VWAP, объём к среднему, MACD, изменение свечи; выше/ниже/пересекает) через «И» или «ИЛИ», один раз или на каждой новой свече.
- Свои колонки в списках (кнопка с таблицей рядом с выбором списка): изменение за 7 и 30 дней, RSI дневной, объём к среднему, расстояние до годового максимума, ATR %, сила к рынку (к BTC или SPY).
- «Сектора США и сила акций» (меню «Ещё → Анализ»): 11 секторов против SPY за 1, 3 и 6 месяцев, растёт ли линия силы; внутри сектора — акции с силой к сектору и к SPY, кнопка отношения к сектору (например AAPL/XLK). Нужны ключи Alpaca. Только данные, без рекомендаций.

## Что нового в 2.4.0 — типы графиков, интервалы, окна, спреды, шаблоны
- Новые типы графика: линия с маркерами, столбцы, максимум-минимум, Range-бары (всего 16).
- Секундные интервалы (1с, 5с, 15с, 30с — для криптовалют) и свои интервалы: 2м, 10м, 45м, 3ч, 8ч, 2Д, 3Д и любой свой через «＋ Свой интервал…». Свечи собираются из меньшего таймфрейма биржи, поток LIVE тоже.
- До 16 окон (9, 12, 16). Кружок слева в заголовке окна задаёт цвет связки: окна одного цвета показывают один тикер, окно цвета главного графика повторяет его тикер.
- Спреды и отношения: введите в поиске ETH/BTC, BTC*ETH или (на вкладке США) AAPL/SPY — сила акции к индексу. Обновление раз в 10 секунд.
- Шаблоны графика (меню «Ещё → График»): сохраняют тип графика, шкалу, индикаторы и их настройки.

## Что нового в 2.3.0 — инструменты рисования
- Инструментов стало 73 (было 42).
- Линии: инфо-линия (изменение, %, свечи, угол), линия с углом, разъединённый канал, плоский верх/низ, вилы Шиффа и модифицированные вилы Шиффа, путь со стрелкой.
- Фибоначчи и Ганн: круги и дуги Фибоначчи, канал Фибоначчи, временное расширение Фибоначчи, коробка Ганна, квадрат Ганна.
- Паттерны: Cypher, «Три движения», «Треугольник».
- Фигуры: круг, повёрнутый прямоугольник, дуга, кривая, двойная кривая.
- Текст и метки: заметка-стикер, комментарий-облачко, указатель с подписью, флажок, заметка с ценой.
- Измерения: прогноз (цель, %, свечи, дата), проекция движения, шаблон баров (копия участка графика), синусоида, временные циклы.

## Что нового в 2.2.0 — индикаторы и таймер свечи
- Индикаторов стало 71 (было 38). На графике цены: DEMA, TEMA, KAMA, ALMA, LSMA, SMMA, McGinley, Chandelier Exit, Alligator, Fractals.
- Отдельной панелью: Std Dev, Hist. Volatility, Ultimate Osc., Coppock, KST, DPO, Elder Force, Ease of Movement, Accum/Dist, PVT, Volume Osc., Choppiness, Vortex, Mass Index, Fisher Transform, RVI, Bollinger %B, Chande MO, TSI, PPO.
- Индикаторы со старшего таймфрейма: EMA, SMA и RSI с любого ТФ (выбирается в ⚙). Берутся только закрытые свечи старшего ТФ, без заглядывания вперёд.
- Таймер до закрытия свечи под ценой на шкале справа, как в TradingView. Включается и выключается в меню «Ещё → График».

## Что нового в 2.1.0 — бэктест
- Ручной бэктест в Replay: «Купить» / «Продать» открывают позицию со стопом (SL, % от входа) и целью (TP, в R); на графике появляется объект Long/Short, его стоп и цель можно двигать. Позиция закрывается сама, когда свеча задевает стоп или цель (если обе — засчитывается стоп; при гэпе — по цене открытия).
- Таймфрейм можно менять, не выходя из Replay: история показывается только до текущего момента, будущее не подглядывается.
- Начать с другой свечи, с даты или со случайной свечи. Shift+→ — шаг, Shift+↓ — пуск/пауза.
- Итоги: сделки, процент прибыльных, сумма и средний R, profit factor, итог в $ при риске из калькулятора, максимальная просадка, кривая капитала; CSV и запись в дневник с тегом «бэктест»; история бэктестов в меню.
- Ctrl+Z / Ctrl+Y / Ctrl+Shift+Z работают на любой раскладке (русская, иврит) и не мешают отмене текста в полях ввода.

## Что нового в 2.0.1
- Телефон: шапка не заходит под вырез камеры и строку состояния (безопасные отступы экрана), новая раскладка: логотип, поиск, избранное, аккаунт и меню в первой строке; цена и статус во второй; таймфреймы в третьей.

## Что нового в 2.0.0 — новый интерфейс
- Единые линейные иконки вместо смайликов: шапка, меню, панель рисования, объекты, Replay, телефон.
- Меню ⋯ с разделами «Анализ», «График», «Аккаунт и разметка», «Данные»; язык — внизу меню.
- Шапка в одну строку: поиск тикера, новый логотип, меньше кнопок.
- Кнопка аккаунта в шапке: «Войти» или кружок с буквой почты и статусом облака; по нажатию — почта, статус, «Синхронизировать сейчас», «Выйти».
- Новая палитра тёмной и светлой темы.

## Что нового в 1.9.1
- Включён вход через Google: разметка, списки, алерты, дневник и флажки сохраняются в скрытой папке вашего Google Диска и синхронизируются между устройствами.

## Что нового в 1.9.0 — индикатор от индикатора и Вайкофф
- Средняя поверх индикатора: ⚙ в легенде → «Средняя от индикатора» для RSI, ATR, ADX, CCI, OBV, MFI, Williams %R, ROC, Momentum, Chaikin MF, TRIX, AO, BB Width.
- Новая панель «Усилие / результат» (Вайкофф): объём, раскрашенный по соотношению с размахом свечи. Оранжевый — большой объём при узкой свече, синий — широкая свеча при малом объёме.
- Replay: скорости 0.5, 1, 2, 3, 5, 10, 20, 50 свечей в секунду, выбранная скорость запоминается.

## Что нового в 1.8.0 — радар и разбор разметки
- 📡 Радар «цена у моих линий»: все тикеры, где есть мои линии и зоны, по расстоянию от цены до ближайшего объекта; обновляется раз в 30 секунд.
- 🗓 Недельный разбор разметки: какие уровни и зоны за 7 дней пробиты, где было касание без пробоя, какие не тронуты; сработавшие алерты и сделки дневника за неделю.
- 🔗 Ссылка на разметку: вся разметка тикера упаковывается в ссылку, без сервера. Получатель сам решает, добавить её к своей или только посмотреть график.
- ⚑ Цветные флажки у тикеров в списках и фильтр по флажку.
- 🏷 Уровни, нарисованные на другом таймфрейме, подписаны им («1Д», «4ч»), чтобы старшие уровни были видны на младшем графике.

## Что нового в 1.7.0 — дневник, Вайкофф, калькулятор
- 📓 Дневник сделок (меню ⋯ или кнопка на Long/Short): запись со снимком графика, итог в R, статистика (процент удачных, средний R, по сетапам), экспорт CSV.
- Свой чек-лист перед входом, хранится вместе с дневником.
- Разметка по Вайкоффу: метки событий (PS, SC, AR, ST, Spring, UTAD, SOS, LPS и др.) и фазы A–E.
- 📊 Статистика уровня: касания, пробои и отскоки по горизонтальной линии.
- 🧮 Калькулятор позиции: депозит, риск %, комиссия → размер позиции и R/R.
- Дневник и чек-лист синхронизируются вместе с разметкой (после включения входа через Google).

## Что нового в 1.6.0 — скринер и тепловая карта
- ▦ Скринер крипторынка (меню ⋯ или Ctrl+K): все пары USDT Binance (резерв — OKX), колонки цена, изменение за 24 ч, объём, дневной диапазон, положение в диапазоне, RSI 1ч, расстояние до моих линий; фильтры и сортировка; ☆ добавляет в текущий список.
- Тепловая карта 60 самых торгуемых монет: размер — объём, цвет — изменение за 24 ч. Клик открывает график.

## Что нового в 1.5.0 — алерты
- 🔔 на объекте: для линии — пересечение или приближение на N%; для прямоугольника — вход в зону и выход из неё; для Long/Short — цель или стоп.
- Новый алерт: по цене, по индикатору (RSI выше/ниже уровня; цена пересекает EMA 20/50/200, SMA 50/200, VWAP) на своём таймфрейме, по всему списку (изменение за 24 ч больше порога).
- Подготовлен вход через Google и синхронизация разметки, списков и алертов через скрытую папку Google Диска (включится после настройки Client ID).

## Что нового в 1.4.0 — окна и тренировка
- Раскладки на 3, 6 и 8 графиков, у каждого свой тикер и таймфрейм.
- Replay во всех окнах сразу (соседние графики «отматываются» вместе с основным) и учебные сделки: Купить / Продать / Закрыть, итог тренировки.
- 📷 Снимок графика (PNG в загрузки и в буфер обмена), ☀ светлая тема, ⌘ быстрый поиск по Ctrl+K: тикеры, индикаторы, таймфреймы, инструменты, команды.
- Подписи Long/Short полупрозрачные, стоят внутри зон; полные подписи при наведении или выборе.

## Что нового в 1.3.1 — сохранность разметки
- Если терминал открыт в нескольких вкладках, они больше не затирают разметку друг друга: изменения из одной вкладки сразу появляются в другой.
- Автоматическая «История разметки» (меню ⋯): копии при удалении объектов, при открытии терминала и каждые 3 минуты работы; восстановление в один клик.

## Что нового в 1.3.0 — индикаторы и типы графика
- 27 новых индикаторов. На графике: EMA 200, SMA 50/200, WMA, Hull MA, VWMA, Keltner, Donchian, Envelope, Supertrend, Parabolic SAR, Pivot Points, ZigZag, профиль объёма видимой области (POC и зона 70%). Отдельной панелью: ADX/DMI, CCI, OBV, MFI, Williams %R, ROC, Momentum, Chaikin MF, Stoch RSI, Aroon, TRIX, Awesome Oscillator, BB Width.
- 6 новых типов графика: базовая линия, ступенчатая линия, Ренко, линейный прорыв, Каги, крестики-нолики (шаг считается автоматически по ATR 14).
- Сравнение с другими тикерами (до 3) прямо на графике.
- Длинный список индикаторов в легенде сворачивается, панели осцилляторов занимают не больше половины высоты.

## Что нового в 1.2.0 — рисование
- 21 новый инструмент: стрелка, перекрестие, канал регрессии, вилы Эндрюса, временные зоны и веер Фибоначчи, веер Ганна, циклические линии, паттерны XABCD и ABCD, «Голова и плечи», волны Эллиотта (импульс и коррекция), эллипс, треугольник, кисть, маркер-выделитель, диапазон дат, диапазон дат и цены, привязанный VWAP, ценовая метка, метки вверх/вниз.
- Панель инструментов сгруппирована (Линии, Фибоначчи и Ганн, Паттерны, Фигуры, Измерения, Текст) — стрелка у кнопки открывает группу; горячие клавиши Alt+буква.
- Видимость объекта по таймфреймам (кнопка ⏱) и «запомнить стиль для новых объектов» (★).
- Разметка видна и во втором/четвёртом окне, если там тот же тикер.
- Подписи Long/Short стали меньше и не закрывают график.

## Что нового в 1.1.0
- Три языка интерфейса: русский, English, עברית (иврит — справа налево). Переключатель в меню ⋯ (на широком экране — ещё и в шапке). Выбор запоминается; при первом входе язык берётся из браузера.
- У каждого окна в режимах 2 и 4 графика — свой таймфрейм (или «как основной»). Выбор и раскладка окон запоминаются.
- Шкала времени подписывается на выбранном языке.

## Included
- Binance spot USDT market catalog (loaded dynamically from `exchangeInfo`).
- Binance REST klines, 24-hour ticker snapshot and kline WebSocket updates.
- Candlesticks and base-asset traded volume histogram.
- Timeframes, 1/2/4 chart layouts, selected indicators, horizontal levels, trend lines, Fibonacci retracement, Undo/Redo drawing history (toolbar and Ctrl/Cmd+Z, Ctrl/Cmd+Y), price alerts and CSV export.
- Browser-local workspace persistence, installable PWA shell and an in-app Binance REST/WebSocket diagnostic check.

## Data truth and scope
- Crypto: Binance spot symbols; if Binance is unreachable from the network (for example HTTP 451), the same USDT pair is loaded from OKX public market data and labelled OKX.
- Only Binance/OKX spot symbols are supported by the current crypto adapter. The catalog is not all crypto assets, all exchanges, or derivatives.
- US equities: Alpaca free plan (IEX only). Tel Aviv Stock Exchange (TASE) is not connected yet: EODHD does not allow browser (CORS) requests, a small proxy is required.
- The app must show LIVE only after the Binance WebSocket handshake succeeds. REST history/snapshots alone are not a live stream.
- Binance public endpoints may be unavailable or rate-limited in some regions/networks. A WebSocket reconnect is attempted with capped exponential backoff.
- Volume is the volume field returned by Binance spot klines, denominated in the candle's base asset (not quote-currency turnover).
- VWAP currently resets by UTC day but is calculated only over candles loaded into the chart; if the loaded history begins mid-session, the first partial day's VWAP is incomplete.
- Indicator calculations are charting aids; validate formulas and settings before relying on them for research.
- Drawings, alerts and preferences are local to this browser/device. No cloud synchronization exists.

## Known limitations (not yet implemented)
- Secondary charts refresh every 20 s from REST, not from a dedicated live stream.
- US equities and TASE data adapters, symbol master/search, licensing/entitlements and delayed/live labels.
- Server-side persistence, account sync, data-provider abstraction and automated browser test suite.

## Changes in 1.0.0
- New interface: one-row header (symbol, timeframes, chart type, scale, indicators, Replay, layout, data status), chart fills the window height, OHLC legend and indicator chips on the chart, right panel with tabs (Lists, Objects, Alerts), menu "⋯" for rarely used actions. Phone: bottom tab bar, drawing tools behind the ✏ button.
- Drawing like TradingView: Shift snaps lines to 0/45/90°, makes a square rectangle and locks the axis when dragging an object; Ctrl/Cmd temporarily toggles the magnet; Ctrl+drag copies.
- New tools: parallel channel, Fibonacci extension, price range, text, callout. Objects list with type filter, note search and all-tickers journal; notes, lock, hide, double-click edit.
- OKX fallback for crypto (REST + WebSocket), chart types (candles, hollow, bars, Heikin Ashi, line, area), log and percent scale.
- Indicator settings (periods, Bollinger width, MACD 12/26/9 with histogram), oscillator panes aligned and scrolled with the main chart.
- Bar Replay (pick a candle, play/step/speed), go to date (loads older history as needed).
- 2–4 charts: own ticker per window, synchronised time range and crosshair.
- Several watchlists with prices and 24 h change, filter "price near my line".
- Alerts on lines (horizontal, trend, ray, extended), toast, sound and trigger log; price alerts also checked for list tickers in the background while the app is open.
- Export/import of drawings, lists, alerts and settings to a JSON file (API keys are never exported).

## Changes in 0.9.0
- Long / Short position tools: entry, stop and target zones with % and risk/reward; handles move entry, stop, target and the right edge. Manual drawing aid only, no orders and no signals.
- Fixed Range Volume Profile: volume by price over a chosen time range (30 bins, up/down split, POC, 70% value area). Volume of each candle is spread evenly across its high-low range (approximation from candles, not tick data).
- Long history: scrolling left loads older candles (Binance `endTime`, Alpaca `end`) in pages of 1000.
- Ctrl/⌘ + drag on an object copies it; Ctrl+C / Ctrl+V copy and paste (also to another ticker).

## Changes in 0.8.0 (TradingView-style drawing)
- New drawing engine on a canvas layer above the chart: the shape is visible and follows the cursor from the first point (press-drag-release, or click-move-click).
- Tools (left toolbar): trend line, ray, extended line, horizontal line, horizontal ray, vertical line, rectangle, Fibonacci retracement, ruler (price/% /bars, temporary).
- Magnet (snap to candle O/H/L/C), "keep tool" lock, per-object colour, width and dash, price labels on the axis, handles to reshape, drag to move, Delete/Esc.
- Points can be placed in the empty area to the right of the last candle (future).
- Touch: drawing and dragging work on phones (page does not scroll while drawing).
- Undo/Redo (Ctrl+Z / Ctrl+Y) for add, move, restyle, delete, clear.

## Changes in 0.7.0 (US stocks via Alpaca)
- "Акции" tab: US stocks (NASDAQ/NYSE) through Alpaca Market Data, free Basic plan, `feed=iex`.
- History: Alpaca bars (split-adjusted), up to 1000 bars per timeframe. Live: Alpaca IEX WebSocket trades update the last candle.
- Data truth: IEX is a single exchange — real trades in real time, but only part of total US volume. Status shows "Alpaca IEX · LIVE", never full-market LIVE. Volume is IEX volume.
- Free plan allows one WebSocket connection per account: a second tab/device shows an explicit message.
- Ticker search from Alpaca assets list (NASDAQ, NYSE, ARCA, AMEX, BATS).
- Keys are entered in "Источники данных" and stored only in this browser's localStorage; they are never in the repository.
- Daily/weekly/monthly live updates only modify the last loaded candle.

## Changes in 0.6.1
- Fixed: clicking a pair in the side list did nothing (no handler).
- Favorites: ☆ next to the ticker adds/removes it; the side list is your favorites, saved in this browser.
- Mobile: the indicators/drawing toolbar is one horizontally scrollable row.

## Changes in 0.6.0 (drawing tools)
- Fixed: trend lines and Fibonacci could never be completed in 0.5.x (second click was unreachable) and trend data used `price` instead of `value`.
- Click a drawing to select it (highlighted blue); drag to move; drag a trend/Fibonacci endpoint to reshape.
- Delete selected object with the toolbar button or Delete/Backspace; Esc cancels drawing mode / selection.
- Undo/Redo covers add, move and delete. Markup is saved per ticker in this browser and restored on reload.
- Drawings are rendered separately from indicators, so live ticks no longer redraw them.

## Changes in 0.5.4
- Fixed: the chart never loaded data in 0.5.3 (main chart header lost its `chartTitle`/`chartHint` ids after layout rebuild, causing a TypeError before candles were drawn).
- Fixed: CSV export joined rows with a literal `\n` instead of a newline.
- Fixed: secondary charts (2/4 layouts) now show volume.
- Fixed: indicators/oscillators are no longer rebuilt on every WebSocket tick (throttled to once per 2 s, immediately on a new candle).
- Fixed: "Object is disposed" errors from stale resize observers after layout changes.
- Added `sw.js` (network-first app shell cache; market data is never cached), PNG icons for Android install.
- Lightweight Charts 4.2.2 is now bundled in `lib/` (Apache 2.0, see `lib/LICENSE-lightweight-charts.txt`) instead of a CDN.

## Run / publish
Serve this directory over HTTPS or localhost. Published with GitHub Pages from the `main` branch root. Previous versions are kept as git tags (`v0.5.3`, `v0.5.4`, ...).
