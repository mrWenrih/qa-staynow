# Регресійні дефекти та верифікація виправлень — Спринт 5

**Продукт:** «СтейНау» (*StayNow*) — система онлайн-бронювання номерів готелю  
**Об'єкт регресії:** модуль бізнес-логіки `ua.kpi.tzyapz.staynow`, `staynow-module` v1 `1.0.0` → v2 `2.0.0`  
**Дата прогону:** 2026-12-06  
**Виконавець:** Оніщук Ілля (ІТ)  
**Середовище:** OpenJDK 17.0.21.1, Maven 3.10.0, Linux x86_64, JDK 17  
**Команда запуску:** `mvn -q -B test` (у каталозі `code/modules/staynow/v1` і `code/modules/staynow/v2`)  
**Доказова база:** [`surefire-v1/`](surefire-v1/), [`surefire-v2/`](surefire-v2/), [`regression-log.xlsx`](regression-log.xlsx), [`surefire-comparison.csv`](surefire-comparison.csv), [`surefire-invocations.csv`](surefire-invocations.csv)

> **Принцип Спринта 5:** результати не переписуються зі Спринта 3/4. Усі висновки нижче отримані повторним прогоном того самого набору тестів на v2 2026-12-06. Набір тестів Спринта 4 скопійовано у v1 і v2 без зміни публічних сигнатур; `src/main/java` v2 не змінювався.

---

## 1. Підсумок прогону

| Показник | v1 (1.0.0) | v2 (2.0.0) |
|---|---:|---:|
| Тестових методів у коді | 27 (25 власних + 2 `ExampleTest`) | 27 (25 власних + 2 `ExampleTest`) |
| Тестових викликів Surefire | 76 | 76 |
| Passed викликів | 65 | 71 |
| Failed викликів | 11 | 5 |
| Errors | 0 | 0 |
| Skipped | 0 | 0 |
| Методів із хоча б одним Failed | 8 | 4 |
| Результат `mvn test` | BUILD FAILURE (очікувано для v1) | BUILD FAILURE (регресія v2) |

**По-методні переходи (25 власних JUnit-методів):**

| Перехід | Кількість | Тлумачення |
|---|---:|---|
| `Passed → Passed` | 16 | стабільно |
| `Failed → Passed` | 5 | виправлено — кандидат `Verified → Closed` |
| `Failed → Failed` | 3 | не виправлено — кандидат `Reopened` |
| `Passed → Failed` | 1 | **новий регресійний дефект** |

**По-викличні переходи (76 викликів Surefire):** `Passed → Passed` — 63, `Failed → Passed` — 8, `Failed → Failed` — 3, `Passed → Failed` — **2** (обидва — новий дефект `D7`).

---

## 2. Новий регресійний дефект `D7` / `BUG-07`

### BUG-07: [регресія v2] `PriceCalculator.seasonFactor` не застосовує низький сезон у листопаді (BL-40)

**Severity:** Major  
**Priority:** P2  
**Environment:** модуль `staynow-module` v2 `2.0.0`, `ua.kpi.tzyapz.staynow`, JDK 17.0.21.1, Maven 3.10.0, Linux; `mvn -q -B test`  
**Linked TC / requirement:** `PriceCalculatorSeasonTest#lowSeasonBoundaries`, виклики `[6]` і `[7]` / **BL-40**  
**Reporter:** Оніщук Ілля (ІТ), 2026-12-06  
**Reviewer:** Дубчак Богдан (КТ) — на затвердженні  
**Трекер:** [#19](https://github.com/mrWenrih/qa-staynow/issues/19)

#### Description

У v2 рефакторинг сезонних коефіцієнтів замінив ланцюжок `month == ...` на `EnumSet`:

```java
// v2: code/modules/staynow/v2/src/main/java/ua/kpi/tzyapz/staynow/PriceCalculator.java
private static final Set<Month> LOW_SEASON_MONTHS =
        EnumSet.of(Month.FEBRUARY, Month.MARCH);
```

У переліку **відсутній `Month.NOVEMBER`**. За BL-40 низький сезон — це **лютий, березень і листопад** з коефіцієнтом `0.80`. Через це листопад у v2 обробляється як звичайний сезон `1.00`. Тест `PriceCalculatorSeasonTest#lowSeasonBoundaries` проходив на v1 (8/8 викликів) і падає на v2 (6/8) для дат `2026-11-01` і `2026-11-30`.

У v1 відповідна умова була коректною:

```java
// v1: code/modules/staynow/v1/src/main/java/ua/kpi/tzyapz/staynow/PriceCalculator.java
if (month == Month.FEBRUARY || month == Month.MARCH || month == Month.NOVEMBER) {
    return LOW_SEASON;
}
```

#### Preconditions

- Модуль `code/modules/staynow/v2` версії `2.0.0`; тести Спринта 4 скопійовано без змін.
- JDK 17; у каталозі модуля виконано `mvn -q -B test`.
- Календар 2026: `2026-11-01` — неділя, `2026-11-30` — понеділок.

#### Steps to reproduce

1. Перейти в `code/modules/staynow/v2`.
2. Виконати `mvn -q -B test` (або точково `mvn -B test -Dtest=PriceCalculatorSeasonTest#lowSeasonBoundaries`).
3. Відкрити `target/surefire-reports/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml`.
4. Знайти виклики `lowSeasonBoundaries(int, int, int, String)[6]` і `[7]` — рядки CSV `2026, 11, 1, 0.80` і `2026, 11, 30, 0.80`.
5. Додатково перевірити прямим викликом:
   ```java
   new PriceCalculator().seasonFactor(LocalDate.of(2026, 11, 30)); // очікується 0.80
   new PriceCalculator().nightPrice(new BigDecimal("1000.00"), LocalDate.of(2026, 11, 30)); // очікується 800.00
   ```

#### Actual result

- `seasonFactor(2026-11-01)` → `1.00` (очікувалось `0.80`).
- `seasonFactor(2026-11-30)` → `1.00` (очікувалось `0.80`).
- `nightPrice(1000.00, 2026-11-30)` → `1000.00` (очікувалось `800.00`).
- `total(1000.00, 2026-11-01, 2026-11-03)` → `2000.00`; на v1 для тих самих даних — `1720.00` (різниця через сукупну дію виправлення D3 і регресії D7).
- Surefire v2: `Tests run: 18, Failures: 2` у `PriceCalculatorSeasonTest`; обидва падіння — `expected: <0.80> but was: <1.00>`.

#### Expected result

За **BL-40** `seasonFactor(date)` повертає `0.80` для низького сезону — **лютий, березень, листопад**. Для `2026-11-01` і `2026-11-30` очікується `0.80`; для будньої ночі `2026-11-30` з базовим тарифом `1000.00` — `nightPrice = 800.00`. Тест `lowSeasonBoundaries` має проходити 8/8, як на v1.

#### Докази

| Артефакт | Що підтверджує |
|---|---|
| [`surefire-v1/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml`](surefire-v1/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml) | v1: `tests="18" failures="0"`, `lowSeasonBoundaries` 8/8 Passed |
| [`surefire-v2/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml`](surefire-v2/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml) | v2: `tests="18" failures="2"`; виклики `[6]`, `[7]` Failed |
| [`surefire-v2/ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.txt`](surefire-v2/ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.txt) | текстовий звіт із тими самими двома падіннями |
| [`surefire-invocations.csv`](surefire-invocations.csv) | по-викличний diff 76 викликів, зокрема `Passed → Failed` для `[6]` і `[7]` |
| [`surefire-comparison.csv`](surefire-comparison.csv) | метод `lowSeasonBoundaries`: v1 `Passed 8/8` → v2 `Failed 6/8` |

Фрагмент фактичного виводу Surefire v2:

```text
[ERROR] PriceCalculatorSeasonTest.lowSeasonBoundaries:84 expected: <0.80> but was: <1.00>
[ERROR] PriceCalculatorSeasonTest.lowSeasonBoundaries:84 expected: <0.80> but was: <1.00>
[ERROR] Tests run: 76, Failures: 5, Errors: 0, Skipped: 0
```

#### Root cause

Регресію внесено саме рефакторингом сезонів у v2: `LOW_SEASON_MONTHS` містить лише `FEBRUARY` і `MARCH`, тоді як v1 і BL-40 вимагають ще `NOVEMBER`. Це не зміна сигнатур і не наслідок тестів — це зміна бізнес-правила в `src/main/java`.

#### Impact

- Для листопада втрачається знижка низького сезону `0.80`: будня ніч коштує `1000.00` замість `800.00` — **на 25 % дорожче** за очікувану.
- Дефект впливає на `seasonFactor`, `nightPrice`, `total`, а отже — на «Price Summary» у demo та на підсумкову вартість бронювання.
- Це єдиний перехід `Passed → Failed` у наборі; за критерієм **К2** плану регресії він блокує `go`.

#### Запропонований текст Issue

```markdown
## BUG-07: [регресія v2] PriceCalculator.seasonFactor не застосовує низький сезон у листопаді (BL-40)

**Severity:** Major
**Priority:** P2
**Environment:** модуль staynow v2 (2.0.0), JDK 17, Linux, `mvn -q -B test`
**Linked TC / requirement:** `PriceCalculatorSeasonTest#lowSeasonBoundaries` ([6], [7]) / BL-40
**Reporter:** Оніщук Ілля, 2026-12-06
**Reviewer:** Дубчак Богдан, 2026-12-06

### Description
У v2 `LOW_SEASON_MONTHS = EnumSet.of(Month.FEBRUARY, Month.MARCH)` — загублено `Month.NOVEMBER`.
За BL-40 низький сезон — лютий, березень, листопад (0.80). Тест проходив на v1 (8/8) і падає на v2 (6/8)
для 2026-11-01 і 2026-11-30: expected 0.80, actual 1.00.

### Preconditions
- `new PriceCalculator()`; дати 2026-11-01 (нд) і 2026-11-30 (пн).

### Steps to reproduce
1. `mvn -q -B test` у `code/modules/staynow/v2`.
2. Відкрити `TEST-ua.kpi.tzyapz.staynow.PriceCalculatorSeasonTest.xml`.
3. Перевірити виклики `lowSeasonBoundaries[6]` і `[7]`.

### Actual result
`seasonFactor(2026-11-30)` = 1.00; `nightPrice(1000.00, 2026-11-30)` = 1000.00.

### Expected result
`seasonFactor(2026-11-30)` = 0.80; `nightPrice(1000.00, 2026-11-30)` = 800.00 (BL-40).

### Attachments
`docs/sprint5/surefire-v1/`, `docs/sprint5/surefire-v2/`, `docs/sprint5/surefire-comparison.csv`,
`docs/sprint5/defects-regression.md`.
```

---

## 3. По-методне порівняння Surefire v1 vs v2

Формат «Passed (p/n)» — кількість passed-викликів / усього викликів методу. `Passed` на рівні методу означає, що **всі** його параметризовані виклики пройшли. Рядки `зразок` — `ExampleTest`, який входить у 76 викликів, але не входить у 25 власних тестів.

| ID | Клас#метод | Вимога | v1 | v2 | Перехід | Дефект |
|---|---|---|---|---|---|---|
| UT-01 | `BookingValidatorTest#validBookingReturnsNoErrors` | BL10 | Passed (1/1) | Passed (1/1) | **Passed → Passed** | — |
| UT-02 | `BookingValidatorTest#checkOutNotAfterCheckInFails` | BL10 | Passed (2/2) | Passed (2/2) | **Passed → Passed** | — |
| UT-03 | `BookingValidatorTest#nightsBoundaries` | BL10 | Failed (2/3) | Passed (3/3) | **Failed → Passed** | D1 (#5) |
| UT-04 | `BookingValidatorTest#checkInRelativeToTodayBoundaries` | BL10 | Failed (2/3) | Failed (2/3) | **Failed → Failed** | D2 (#6) |
| UT-05 | `BookingValidatorGuestsTest#guestsCapacityBoundaries` | BL10 | Passed (4/4) | Passed (4/4) | **Passed → Passed** | — |
| UT-06 | `BookingValidatorContactTest#validEmailsAccepted` | BL20 | Passed (2/2) | Passed (2/2) | **Passed → Passed** | — |
| UT-07 | `BookingValidatorContactTest#invalidEmailFormatsRejected` | BL20 | Passed (4/4) | Passed (4/4) | **Passed → Passed** | — |
| UT-08 | `BookingValidatorContactTest#phoneDigitsCountBoundaries` | BL20 | Passed (3/3) | Passed (3/3) | **Passed → Passed** | — |
| UT-09 | `BookingValidatorContactTest#invalidPhonePrefixAndChars` | BL20 | Passed (3/3) | Passed (3/3) | **Passed → Passed** | — |
| UT-10 | `BookingValidatorContactTest#validateOverloadCollectsEmailPhoneErrors` | BL20 | Passed (1/1) | Passed (1/1) | **Passed → Passed** | — |
| UT-11 | `PriceCalculatorWeekendTest#isWeekendNightDaysCheck` | BL30 | Failed (2/4) | Passed (4/4) | **Failed → Passed** | D3 (#12) |
| UT-12 | `PriceCalculatorSeasonTest#summerHighSeasonBoundaries` | BL40 | Passed (4/4) | Passed (4/4) | **Passed → Passed** | — |
| UT-13 | `PriceCalculatorSeasonTest#winterHighSeasonBoundaries` | BL40 | Passed (6/6) | Passed (6/6) | **Passed → Passed** | — |
| UT-14 | `PriceCalculatorSeasonTest#lowSeasonBoundaries` | BL40 | Passed (8/8) | Failed (6/8) | **Passed → Failed** | **D7 (новий, регресія v2)** |
| UT-15 | `PriceCalculatorNightTest#nightPriceRoundedHalfUp` | BL50 | Failed (0/2) | Passed (2/2) | **Failed → Passed** | D3 (#12), D4 (#7) |
| UT-16 | `PriceCalculatorNightTest#longStayDiscountBoundaries` | BL50 | Passed (2/2) | Passed (2/2) | **Passed → Passed** | — |
| UT-17 | `PriceCalculatorNightTest#nightPriceWeekdayHasNoSurcharge` | BL50 | Failed (2/3) | Passed (3/3) | **Failed → Passed** | D3 (#12) |
| UT-18 | `PriceCalculatorTotalTest#totalSumsNightsWithMixedSeasons` | BL50 | Passed (1/1) | Passed (1/1) | **Passed → Passed** | — |
| UT-19 | `PriceCalculatorTotalTest#invalidTotalParametersThrow` | BL50 | Passed (1/1) | Passed (1/1) | **Passed → Passed** | — |
| UT-20 | `CancellationFeeTest#cancellationFeeBoundaries` | BL60 | Failed (5/6) | Failed (5/6) | **Failed → Failed** | D5 (#13) |
| UT-21 | `CancellationFeeTest#cancellationFeeRejectsNullAndNegativeTotal` | BL60 | Passed (1/1) | Passed (1/1) | **Passed → Passed** | — |
| UT-22 | `AvailabilityTest#refundCalculatesDifferenceCorrectly` | BL60 | Failed (1/2) | Failed (1/2) | **Failed → Failed** | D5 (#13) |
| UT-23 | `AvailabilityTest#adjacentBookingsAreAvailable` | BL70 | Failed (0/2) | Passed (2/2) | **Failed → Passed** | D6 (#15) |
| UT-24 | `AvailabilityTest#overlappingBookingsNotAvailable` | BL70 | Passed (5/5) | Passed (5/5) | **Passed → Passed** | — |
| UT-25 | `AvailabilityTest#bookingOccupiedRoomThrows` | BL70 | Passed (1/1) | Passed (1/1) | **Passed → Passed** | — |
| зразок | `ExampleTest#twoWeekdayNightsRegularSeason` | BL10/BL20, BL50 (зразок) | Passed (1/1) | Passed (1/1) | **Passed → Passed** | — |
| зразок | `ExampleTest#validBookingHasNoErrors` | BL10/BL20, BL50 (зразок) | Passed (1/1) | Passed (1/1) | **Passed → Passed** | — |

### 3.1. Розподіл за класами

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

---

## 4. Верифікація старих дефектів модуля v1

| ID | Issue | Вимога | v1 | v2 | Пропонований статус | Доказ на v2 |
|---|---|---|---|---|---|---|
| D1 | [#5](https://github.com/mrWenrih/qa-staynow/issues/5) | BL-10 | Failed | **Passed** | **Closed (reason: verified)** | `nightsBoundaries` 3/3 Passed; умова `nights > MAX_NIGHTS` |
| D2 | [#6](https://github.com/mrWenrih/qa-staynow/issues/6) | BL-10 | Failed | **Failed** | **Reopened** | `checkInRelativeToTodayBoundaries[1]` досі Failed; код перевіряє `checkOut.isBefore(today)` |
| D3 | [#12](https://github.com/mrWenrih/qa-staynow/issues/12) | BL-30 | Failed | **Passed** | **Closed (reason: verified)** | `isWeekendNightDaysCheck` 4/4, `nightPriceWeekdayHasNoSurcharge` 3/3, `nightPriceRoundedHalfUp` 2/2 |
| D4 | [#7](https://github.com/mrWenrih/qa-staynow/issues/7) | BL-50 | Failed | **Passed** | **Closed (reason: verified)** | `nightPriceRoundedHalfUp` 2/2 Passed (`498.33`, `129.99`); `HALF_UP` |
| D5 | [#13](https://github.com/mrWenrih/qa-staynow/issues/13) | BL-60 | Failed | **Failed** | **Reopened** | 7 днів: `cancellationFee` = `500.00` замість `0.00`; `refund` = `500.00` замість `1000.00` |
| D6 | [#15](https://github.com/mrWenrih/qa-staynow/issues/15) | BL-70 | Failed | **Passed** | **Closed (reason: verified)** | `adjacentBookingsAreAvailable` 2/2 Passed; перетини `overlappingBookingsNotAvailable` 5/5 Passed |
| D7 | [#19](https://github.com/mrWenrih/qa-staynow/issues/19) | BL-40 | Passed | **Failed** | **New (регресія v2)** | `lowSeasonBoundaries[6]`, `[7]` Failed; листопад → `1.00` замість `0.80` |

**Підсумок:** 4 дефекти підтверджено виправленими (`D1`, `D3`, `D4`, `D6`), 2 дефекти не виправлено (`D2`, `D5`), 1 новий регресійний дефект (`D7`).

---

## 5. Готові коментарі для GitHub Issues

Нижче — текст, який можна додати коментарем до відповідного Issue після затвердження КТ. Дати, тести й фактичні результати вже підставлені; нічого не змінюйте без повторного прогону.

### Issue #5 — `BUG-01: BookingValidator.validate відхиляє бронювання рівно на 30 ночей` → **Closed (verified)**

> **Регресійна верифікація v2 · 2026-12-06 · Оніщук Ілля (ІТ)**
>
> **Статус:** Verified → **Closed** (reason: `verified`).
>
> **Тест:** `BookingValidatorTest#nightsBoundaries` (параметри 1, 30, 31 ночей).
>
> **v1:** Failed — 2/3 Passed; виклик «30 ночей» повертав `NIGHTS_OUT_OF_RANGE`.
> **v2:** Passed — 3/3; виклик «30 ночей» повертає порожній список, «31 ночей» — `NIGHTS_OUT_OF_RANGE`.
>
> **Перевірка коду:** у v2 умову `nights >= MAX_NIGHTS` замінено на `nights > MAX_NIGHTS`.
>
> **Доказ:** `docs/sprint5/surefire-v2/TEST-ua.kpi.tzyapz.staynow.BookingValidatorTest.xml`; `docs/sprint5/surefire-comparison.csv` (UT-03, Failed → Passed).
>
> Виправлення підтверджено. Закриваю з причиною `verified`.

### Issue #6 — `BUG-02: BookingValidator.validate не відхиляє заїзд у минулому...` → **Reopened**

> **Регресійна верифікація v2 · 2026-12-06 · Оніщук Ілля (ІТ)**
>
> **Статус:** **Reopened** — заявлене виправлення не підтверджено.
>
> **Тест:** `BookingValidatorTest#checkInRelativeToTodayBoundaries`.
>
> **v1:** Failed — 2/3 Passed; виклик `[1]` (`checkIn = 2026-05-31`, `today = 2026-06-01`) не повертав `CHECK_IN_IN_PAST`.
> **v2:** Failed — 2/3; той самий виклик `[1]` досі не повертає `CHECK_IN_IN_PAST` (`expected: <true> but was: <false>`).
>
> **Фактичний результат v2:** `validate(2026-05-31, 2026-06-02, 2, 3, 2026-06-01)` повертає порожній список.
> **Очікуваний результат:** список містить `BookingError.CHECK_IN_IN_PAST` (BL-10).
>
> **Причина:** у `BookingValidator.validate` досі перевіряється `checkOut.isBefore(today)` замість `checkIn.isBefore(today)`.
>
> **Доказ:** `docs/sprint5/surefire-v2/TEST-ua.kpi.tzyapz.staynow.BookingValidatorTest.xml`; `docs/sprint5/surefire-comparison.csv` (UT-04, Failed → Failed).
>
> Повертаю розробнику. Для закриття потрібен повторний прогін після виправлення.

### Issue #7 — `BUG-04: PriceCalculator.nightPrice округлює вартість ночі вниз...` → **Closed (verified)**

> **Регресійна верифікація v2 · 2026-12-06 · Оніщук Ілля (ІТ)**
>
> **Статус:** Verified → **Closed** (reason: `verified`).
>
> **Тест:** `PriceCalculatorNightTest#nightPriceRoundedHalfUp`.
>
> **v1:** Failed — 0/2 (`498.33` → `433.32`, `129.99` → `129.98`).
> **v2:** Passed — 2/2 (`498.33`, `129.99`).
>
> **Перевірка коду:** `RoundingMode.DOWN` замінено на `RoundingMode.HALF_UP`.
>
> **Доказ:** `docs/sprint5/surefire-v2/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorNightTest.xml`; `docs/sprint5/surefire-comparison.csv` (UT-15, Failed → Passed).
>
> Виправлення підтверджено. Закриваю з причиною `verified`.

### Issue #12 — `BUG-03: PriceCalculator.isWeekendNight не враховує п'ятницю...` → **Closed (verified)**

> **Регресійна верифікація v2 · 2026-12-06 · Оніщук Ілля (ІТ)**
>
> **Статус:** Verified → **Closed** (reason: `verified`).
>
> **Тести:**
> - `PriceCalculatorWeekendTest#isWeekendNightDaysCheck` — v1 Failed 2/4 (пт, нд) → v2 Passed 4/4;
> - `PriceCalculatorNightTest#nightPriceWeekdayHasNoSurcharge` — v1 Failed 2/3 (пт) → v2 Passed 3/3;
> - `PriceCalculatorNightTest#nightPriceRoundedHalfUp` — v1 Failed 0/2 → v2 Passed 2/2.
>
> **Перевірка коду:** у v2 `isWeekendNight` повертає `dow == FRIDAY || dow == SATURDAY`.
>
> **Доказ:** `docs/sprint5/surefire-v2/TEST-ua.kpi.tzyapz.staynow.PriceCalculatorWeekendTest.xml`, `...PriceCalculatorNightTest.xml`; `docs/sprint5/surefire-comparison.csv` (UT-11, UT-15, UT-17 — усі Failed → Passed).
>
> Виправлення підтверджено. Закриваю з причиною `verified`.

### Issue #13 — `BUG-05: Availability.cancellationFee стягує штраф 50 % при скасуванні рівно за 7 днів` → **Reopened**

> **Регресійна верифікація v2 · 2026-12-06 · Оніщук Ілля (ІТ)**
>
> **Статус:** **Reopened** — заявлене виправлення не підтверджено.
>
> **Тести:**
> - `CancellationFeeTest#cancellationFeeBoundaries` — v1 Failed 5/6 → v2 Failed 5/6; виклик `[2]` (7 днів) повертає `500.00` замість `0.00`;
> - `AvailabilityTest#refundCalculatesDifferenceCorrectly` — v1 Failed 1/2 → v2 Failed 1/2; для 7 днів `refund` = `500.00` замість `1000.00`.
>
> **Фактичний результат v2:** `cancellationFee(1000.00, 7)` = `500.00`; `refund(1000.00, 7)` = `500.00`.
> **Очікуваний результат:** `0.00` і `1000.00` (BL-60: 7 і більше днів — безкоштовно).
>
> **Причина:** умова `daysBeforeCheckIn > FREE_CANCELLATION_DAYS` не змінена на `>=`.
>
> **Доказ:** `docs/sprint5/surefire-v2/TEST-ua.kpi.tzyapz.staynow.CancellationFeeTest.xml`, `...AvailabilityTest.xml`; `docs/sprint5/surefire-comparison.csv` (UT-20, UT-22 — Failed → Failed).
>
> Повертаю розробнику. Для закриття потрібен повторний прогін після виправлення.

### Issue #15 — `BUG-06: Availability.isAvailable вважає зайнятим номер, коли виїзд збігається з заїздом...` → **Closed (verified)**

> **Регресійна верифікація v2 · 2026-12-06 · Оніщук Ілля (ІТ)**
>
> **Статус:** Verified → **Closed** (reason: `verified`).
>
> **Тест:** `AvailabilityTest#adjacentBookingsAreAvailable`.
>
> **v1:** Failed — 0/2 (обидва суміжні інтервали `[2026-07-05, 2026-07-10)` і `[2026-07-15, 2026-07-20)` вважалися зайнятими).
> **v2:** Passed — 2/2; водночас `overlappingBookingsNotAvailable` — 5/5 Passed (реальні перетини й надалі заборонені).
>
> **Перевірка коду:** перетин обчислюється напіввідкрито: `checkIn.isBefore(s.checkOut()) && s.checkIn().isBefore(checkOut)`.
>
> **Доказ:** `docs/sprint5/surefire-v2/TEST-ua.kpi.tzyapz.staynow.AvailabilityTest.xml`; `docs/sprint5/surefire-comparison.csv` (UT-23, Failed → Passed).
>
> Виправлення підтверджено. Закриваю з причиною `verified`.

### Issue [#19](https://github.com/mrWenrih/qa-staynow/issues/19) — `BUG-07` (створено 2026-12-06)

Поля створеного Issue:

| Поле | Значення |
|---|---|
| Title | `BUG-07: [регресія v2] PriceCalculator.seasonFactor не застосовує низький сезон у листопаді (BL-40)` |
| Labels | `bug`, `module`, `regression`, `sprint:5` |
| Severity | Major |
| Priority | P2 |
| Requirement | BL-40 |
| Linked test | `PriceCalculatorSeasonTest#lowSeasonBoundaries` |
| v1 result | Passed (8/8) |
| v2 result | Failed (6/8) |
| Assignee | розробник модуля / КТ на розподіл |

---

## 6. Дефекти demo-застосунку (Спринт 3): результати ручної перевірки 2026-12-06

Усі 28 ручних кейсів (`TC-01`–`TC-28`) пройдено проти `https://automationintesting.online` 2026-12-06 (виконавець — Оніщук Ілля; **22 Passed, 6 Failed, 0 Blocked, 0 Skipped**). Статуси `BUG-001…BUG-008` оновлено, `BUG-009` додано у [`regression-log.xlsx`](regression-log.xlsx):

**Підсумковий Pass Rate v2:** `49 / 59 = 83,1 %` (JUnit `21/25`, WebDriver `6/6`, ручні `22/28`; `Blocked = 0`, `Skipped = 0`).

| ID | Issue | Вимога | Severity | Пов'язані TC | v1 | v2 (2026-12-06) | Статус після регресії | Факт перевірки на demo |
|---|---|---|---|---|---|---|---|---|
| `BUG-001` | `tiktakson/tzyaps1 #15` | F20 | Blocker | `TC-03`, `TC-07`, `TC-09`–`TC-12` | Open | **Passed** | **Closed (not reproducible)** | Кнопка «Book now» переходить на `/reservation/{id}`; календар, `Price Summary`, створення/валідація бронювання й `Cancel` працюють без спінера та HTTP 500 |
| `BUG-002` | `tiktakson/tzyaps1 #16` | F90 | Minor | `TC-19` | Open | **Failed** | **Open (підтверджено v2)** | Видалення мишею працює (`DELETE` 200), але контрол лишається `<span class="fa fa-remove roomDelete">` без `role`/`tabindex`/`aria-label`; `Tab`/`Enter`/`Space` не діють |
| `BUG-003` | `tiktakson/tzyaps1 #19` | F30 | Major | `TC-05`, `TC-06` | Open | **Failed** | **Open (підтверджено v2)** | Віджет `Check Availability` приймає `Check Out < Check In` і `0` ночей без помилки валідації; `GET /ui-api/room` повертає HTTP 200 |
| `BUG-004` | `tiktakson/tzyaps1 #20` | F10 | Minor | `TC-24` | Open | **Failed** | **Open (підтверджено v2)** | Клік «Amenities» змінює URL на `/#amenities`, але `scrollY = 0`, елемент `#amenities` у DOM відсутній |
| `BUG-005` | `tiktakson/tzyaps1 #21` | GUI70 | Minor | `TC-25` | Open | **Failed** | **Open (підтверджено v2)** | На неавторизованій сторінці `/admin` у шапці разом із формою `Login` відображається кнопка `Logout` |
| `BUG-006` | `tiktakson/tzyaps1 #22` | F70 | Major | `TC-26` | Open | **Failed** | **Open (підтверджено v2)** | Контактна форма приймає `Phone = phoneisnotdigit` (`POST /ui-api/message` → 200) і показує подяку без валідації |
| `BUG-007` | `tiktakson/tzyaps1 #23` | F100 | Normal | `TC-27` | Open | **Passed** | **Closed (not reproducible)** | Після відкриття непрочитаного листа й `Close` без F5 рядок змінюється на `read-true`, бейдж `Messages` у шапці оновлюється |
| `BUG-008` | `tiktakson/tzyaps1 #24` | GUI40 | Minor | `TC-28` | New (needs info) | **Passed** | **Closed (not reproducible)** | На `/admin/report` кнопка `Cancel` у модальному вікні бронювання закриває форму без збереження |
| `BUG-009` | `tiktakson/tzyaps1 #28` | F85 | Minor | `TC-10`, `TC-16`, `TC-20`, `TC-28` | Open | **Failed** | **Open (підтверджено v2)** | Після Logout клієнт перенаправляє на `/` та анулює сесію, але `POST /ui-api/auth/logout` повертає HTTP 500; вихід не блокує, однак це серверна помилка |

> `BUG-009` внесено до реєстру як самостійний дефект (Minor/P3, основна вимога `F85`; похідні `F80`, `GUI70`). Він не впливає на Pass Rate, бо ручні кейси виходу проходять, але збільшує кількість відкритих дефектів.

---

## 7. Висновок для `go / no-go`

1. **К2 (безумовний) — порушено.** Є один перехід `Passed → Failed`: `D7` / `BL-40` / листопад. За планом регресії це автоматично означає **`no-go`** до усунення дефекту й повторного прогону.
2. **К1 — виконано (0 відкритих `Blocker`/`Critical`).** У модулі відкритих `Blocker`/`Critical` немає (`D7` — Major), а на demo **`BUG-001` (Blocker) більше не відтворюється** після оновлення застосунку постачальником (разом із `BUG-007` і `BUG-008`; 6 дефектів demo досі відтворюються: `BUG-002`–`BUG-006` і `BUG-009`).
3. **D2 і D5 — `Reopened`.** Вони не є новою регресією, але заявлені виправлення не підтверджені; їх потрібно повернути розробнику.
4. **К4 (Pass Rate) — не виконано: 83,1 % по повному набору v2** (`49 / 59`: 21 JUnit + 6 WebDriver + 22 ручні при 10 падіннях: 4 JUnit + 6 ручні), що нижче порога 90 %.
5. **Рекомендації для розробників перед випуском (умова для отримання `go`):** виправити `D7` (додати `Month.NOVEMBER`), `D2` (`checkIn.isBefore(today)`) і `D5` (`>= FREE_CANCELLATION_DAYS`), після чого повторити `mvn -q -B test` на v2. Це **не задача команди тестування у межах Спринта 5**: команда тестування фіксує дефекти та надає рекомендації, а виправлення й повторний прогін виконують розробники. Після виправлень команда тестування переверифікує дефекти й поновить Surefire v2, журнал та Issues.

---

## 8. Пов'язані файли

- [`regression-log.xlsx`](regression-log.xlsx) — журнал на 59 кейсів, аркуші «Підсумок», «Порівняння Surefire», «Surefire 76 викликів», «Дефекти».
- [`surefire-v1/`](surefire-v1/) — 10 XML + 10 TXT звітів прогону v1.
- [`surefire-v2/`](surefire-v2/) — 10 XML + 10 TXT звітів прогону v2.
- [`surefire-comparison.csv`](surefire-comparison.csv) — 27 методів, по-методний diff.
- [`surefire-invocations.csv`](surefire-invocations.csv) — 76 викликів, по-викличний diff.
- [`sections-6-7.md`](sections-6-7.md) — чернетка розділів 6–7 звіту про якість.
- [`../coverage-matrix.md`](../coverage-matrix.md) — матриця покриття BL-10…BL-70.
- [`../ui-scenarios.md`](../ui-scenarios.md) — 6 WebDriver-сценаріїв.
- [`../surefire-summary.md`](../surefire-summary.md) — протокол прогону v1 від 2026-11-18.
- [`../../src/test/java/ua/kpi/tzyapz/staynow/PriceCalculatorSeasonTest.java`](../../src/test/java/ua/kpi/tzyapz/staynow/PriceCalculatorSeasonTest.java) — тест, що виявив регресію.
- `code/modules/staynow/v2/src/main/java/ua/kpi/tzyapz/staynow/PriceCalculator.java` — код v2 з дефектом (виданий модуль поза цим репозиторієм).
