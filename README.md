# «СтейНау» — модуль бізнес-логіки бронювання, версія 1.0.0

Самостійний Maven-проєкт (JDK 17, JUnit 5). Реалізує правила розділу 5 «Вимоги до бізнес-логіки модуля»
специфікації `SRS_04_СтейНау` (ідентифікатори `BL-10` … `BL-70`). Пакет: `ua.kpi.tzyapz.staynow`.

## Збірка та запуск тестів

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 17)   # macOS; у Windows/Linux — задайте JAVA_HOME вручну
mvn -q -B test
```

Звіт Surefire: `target/surefire-reports/`. Тести з тегом `ui` за замовчуванням вимкнені (`-DexcludedGroups=none` вмикає їх).

## Що всередині

| Клас | Призначення | Правила SRS |
|---|---|---|
| `BookingValidator` | Перевірка параметрів бронювання: `validate(checkIn, checkOut, guests, capacity, today)` повертає список кодів помилок `BookingError` (порожній — бронювання допустиме); перевантаження з `email` і `phone`; `isValidEmail`, `isValidPhone` | `BL-10`, `BL-20` |
| `BookingError` | Перелік кодів помилок валідації з текстом українською | `BL-10`, `BL-20` |
| `PriceCalculator` | Вартість проживання: `seasonFactor(date)`, `isWeekendNight(date)`, `nightPrice(baseRate, date)`, `total(baseRate, checkIn, checkOut)` | `BL-30`, `BL-40`, `BL-50` |
| `Availability` | Політика скасування `cancellationFee(total, daysBeforeCheckIn)`, `refund(...)`; облік зайнятості номерів `book(room, checkIn, checkOut)`, `isAvailable(room, checkIn, checkOut)` | `BL-60`, `BL-70` |

## Реалізовані правила

- Дати — `java.time.LocalDate`; інтервал проживання — `[checkIn, checkOut)`, кількість ночей = кількість днів між датами.
- `BL-10`: дата виїзду пізніша за дату заїзду; ночей 1..30; дата заїзду не раніше `today`; гостей 1..місткість номера.
- `BL-20`: email у форматі `локальна_частина@домен.зона`; телефон — `+380` і рівно 9 цифр.
- `BL-30`: ночі з п'ятниці на суботу та з суботи на неділю — надбавка 15 %.
- `BL-40`: сезонний коефіцієнт: високий сезон (1 червня – 31 серпня, 20 грудня – 10 січня) ×1,30; низький (лютий, березень, листопад) ×0,80; інший період ×1,00.
- `BL-50`: вартість ночі = базовий тариф × сезонний коефіцієнт × (1,15 для вихідної ночі), округлення `HALF_UP` до 2 знаків; підсумок = сума ночей; за 7 і більше ночей — знижка 10 % від підсумку, округлення `HALF_UP` до 2 знаків. Усі суми — `BigDecimal`, гривні.
- `BL-60`: плата за скасування: 7 і більше днів до заїзду — 0; 3..6 днів — 50 % вартості; менше 3 днів — 100 %.
- `BL-70`: номер вільний, якщо новий інтервал не перетинається з жодним існуючим бронюванням цього номера; виїзд у день заїзду іншого гостя дозволено.

Зразок тестів: `src/test/java/ua/kpi/tzyapz/staynow/ExampleTest.java`.

Перші коміти:
- Оніщук Ілья, КТ, @mrWenrih
- Дубчак Богдан, ІТ, @neuror1ston
- Однораз Олександр, ТА, @Ostrigoth
- Свідзінський Антон, СМ, @tiktakson
end

## Середовище

Потрібен **JDK 17** (Maven 3.8+). Перевірка:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk   # Linux
export JAVA_HOME=$(/usr/libexec/java_home -v 17) # macOS
export PATH="$JAVA_HOME/bin:$PATH"
mvn -v   # Java version: 17.x
```

## Очікуваний результат

`mvn clean test` навмисно завершується **BUILD FAILURE**: 11 тестових викликів червоні, бо фіксують реальні дефекти v1. Це не регресія, а очікуваний стан до спринта 5.

| Дефект | Що фіксує | Issue |
|---|---|---|
| D1 | BL-10: бронювання рівно на 30 ночей відхиляється | #5 |
| D2 | BL-10: заїзд учора не відхиляється, якщо виїзд не раніший за сьогодні | #6 |
| D3 | BL-30: вихідними вважаються сб/нд замість пт/сб | #12 |
| D4 | BL-50: округлення вартості ночі DOWN замість HALF_UP | #7 |
| D5 | BL-60: штраф 50 % при скасуванні рівно за 7 днів | #13 |
| D6 | BL-70: стик інтервалів (виїзд = заїзд) вважається зайнятим | #15 |

Фактичні цифри останнього запуску — `docs/surefire-summary.md`.

## Структура репозиторію

| Шлях | Призначення |
|---|---|
| `src/main/java/ua/kpi/tzyapz/staynow/` | модуль v1: `BookingValidator`, `BookingError`, `PriceCalculator`, `Availability` (байт-у-байт як видано, не змінюється) |
| `src/test/java/ua/kpi/tzyapz/staynow/` | юніт-тести бізнес-логіки (9 власних класів + `ExampleTest`) |
| `src/test/java/ua/kpi/tzyapz/staynow/ui/` | 6 WebDriver UI-тестів (`AdminUiTest`, `ContactUiTest`, `@Tag("ui")`) |
| `selenium-ide/` | `staynow.side` та експортовані Java-класи Selenium IDE |
| `docs/` | артефакти Спринта 4: `coverage-matrix.md`, `ui-scenarios.md`, `surefire-summary.md` |
| `docs/sprint5/` | артефакти Спринта 5: план регресії, журнал, матриця простежуваності, Surefire `v1`/`v2`, звіт про якість (`MD`/`DOCX`/`PDF`) |

## Хто що написав

Авторство визначено командою `git log --format='%an' -- <файл>`:

| Тест-клас | Автор | Роль |
|---|---|---|
| `BookingValidatorTest` | Оніщук Ілья (@mrWenrih) | КТ |
| `PriceCalculatorNightTest` | Оніщук Ілья (@mrWenrih) | КТ |
| `BookingValidatorGuestsTest` | Однораз Олександр (@Ostrigoth) | ТА |
| `PriceCalculatorSeasonTest` | Однораз Олександр (@Ostrigoth) | ТА |
| `CancellationFeeTest` | Однораз Олександр (@Ostrigoth) | ТА |
| `BookingValidatorContactTest` | Свідзінський Антон (@tiktakson) | СМ |
| `PriceCalculatorWeekendTest` | Свідзінський Антон (@tiktakson) | СМ |
| `PriceCalculatorTotalTest` | Дубчак Богдан (@neuror1ston) | ІТ |
| `AvailabilityTest` | Дубчак Богдан (@neuror1ston) | ІТ |
| `ExampleTest` | Оніщук Ілья (@mrWenrih) | виданий зразок, до розподілу не входить |

## Спринт 5: регресія та звіт про якість

Повторне регресійне тестування виконано `06.12.2026` (ІТ — Оніщук Ілля) та незалежно перевірено `10.12.2026` (ТА — Свідзінський Антон, `14/28` ручних кейсів) на модулі `staynow-module` v2 (`2.0.0`) і demo `https://automationintesting.online`.

- **Рішення `go / no-go`:** **`NO-GO`** — порушено безумовний критерій **К2** (новий регресійний дефект модуля v2 `D7` / [#19](https://github.com/mrWenrih/qa-staynow/issues/19), `BL-40`: втрачено `Month.NOVEMBER` у низькому сезоні) та умовні критерії **К3** (`покриття вимог 69,2 %`, High `85,7 %`) і **К4** (`Pass Rate = 83,1 %` при порозі `≥ 90 %`).
- **Ключові метрики v2:** покриття вимог `SRS 1.1` — **69,2 %** (`27/39`, High `18/21 = 85,7 %`, **К3 НЕ виконано**; 12 непокритих вимог, зокрема `F110`, `S10`, `S20`); повнота виконання — **100 %** (`59/59`, `0 Blocked`, **К5** виконано); `Pass Rate` — **83,1 %** (`49 Passed / 10 Failed`: JUnit `21/25` / `71/76` викликів Surefire, WebDriver `6/6`, ручні `22/28`); автоматизація — **52,5 %** (`31/59`).
- **Дефекти (`16` усього: `9` відкритих / `7` закритих; `0` відкритих `Blocker`/`Critical` — К1 виконано):**
  - Модуль v2 (`mrWenrih/qa-staynow/issues`): **4 `Closed (verified)`** (`D1` [#5](https://github.com/mrWenrih/qa-staynow/issues/5), `D3` [#12](https://github.com/mrWenrih/qa-staynow/issues/12), `D4` [#7](https://github.com/mrWenrih/qa-staynow/issues/7), `D6` [#15](https://github.com/mrWenrih/qa-staynow/issues/15)), **2 `Reopened`** (`D2` [#6](https://github.com/mrWenrih/qa-staynow/issues/6), `D5` [#13](https://github.com/mrWenrih/qa-staynow/issues/13)), **1 `New` регресія v2** (`D7` [#19](https://github.com/mrWenrih/qa-staynow/issues/19)).
  - Demo (`tiktakson/tzyaps1/issues`): **3 `Closed (not reproducible)`** (`BUG-001` [#15](https://github.com/tiktakson/tzyaps1/issues/15), `BUG-007` [#23](https://github.com/tiktakson/tzyaps1/issues/23), `BUG-008` [#24](https://github.com/tiktakson/tzyaps1/issues/24)), **6 `Open`** (`BUG-002`…`BUG-006` [#16](https://github.com/tiktakson/tzyaps1/issues/16), [#19](https://github.com/tiktakson/tzyaps1/issues/19), [#20](https://github.com/tiktakson/tzyaps1/issues/20), [#21](https://github.com/tiktakson/tzyaps1/issues/21), [#22](https://github.com/tiktakson/tzyaps1/issues/22) та `BUG-009` [#28](https://github.com/tiktakson/tzyaps1/issues/28)).

### Основні артефакти Спринта 5 (`docs/sprint5/`)

| Артефакт | Призначення |
|---|---|
| [`docs/sprint5/quality-report.pdf`](docs/sprint5/quality-report.pdf) ([`.docx`](docs/sprint5/quality-report.docx), [`.md`](docs/sprint5/quality-report.md)) | Зведений «Звіт про якість продукту «СтейНау»» (титул, резюме `NO-GO`, 9 розділів, додатки) |
| [`docs/sprint5/regression-plan.md`](docs/sprint5/regression-plan.md) | План регресії та критерії `go / no-go` (`К1–К5`), зафіксовані до прогону |
| [`docs/sprint5/regression-log.xlsx`](docs/sprint5/regression-log.xlsx) | Журнал регресії на 59 кейсів, «Підсумок», звірка Surefire та «Перевірка ТА» |
| [`docs/sprint5/traceability-matrix.xlsx`](docs/sprint5/traceability-matrix.xlsx) | Матриця простежуваності (39 вимог `SRS 1.1`), «Непокриті», «Дефекти», 7 метрик |
| [`docs/sprint5/defects-regression.md`](docs/sprint5/defects-regression.md), [`docs/sprint5/sections-6-7.md`](docs/sprint5/sections-6-7.md), [`docs/sprint5/section-8-quality-metrics.md`](docs/sprint5/section-8-quality-metrics.md) | Детальний опис регресії `D7`, верифікація `v1→v2`, автоматизація та розгорнуті метрики |
| [`docs/sprint5/surefire-v1/`](docs/sprint5/surefire-v1/), [`docs/sprint5/surefire-v2/`](docs/sprint5/surefire-v2/) | Збережені звіти Surefire «до / після» (по 10 `.xml` + 10 `.txt`) та CSV-diff |
| [`docs/sprint5/presentation.pdf`](docs/sprint5/presentation.pdf) | Презентація до фінального захисту (10 слайдів, 16:9) |
| [`docs/sprint5/review-checklist.md`](docs/sprint5/review-checklist.md) | Чекліст внутрішньої рецензії СМ та перевірки DoD |
| [`docs/sprint5/tasks.md`](docs/sprint5/tasks.md) ([`task-board.xlsx`](docs/sprint5/task-board.xlsx)) | Таблиця розподілу задач Спринта 5 (`16/18` виконано; посилання на Google Sheets) |
| [`docs/sprint5/ta-crosscheck.md`](docs/sprint5/ta-crosscheck.md) | Незалежна повторна перевірка ТА (`14/28` ручних кейсів) |

## Посилання

- Трекер дефектів модуля (`v1`/`v2`, зокрема регресія `#19`): https://github.com/mrWenrih/qa-staynow/issues
- Трекер дефектів demo-застосунку (`BUG-001`…`BUG-009`): https://github.com/tiktakson/tzyaps1/issues
- Репозиторій досьє Спринтів 1–3: https://github.com/tiktakson/tzyaps1
- Звіт про якість продукту (Спринт 5): [`docs/sprint5/quality-report.pdf`](docs/sprint5/quality-report.pdf)
- Журнал регресії та матриця простежуваності: [`docs/sprint5/regression-log.xlsx`](docs/sprint5/regression-log.xlsx), [`docs/sprint5/traceability-matrix.xlsx`](docs/sprint5/traceability-matrix.xlsx)
- Матриця покриття та протокол Surefire (Спринт 4): [`docs/coverage-matrix.md`](docs/coverage-matrix.md), [`docs/surefire-summary.md`](docs/surefire-summary.md)
- Таблиця задач: [google_table](https://docs.google.com/spreadsheets/d/10ezWuOd5-dbboyAZT2WKKzMGLRh42oHpzkAVpbE92hE/edit?gid=1214524422#gid=1214524422)
