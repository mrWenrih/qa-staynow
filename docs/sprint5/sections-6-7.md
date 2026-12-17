# Чернетка розділів 6–7 звіту про якість — «СтейНау», Спринт 5

**Продукт:** «СтейНау» (*StayNow*) — система онлайн-бронювання номерів готелю  
**Команда:** КТ — Дубчак Богдан · ІТ — Оніщук Ілля · ТА — Свідзінський Антон · СМ — Однораз Олександр  
**Дата автоматичного прогону:** 2026-12-06  
**Виконавець:** Оніщук Ілля (ІТ)  
**Середовище:** OpenJDK 17.0.21.1, Maven 3.10.0, Linux x86_64  
**Об'єкти регресії:** модуль `ua.kpi.tzyapz.staynow` v1 `1.0.0` → v2 `2.0.0`; demo `https://automationintesting.online` (UI-набір і 28 ручних кейсів виконано 2026-12-06)

> Це чернетка для вставки в «Звіт про якість продукту». Числа взяті з [`surefire-v1/`](surefire-v1/), [`surefire-v2/`](surefire-v2/), [`regression-log.xlsx`](regression-log.xlsx) і [`surefire-comparison.csv`](surefire-comparison.csv). Нічого не оцінювалося «на око»: кожен результат має XML/TXT-доказ Surefire.

---

## 6. Автоматизація

### 6.1. Склад автонабору

| Рівень | Інструмент | К-сть | Класи / сценарії | Запуск |
|---|---|---:|---|---|
| Юніт-тести бізнес-логіки | JUnit 5 (Jupiter 5.10.2) | **25 власних методів** (+2 `ExampleTest`) | `BookingValidatorTest`, `BookingValidatorGuestsTest`, `BookingValidatorContactTest`, `PriceCalculatorNightTest`, `PriceCalculatorWeekendTest`, `PriceCalculatorSeasonTest`, `PriceCalculatorTotalTest`, `CancellationFeeTest`, `AvailabilityTest` | `mvn -q -B test` |
| UI-сценарії | Selenium WebDriver 4.21 + headless Chromium 158 | **6 сценаріїв** | `AdminUiTest` — TC-01, TC-16, TC-17, TC-20; `ContactUiTest` — TC-13, TC-14 | `mvn -B test -DexcludedGroups=none -Dtest=AdminUiTest,ContactUiTest` |
| Ручні кейси (регресія demo) | ручне виконання | **28 кейсів** | `TC-01`–`TC-28` зі Спринта 3 | demo `https://automationintesting.online` |

**Юніт-набір за класами:**

| Клас | Методів | Вимоги | Викликів Surefire |
|---|---:|---|---:|
| `BookingValidatorTest` | 4 | BL-10 | 9 |
| `BookingValidatorGuestsTest` | 1 | BL-10 | 4 |
| `BookingValidatorContactTest` | 5 | BL-20 | 13 |
| `PriceCalculatorWeekendTest` | 1 | BL-30 | 4 |
| `PriceCalculatorSeasonTest` | 3 | BL-40 | 18 |
| `PriceCalculatorNightTest` | 3 | BL-50 | 7 |
| `PriceCalculatorTotalTest` | 2 | BL-50 | 2 |
| `CancellationFeeTest` | 2 | BL-60 | 7 |
| `AvailabilityTest` | 3 | BL-60, BL-70 | 10 |
| `ExampleTest` (зразок) | 2 | BL-10/BL-20, BL-50 | 2 |
| **Разом** | **27** |  | **76** |

Параметризовані методи розгортаються у 76 тестових викликів; 25 власних методів — це одиниця обліку в журналі регресії, 76 викликів — одиниця звірки Surefire.

**UI-набір (тег `ui`, за замовчуванням виключений):**

| ID | Базовий TC | Вимога | Клас#метод |
|---|---|---|---|
| UI-01 | TC-01 | F10, GUI10 | `AdminUiTest#navigationToAdminViaMenu` |
| UI-02 | TC-16 | F80, GUI70 | `AdminUiTest#adminSuccessfulLogin` |
| UI-03 | TC-17 | F80, GUI70 | `AdminUiTest#invalidPasswordShowsError` |
| UI-04 | TC-20 | F80, F85, F130, GUI70 | `AdminUiTest#adminLogoutReturnsToLoginForm` |
| UI-05 | TC-13 | F70, GUI90 | `ContactUiTest#contactFormSubmissionSuccess` |
| UI-06 | TC-14 | F70, GUI90 | `ContactUiTest#contactFormSubjectTooShortShowsError` |

### 6.2. Структура репозиторію

```text
qa-staynow/
├── pom.xml                                  # JDK 17, JUnit 5.10.2, Selenium 4.21, excludedGroups=ui
├── README.md
├── src/
│   ├── main/java/ua/kpi/tzyapz/staynow/     # модуль v1: BookingValidator, BookingError,
│   │                                        #   PriceCalculator, Availability (не змінювався)
│   └── test/java/ua/kpi/tzyapz/staynow/     # 9 власних юніт-класів + ExampleTest
│       └── ui/                              # AdminUiTest, ContactUiTest (@Tag("ui"))
├── selenium-ide/                            # staynow.side + експорт TC-13/TC-16
├── docs/
│   ├── coverage-matrix.md                   # 25 тестів, BL-10…BL-70, реєстр D1–D6
│   ├── ui-scenarios.md                      # 6 WebDriver-сценаріїв: кроки, локатори, assert
│   ├── surefire-summary.md                  # протокол v1 від 2026-11-18
│   └── sprint5/
│       ├── surefire-v1/                     # 10 XML + 10 TXT — база «до»
│       ├── surefire-v2/                     # 10 XML + 10 TXT — база «після»
│       ├── regression-log.xlsx              # журнал 59 кейсів + «Підсумок»
│       ├── surefire-comparison.csv          # 27 методів, по-методний diff
│       ├── surefire-invocations.csv         # 76 викликів, по-викличний diff
│       ├── defects-regression.md            # D7 + коментарі для Issues
│       └── sections-6-7.md                  # ця чернетка
└── .github/ISSUE_TEMPLATE/bug_report.md
```

**Модуль v2** — це виданий розробниками самостійний Maven-проєкт `code/modules/staynow/v2` (`staynow-module` `2.0.0`) поза цим репозиторієм. Тести Спринта 4 скопійовано в `v2/src/test/java/...` без зміни публічних сигнатур; `v2/src/main/java` не редагувався.

### 6.3. Команда запуску

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk
export PATH="$JAVA_HOME/bin:$PATH"

# База «до»: модуль v1
cd code/modules/staynow/v1
mvn -q -B test

# База «після»: модуль v2 (тести Спринта 4 скопійовано)
cd ../v2
mvn -q -B test

# UI-сценарії (окремо, на demo; у базовому прогоні виключені тегом ui)
mvn -B test -DexcludedGroups=none -Dtest=AdminUiTest,ContactUiTest
```

`excludedGroups=ui` задано в `pom.xml`, тому звичайний `mvn test` виконує лише юніт-набір. Для UI потрібні Chrome/Chromium і доступ до `https://automationintesting.online`; UI-тести використовують `WebDriverWait`, headless-режим і `driver.quit()` у `@AfterEach`. Прогін 2026-12-06: **6/6 Passed, `BUILD SUCCESS`**.

### 6.4. Зведені результати на v1

**Команда:** `mvn -q -B test`, JDK 17.0.21.1, 2026-12-06.

| Показник | Значення |
|---|---:|
| Tests run | **76** |
| Failures | **11** |
| Errors | 0 |
| Skipped | **0** |
| Результат | **BUILD FAILURE** (очікувано: тести фіксують дефекти v1) |

| Клас | Tests | Failures |
|---|---:|---:|
| `AvailabilityTest` | 10 | 3 |
| `BookingValidatorContactTest` | 13 | 0 |
| `BookingValidatorGuestsTest` | 4 | 0 |
| `BookingValidatorTest` | 9 | 2 |
| `CancellationFeeTest` | 7 | 1 |
| `ExampleTest` | 2 | 0 |
| `PriceCalculatorNightTest` | 7 | 3 |
| `PriceCalculatorSeasonTest` | 18 | 0 |
| `PriceCalculatorTotalTest` | 2 | 0 |
| `PriceCalculatorWeekendTest` | 4 | 2 |
| **Разом** | **76** | **11** |

**11 червоних викликів v1 — це 6 дефектів:**

| Дефект | Вимога | Тест(и) | Факт v1 |
|---|---|---|---|
| D1 (#5) | BL-10 | `BookingValidatorTest#nightsBoundaries` (30 ночей) | 30 ночей відхилено |
| D2 (#6) | BL-10 | `BookingValidatorTest#checkInRelativeToTodayBoundaries` (вчора) | заїзд учора проходить |
| D3 (#12) | BL-30 | `PriceCalculatorWeekendTest#isWeekendNightDaysCheck` (пт, нд), `PriceCalculatorNightTest#nightPriceWeekdayHasNoSurcharge` (пт), `#nightPriceRoundedHalfUp` (пт) | пт без надбавки, нд з надбавкою |
| D4 (#7) | BL-50 | `PriceCalculatorNightTest#nightPriceRoundedHalfUp` (пн) | `129.98` замість `129.99` |
| D5 (#13) | BL-60 | `CancellationFeeTest#cancellationFeeBoundaries` (7 днів), `AvailabilityTest#refundCalculatesDifferenceCorrectly` (7 днів) | штраф 50 % замість 0 |
| D6 (#15) | BL-70 | `AvailabilityTest#adjacentBookingsAreAvailable` (2 виклики) | стик інтервалів вважається зайнятим |

Детальний перелік 11 падінь — у [`../surefire-summary.md`](../surefire-summary.md) і [`surefire-v1/`](surefire-v1/). `BUILD FAILURE` на v1 — не поломка збірки, а очікуваний стан: тести написані від вимог, а не від поведінки коду.

### 6.5. Обмеження автоматизації

- **UI залежить від зовнішнього demo.** `automationintesting.online` оновлюється постачальником; локатори й тексти можуть змінитися без участі команди. UI-тести не входять у базовий `mvn test` і потребують окремого прогону.
- **Немає CI.** Прогони виконуються локально; доказова база — збережені Surefire-звіти, а не історія CI.
- **Ручні кейси не автоматизовані.** 28 кейсів Спринта 3 залишаються ручними; у Спринті 5 вони перевиконуються на demo, а не переписуються зі старими результатами.
- **Дата залежність відсутня в юніт-тестах:** усі дати фіксовані (`2026`), тому юніт-набір детермінований; UI-набір залежить від стану demo і даних інших користувачів.
- **Покриття автоматизацією:** 31 із 59 кейсів регресійного набору (`25 JUnit + 6 WebDriver`) = **52,5 %**; решта 28 — ручні.

---

## 7. Регресія

### 7.1. Обсяг і методика

Регресійний набір — **59 кейсів**: 28 ручних `TC-01`–`TC-28`, 25 власних JUnit-методів `UT-01`–`UT-25`, 6 WebDriver-сценаріїв `UI-01`–`UI-06`. Юніт-тести додатково розгортаються у **76 викликів Surefire** (разом із 2 методами `ExampleTest`).

Порядок:

1. Збережено звіти v1 у [`surefire-v1/`](surefire-v1/) (10 XML + 10 TXT).
2. Тести Спринта 4 скопійовано у `code/modules/staynow/v2/src/test/java/...` без зміни сигнатур.
3. Виконано `mvn -q -B test` на v2; звіти збережено у [`surefire-v2/`](surefire-v2/).
4. Зроблено по-методний і по-викличний diff; результати — [`surefire-comparison.csv`](surefire-comparison.csv), [`surefire-invocations.csv`](surefire-invocations.csv), [`regression-log.xlsx`](regression-log.xlsx).
5. Для кожного зміненого результату оновлено статус дефекту; новий дефект описано в [`defects-regression.md`](defects-regression.md).
6. UI-сценарії `UI-01`–`UI-06` виконано проти demo `https://automationintesting.online` 2026-12-06: `mvn -B test -DexcludedGroups=none -Dtest=AdminUiTest,ContactUiTest` — **6/6 Passed**, `BUILD SUCCESS`.
7. Усі 28 ручних кейсів `TC-01`–`TC-28` виконано проти demo `https://automationintesting.online` 2026-12-06 (чиста сесія, перевірка DOM і відповідей API, зі зсувом листопадових дат для `TC-10`–`TC-12` на вільні дати грудня 2026 і прибиранням тестових даних).

### 7.2. Зведення журналу «до / після»

| Тип кейсів | Усього | v1 Passed | v1 Failed | v1 Blocked | v1 Skipped | v2 Passed | v2 Failed | v2 Blocked | v2 Skipped | v2 Очікує |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| JUnit | 25 | 17 | 8 | 0 | 0 | **21** | **4** | 0 | **0** | 0 |
| WebDriver | 6 | 6 | 0 | 0 | 0 | **6** | 0 | 0 | 0 | 0 |
| ручний | 28 | 11 | 8 | 9 | 0 | **22** | **6** | **0** | **0** | **0** |
| **Разом** | **59** | **34** | **16** | **9** | **0** | **49** | **10** | **0** | **0** | **0** |

**Пояснення до таблиці:**

- **JUnit v2** — фактичні результати прогону 2026-12-06. На рівні методів: 21 Passed / 4 Failed; на рівні 76 викликів: 71 Passed / 5 Failed.
- **WebDriver v2** — фактичні результати прогону 2026-12-06 на demo: **6/6 Passed**, усі переходи `Passed → Passed`, `BUILD SUCCESS`.
- **Ручні v2** — фактичний прогін на demo `https://automationintesting.online` 2026-12-06: **22 Passed / 6 Failed / 0 Blocked / 0 Skipped**. Переходи: `Passed → Passed` — 11, `Failed → Passed` — 4 (`TC-03`, `TC-21`, `TC-27`, `TC-28`; `BUG-001`, `BUG-003`, `BUG-007`, `BUG-008`), `Blocked → Passed` — 7 (`TC-04`, `TC-07`–`TC-12` [`BUG-001`]), `Blocked → Failed` — 2 (`TC-05`, `TC-06` [`BUG-003`]), `Failed → Failed` — 4 (`TC-19` [`BUG-002`], `TC-24`–`TC-26` [`BUG-004`–`BUG-006`]).
- **v1** — історична база: 28 ручних кейсів Спринта 3, 25 JUnit-методів і 6 UI-сценаріїв Спринта 4.

**Pass Rate:**

- JUnit v2: `21 / (21 + 4) = 84,0 %` — нижче порога К4 (≥ 90 %) через 4 падіння.
- Автоматизований набір v2 (JUnit + WebDriver): `27 / (27 + 4) = 87,1 %` — нижче порога К4 (≥ 90 %) через 4 падіння JUnit.
- Ручний набір v2 (demo): `22 / (22 + 6) = 78,6 %` (6 падінь через відкриті `BUG-002`…`BUG-006`).
- **Повний набір v2 (59 кейсів):** `49 / 59 = 83,1 %` (`Blocked = 0`, `Skipped = 0`) — нижче порога К4 (≥ 90 %).
- v1 (історично): `34 / (34 + 16) = 68,0 %` від виконаних 50 (разом із JUnit і WebDriver — `34 / 50`); 9 ручних кейсів були `Blocked` через `BUG-001` (загалом `E = 50 / 59 = 84,7 %`).

### 7.3. По-методне порівняння Surefire v1 / v2

Формат «Passed (p/n)» — passed-виклики / усього викликів методу. `Passed` на рівні методу = усі параметризовані виклики пройшли.

| ID | Клас#метод | Вимога | v1 | v2 | Перехід | Дефект |
|---|---|---|---|---|---|---|
| UT-01 | `BookingValidatorTest#validBookingReturnsNoErrors` | BL10 | Passed (1/1) | Passed (1/1) | Passed → Passed | — |
| UT-02 | `BookingValidatorTest#checkOutNotAfterCheckInFails` | BL10 | Passed (2/2) | Passed (2/2) | Passed → Passed | — |
| UT-03 | `BookingValidatorTest#nightsBoundaries` | BL10 | Failed (2/3) | Passed (3/3) | **Failed → Passed** | D1 (#5) |
| UT-04 | `BookingValidatorTest#checkInRelativeToTodayBoundaries` | BL10 | Failed (2/3) | Failed (2/3) | **Failed → Failed** | D2 (#6) |
| UT-05 | `BookingValidatorGuestsTest#guestsCapacityBoundaries` | BL10 | Passed (4/4) | Passed (4/4) | Passed → Passed | — |
| UT-06 | `BookingValidatorContactTest#validEmailsAccepted` | BL20 | Passed (2/2) | Passed (2/2) | Passed → Passed | — |
| UT-07 | `BookingValidatorContactTest#invalidEmailFormatsRejected` | BL20 | Passed (4/4) | Passed (4/4) | Passed → Passed | — |
| UT-08 | `BookingValidatorContactTest#phoneDigitsCountBoundaries` | BL20 | Passed (3/3) | Passed (3/3) | Passed → Passed | — |
| UT-09 | `BookingValidatorContactTest#invalidPhonePrefixAndChars` | BL20 | Passed (3/3) | Passed (3/3) | Passed → Passed | — |
| UT-10 | `BookingValidatorContactTest#validateOverloadCollectsEmailPhoneErrors` | BL20 | Passed (1/1) | Passed (1/1) | Passed → Passed | — |
| UT-11 | `PriceCalculatorWeekendTest#isWeekendNightDaysCheck` | BL30 | Failed (2/4) | Passed (4/4) | **Failed → Passed** | D3 (#12) |
| UT-12 | `PriceCalculatorSeasonTest#summerHighSeasonBoundaries` | BL40 | Passed (4/4) | Passed (4/4) | Passed → Passed | — |
| UT-13 | `PriceCalculatorSeasonTest#winterHighSeasonBoundaries` | BL40 | Passed (6/6) | Passed (6/6) | Passed → Passed | — |
| UT-14 | `PriceCalculatorSeasonTest#lowSeasonBoundaries` | BL40 | Passed (8/8) | Failed (6/8) | **Passed → Failed** | **D7 (новий, регресія v2)** |
| UT-15 | `PriceCalculatorNightTest#nightPriceRoundedHalfUp` | BL50 | Failed (0/2) | Passed (2/2) | **Failed → Passed** | D3 (#12), D4 (#7) |
| UT-16 | `PriceCalculatorNightTest#longStayDiscountBoundaries` | BL50 | Passed (2/2) | Passed (2/2) | Passed → Passed | — |
| UT-17 | `PriceCalculatorNightTest#nightPriceWeekdayHasNoSurcharge` | BL50 | Failed (2/3) | Passed (3/3) | **Failed → Passed** | D3 (#12) |
| UT-18 | `PriceCalculatorTotalTest#totalSumsNightsWithMixedSeasons` | BL50 | Passed (1/1) | Passed (1/1) | Passed → Passed | — |
| UT-19 | `PriceCalculatorTotalTest#invalidTotalParametersThrow` | BL50 | Passed (1/1) | Passed (1/1) | Passed → Passed | — |
| UT-20 | `CancellationFeeTest#cancellationFeeBoundaries` | BL60 | Failed (5/6) | Failed (5/6) | **Failed → Failed** | D5 (#13) |
| UT-21 | `CancellationFeeTest#cancellationFeeRejectsNullAndNegativeTotal` | BL60 | Passed (1/1) | Passed (1/1) | Passed → Passed | — |
| UT-22 | `AvailabilityTest#refundCalculatesDifferenceCorrectly` | BL60 | Failed (1/2) | Failed (1/2) | **Failed → Failed** | D5 (#13) |
| UT-23 | `AvailabilityTest#adjacentBookingsAreAvailable` | BL70 | Failed (0/2) | Passed (2/2) | **Failed → Passed** | D6 (#15) |
| UT-24 | `AvailabilityTest#overlappingBookingsNotAvailable` | BL70 | Passed (5/5) | Passed (5/5) | Passed → Passed | — |
| UT-25 | `AvailabilityTest#bookingOccupiedRoomThrows` | BL70 | Passed (1/1) | Passed (1/1) | Passed → Passed | — |
| зразок | `ExampleTest#twoWeekdayNightsRegularSeason` | BL10/BL20, BL50 | Passed (1/1) | Passed (1/1) | Passed → Passed | — |
| зразок | `ExampleTest#validBookingHasNoErrors` | BL10/BL20, BL50 | Passed (1/1) | Passed (1/1) | Passed → Passed | — |

**Підсумок переходів (25 власних методів):** `Passed → Passed` — 16, `Failed → Passed` — 5, `Failed → Failed` — 3, `Passed → Failed` — **1**.
**Підсумок переходів (76 викликів):** `Passed → Passed` — 63, `Failed → Passed` — 8, `Failed → Failed` — 3, `Passed → Failed` — **2** (обидва — `lowSeasonBoundaries[6]` і `[7]`).

### 7.4. Розподіл за класами

| Клас | v1 Tests | v1 Failures | v2 Tests | v2 Failures |
|---|---:|---:|---:|---:|
| `AvailabilityTest` | 10 | 3 | 10 | 1 |
| `BookingValidatorContactTest` | 13 | 0 | 13 | 0 |
| `BookingValidatorGuestsTest` | 4 | 0 | 4 | 0 |
| `BookingValidatorTest` | 9 | 2 | 9 | 1 |
| `CancellationFeeTest` | 7 | 1 | 7 | 1 |
| `ExampleTest` | 2 | 0 | 2 | 0 |
| `PriceCalculatorNightTest` | 7 | 3 | 7 | 0 |
| `PriceCalculatorSeasonTest` | 18 | 0 | 18 | 2 |
| `PriceCalculatorTotalTest` | 2 | 0 | 2 | 0 |
| `PriceCalculatorWeekendTest` | 4 | 2 | 4 | 0 |
| **Разом** | **76** | **11** | **76** | **5** |

### 7.5. Верифіковані (`Closed`) та `Reopened` дефекти

| ID | Issue | Вимога | v1 | v2 | Статус після регресії | Доказ |
|---|---|---|---|---|---|---|
| D1 | [#5](https://github.com/mrWenrih/qa-staynow/issues/5) | BL-10 | Failed | Passed | **Closed (verified)** | `nightsBoundaries` 3/3 |
| D2 | [#6](https://github.com/mrWenrih/qa-staynow/issues/6) | BL-10 | Failed | Failed | **Reopened** | `checkInRelativeToTodayBoundaries[1]` |
| D3 | [#12](https://github.com/mrWenrih/qa-staynow/issues/12) | BL-30 | Failed | Passed | **Closed (verified)** | `isWeekendNightDaysCheck` 4/4; `nightPriceWeekdayHasNoSurcharge` 3/3 |
| D4 | [#7](https://github.com/mrWenrih/qa-staynow/issues/7) | BL-50 | Failed | Passed | **Closed (verified)** | `nightPriceRoundedHalfUp` 2/2 |
| D5 | [#13](https://github.com/mrWenrih/qa-staynow/issues/13) | BL-60 | Failed | Failed | **Reopened** | 7 днів: fee `500.00` замість `0.00`; refund `500.00` замість `1000.00` |
| D6 | [#15](https://github.com/mrWenrih/qa-staynow/issues/15) | BL-70 | Failed | Passed | **Closed (verified)** | `adjacentBookingsAreAvailable` 2/2; перетини 5/5 |
| D7 | [#19](https://github.com/mrWenrih/qa-staynow/issues/19) | BL-40 | Passed | Failed | **New (регресія v2)** | `lowSeasonBoundaries[6]`, `[7]` |

**Підсумок:** 4 дефекти закрито з причиною `verified` (D1, D3, D4, D6); 2 повернуто в роботу (D2, D5); 1 новий регресійний дефект (D7). Готові коментарі для GitHub Issues — у [`defects-regression.md`](defects-regression.md#5-готові-коментарі-для-github-issues).

### 7.6. Новий регресійний дефект

**`BUG-07` / `D7`: [регресія v2] `PriceCalculator.seasonFactor` не застосовує низький сезон у листопаді (BL-40).**

- **Тест:** `PriceCalculatorSeasonTest#lowSeasonBoundaries`, виклики `[6]` (`2026-11-01`) і `[7]` (`2026-11-30`).
- **v1:** Passed — 8/8; `seasonFactor(2026-11-30) = 0.80`, `nightPrice(1000.00, 2026-11-30) = 800.00`.
- **v2:** Failed — 6/8; `seasonFactor(2026-11-30) = 1.00`, `nightPrice(1000.00, 2026-11-30) = 1000.00`.
- **Причина:** у v2 `LOW_SEASON_MONTHS = EnumSet.of(Month.FEBRUARY, Month.MARCH)` — загублено `Month.NOVEMBER`; v1 містив `Month.NOVEMBER` у низькому сезоні.
- **Вимога:** BL-40 — низький сезон `0.80` для лютого, березня і **листопада**.
- **Вплив:** для листопада втрачається знижка 20 %; будня ніч `1000.00` замість `800.00` (+25 % до очікуваної). Дефект впливає на `nightPrice`, `total` і «Price Summary».
- **Severity / Priority:** Major / P2.
- **Доказ:** [`surefire-v1/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml`](surefire-v1/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml) (0 failures) vs [`surefire-v2/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml`](surefire-v2/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml) (2 failures); [`surefire-comparison.csv`](surefire-comparison.csv) (UT-14, `Passed → Failed`).
- **Повний звіт і текст Issue:** [`defects-regression.md`](defects-regression.md#2-новий-регресійний-дефект-d7--bug-07).

### 7.7. Висновки та вплив на `go / no-go`

1. **К2 (безумовний) — порушено.** Один перехід `Passed → Failed` (`D7`, BL-40, листопад). За планом регресії це означає **`no-go`** до виправлення й повторного прогону.
2. **К1 — виконано (0 відкритих `Blocker`/`Critical`).** У модулі відкритих `Blocker`/`Critical` немає (`D7` — Major), а на demo **`BUG-001` (Blocker, `F20`) більше не відтворюється** після оновлення застосунку постачальником: `TC-03` тепер `Passed`, а `TC-04`, `TC-07`–`TC-12` розблоковано (разом 9 кейсів `TC-04`–`TC-12`; `TC-05` і `TC-06` тепер падають через `BUG-003`). Зі старих дефектів demo також більше не відтворюються `BUG-007` і `BUG-008`, але 6 дефектів demo досі відтворюються: `BUG-002`–`BUG-006` (Major/Minor) і `BUG-009` (Minor, HTTP 500 у `POST /ui-api/auth/logout`).
3. **D2 і D5 — `Reopened`.** Заявлені виправлення не підтверджені; це не нова регресія, але дефекти лишаються відкритими.
4. **К4 (Pass Rate) — не виконано: 83,1 % по повному набору v2** (`49 / 59`: 21 JUnit + 6 WebDriver + 22 ручні при 10 падіннях: 4 JUnit + 6 ручні), що нижче порога 90 %. Виправлення D7, D2 і D5 підніме показник лише до `53 / 59 = 89,8 %`; для К4 потрібен ще щонайменше один виправлений demo-дефект (`54 / 59 = 91,5 %`).
5. **Рекомендації для розробників перед випуском (умова для отримання `go`):** виправити `D7` (додати `Month.NOVEMBER`), `D2` (`checkIn.isBefore(today)`) і `D5` (`>= FREE_CANCELLATION_DAYS`), закрити **К3** (покрити High-вимоги `F110`, `S10`, `S20` → `30 / 39 = 76,9 %`, High `21 / 21 = 100 %`) та щонайменше один demo-дефект із `BUG-002`–`BUG-006` (для К4 — `54 / 59 = 91,5 %`), після чого повторити `mvn -q -B test` на v2. Це **не задача команди тестування у межах Спринта 5**: команда тестування фіксує дефекти та надає рекомендації, а виправлення й повторний прогін виконують розробники. Після виправлень команда тестування переверифікує дефекти й поновить Surefire v2, журнал та Issues.

### 7.8. Посилання на файли

**Звіти Surefire:**

- [`surefire-v1/`](surefire-v1/) — 10 XML + 10 TXT, прогін v1.
- [`surefire-v2/`](surefire-v2/) — 10 XML + 10 TXT, прогін v2.
- [`surefire-v1/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml`](surefire-v1/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml)
- [`surefire-v2/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml`](surefire-v2/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml)

**Журнал і diff:**

- [`regression-log.xlsx`](regression-log.xlsx)
- [`surefire-comparison.csv`](surefire-comparison.csv)
- [`surefire-invocations.csv`](surefire-invocations.csv)
- [`defects-regression.md`](defects-regression.md)

**Тести та вимоги (відносно кореня репозиторію):**

- [`../../src/test/java/ua/kpi/tzyapz/staynow/PriceCalculatorSeasonTest.java`](../../src/test/java/ua/kpi/tzyapz/staynow/PriceCalculatorSeasonTest.java) — тест, що виявив D7.
- [`../../src/test/java/ua/kpi/tzyapz/staynow/BookingValidatorTest.java`](../../src/test/java/ua/kpi/tzyapz/staynow/BookingValidatorTest.java) — D1, D2.
- [`../../src/test/java/ua/kpi/tzyapz/staynow/CancellationFeeTest.java`](../../src/test/java/ua/kpi/tzyapz/staynow/CancellationFeeTest.java) — D5.
- [`../../src/test/java/ua/kpi/tzyapz/staynow/AvailabilityTest.java`](../../src/test/java/ua/kpi/tzyapz/staynow/AvailabilityTest.java) — D5, D6.
- [`../../src/test/java/ua/kpi/tzyapz/staynow/PriceCalculatorNightTest.java`](../../src/test/java/ua/kpi/tzyapz/staynow/PriceCalculatorNightTest.java) — D3, D4.
- [`../../src/test/java/ua/kpi/tzyapz/staynow/PriceCalculatorWeekendTest.java`](../../src/test/java/ua/kpi/tzyapz/staynow/PriceCalculatorWeekendTest.java) — D3.
- [`../../src/test/java/ua/kpi/tzyapz/staynow/ui/AdminUiTest.java`](../../src/test/java/ua/kpi/tzyapz/staynow/ui/AdminUiTest.java) — UI-01…UI-04.
- [`../../src/test/java/ua/kpi/tzyapz/staynow/ui/ContactUiTest.java`](../../src/test/java/ua/kpi/tzyapz/staynow/ui/ContactUiTest.java) — UI-05, UI-06.
- [`../coverage-matrix.md`](../coverage-matrix.md)
- [`../ui-scenarios.md`](../ui-scenarios.md)
- [`../surefire-summary.md`](../surefire-summary.md)

**Код v2 (виданий модуль поза репозиторієм):**

- `code/modules/staynow/v2/src/main/java/ua/kpi/tzyapz/staynow/PriceCalculator.java` — `LOW_SEASON_MONTHS` без `Month.NOVEMBER`.
- `code/modules/staynow/v2/src/main/java/ua/kpi/tzyapz/staynow/BookingValidator.java` — `checkOut.isBefore(today)` замість `checkIn`.
- `code/modules/staynow/v2/src/main/java/ua/kpi/tzyapz/staynow/Availability.java` — `daysBeforeCheckIn > FREE_CANCELLATION_DAYS`.
