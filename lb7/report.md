# Лабораторна робота №7

## Статичний аналіз коду та автоматизація перевірок якості за допомогою GitHub Actions

**Виконав:** Ковальов Гордій  
**Група:** 6.1213-1  
**Дата:** 08.12.2026

## Середовище тестування
- Node.js: 24.20.0 (локально), 22 (GitHub Actions, `ubuntu-latest`)
- npm: 11.19.0
- ESLint: 10.16.0
- Vitest: 5.0.3
- Репозиторій: https://github.com/Sarera1/software-str
- Гілка: lb7

## Статичний аналіз
Файл: src/order-utils.js

Результат `npx eslint src` до виправлення:

```
src/order-utils.js
  2:11  error  'temporaryDiscount' is assigned a value but never used  no-unused-vars
  6:51  error  'shippingCost' is defined but never used                no-unused-vars
  7:20  error  'deliveryCost' is not defined                           no-undef

✖ 3 problems (3 errors, 0 warnings)
```

| Правило | Проблема | Виправлення |
|---|---|---|
| no-unused-vars | 2:11 - змінна `temporaryDiscount` оголошена, але не використовується | Змінну видалено: за Test Basis функція лише перемножує ціну та кількість, знижка не передбачена |
| no-unused-vars | 6:51 - параметр `shippingCost` оголошений, але не використовується | Функція повертає `total + shippingCost`, тобто параметр використовується |
| no-undef | 7:20 - змінна `deliveryCost` не оголошена | Неоголошену `deliveryCost` замінено на параметр `shippingCost` |

| Етап | Errors | Warnings |
|---|---|---|
| До виправлення | 3 | 0 |
| Після виправлення | 0 | 0 |

## Результати тестування
| Функція | Test Data | Expected | Actual | Result |
|---|---|---|---|---|
| calculateOrderTotal | 100, 3 | 300 | 300 | Pass |
| calculateOrderWithDelivery | 300, 100 | 400 | 400 | Pass |

`npx vitest run tests/order-utils.test.js` - 2 passed.  
`npm run lint` - 0 errors, 0 warnings; `npm run test:ci` - 3 файли, 19 passed.

## Continuous Integration
Workflow: Code Quality

| Етап | Expected | Actual | Workflow Run (URL) |
|---|---|---|---|
| Початковий запуск | Success | Success | https://github.com/Sarera1/software-str/actions/runs/48079103110 |
| Контрольоване порушення | Failure | Failure | https://github.com/Sarera1/software-str/actions/runs/48079326472 |
| Після виправлення | Success | Success | https://github.com/Sarera1/software-str/actions/runs/48079500552 |

## Аналіз невдалого запуску
- Step, що завершився невдало: `Run ESLint` (`npm run lint`), процес завершився з кодом 1.
- Правило ESLint: `no-unused-vars`.
- Причина порушення: у `calculateOrderTotal()` додано змінну `const unusedValue = 100;` (рядок 2), яка ніде не використовується - `'unusedValue' is assigned a value but never used`. Функція при цьому повертала правильний результат, і локально `npm run test:ci` мав 19 passed.
- Чому наступний Step не виконався: за замовчуванням кожен Step виконується лише тоді, коли всі попередні завершилися успішно. Після Failure кроку `Run ESLint` крок `Run Unit and Component Integration Tests` отримав статус Skipped - тести не провалилися, а просто не запускалися в цьому Workflow Run.
- Спосіб виправлення: видалено `unusedValue`, локально перевірено `npm run lint` (0 problems) і `npm run test:ci` (19 passed), зміни зафіксовано комітом `Fix lint violation` - наступний запуск Workflow завершився Success.

## Pull Request
Посилання: https://github.com/Sarera1/software-str/pull/5  
Результат Checks: Success - перевірка `Code Quality / quality (pull_request)` пройшла: ESLint 0 problems, тести 19 passed (https://github.com/Sarera1/software-str/actions/runs/48079702735). Pull Request об'єднано з `main` через Merge pull request після успішних Checks.

## Висновок
У ході роботи в гілці `lb7` налаштовано ESLint (`@eslint/js` recommended, `no-unused-vars` і `no-undef` на рівні error) та проаналізовано навчальний файл `src/order-utils.js`. ESLint знайшов 3 порушення: дві невикористані змінні/параметри та одну неоголошену змінну. Порушення виправлено з урахуванням Test Basis: зайву знижку видалено, а в `calculateOrderWithDelivery()` використано параметр `shippingCost` замість неоголошеної `deliveryCost`.

Два нові unit-тести підтвердили, що після виправлення функції працюють правильно (300 і 400). Статичний аналіз перевіряє код без виконання, а тести - фактичну поведінку, тому вони доповнюють одне одного.

Налаштовано GitHub Actions Workflow `Code Quality`, який після push у `lb7`/`main` і для Pull Request до `main` встановлює залежності через `npm ci`, запускає ESLint та локальні тести. Експеримент Success -> Failure -> Success показав, що CI автоматично зупиняє зміну з порушенням правила, навіть якщо тести проходять, а після виправлення знову дає Success.

## Відповіді на контрольні питання

1. **Що таке статичний аналіз програмного коду?**  
   Це перевірка вихідного коду без його виконання: інструмент (наприклад, ESLint) аналізує текст програми й шукає порушення правил, потенційні помилки, невикористаний або неоголошений код, проблеми стилю.

2. **Чим Static Analysis відрізняється від Dynamic Testing?**  
   Static Analysis не запускає програму, а аналізує код (у нас - ESLint знайшов `deliveryCost`, не викликаючи функцію). Dynamic Testing виконує код з тестовими даними та порівнює фактичний результат з очікуваним (Vitest перевірив, що `calculateOrderWithDelivery(300, 100)` повертає 400).

3. **Чому успішні Unit Tests не гарантують високої якості коду?**  
   Тести перевіряють лише описані сценарії. Код може повертати правильний результат і водночас містити зайві змінні, мертвий код, порушення стандартів або дефекти в непротестованих гілках. В експерименті тести мали 19 passed, хоча в коді була невикористана змінна `unusedValue`.

4. **Для чого використовується ESLint?**  
   Для статичного аналізу JavaScript: пошуку помилок і підозрілих конструкцій, перевірки дотримання правил і єдиного стилю коду. ESLint можна запускати локально, у редакторі та в CI.

5. **Що перевіряють правила no-unused-vars та no-undef?**  
   `no-unused-vars` - змінні, параметри або імпорти, які оголошені, але ніде не використовуються (`temporaryDiscount`, `shippingCost`, `unusedValue`). `no-undef` - використання змінних, які ніде не оголошені й не є відомими глобальними (`deliveryCost`).

6. **Чим відрізняються off, warn та error?**  
   `off` (0) - правило вимкнене. `warn` (1) - порушення показується як попередження, але ESLint завершується з кодом 0. `error` (2) - порушення є помилкою, ESLint завершується з кодом 1, тому команда (і крок CI) вважається невдалою.

7. **Чому після виправлення коду необхідно запускати тести?**  
   ESLint підтверджує лише відповідність правилам, а не правильність поведінки. Виправлення може змінити логіку: наприклад, `deliveryCost` можна було «виправити» на `total + 0`, і ESLint не мав би зауважень, але функція повертала б 300 замість 400. Тести перевіряють, що поведінка відповідає Test Basis.

8. **Для чого використовується --max-warnings 0?**  
   Щоб навіть одне попередження (`warn`) призводило до невдалого завершення ESLint. Так у CI діє правило «0 errors, 0 warnings» і попередження не накопичуються непоміченими.

9. **Що таке Continuous Integration?**  
   Це практика частої інтеграції змін у спільний репозиторій, коли кожна зміна (push, Pull Request) автоматично проходить збірку та перевірки - статичний аналіз і тести. Так проблеми виявляються одразу, а не перед релізом.

10. **Яку задачу вирішує GitHub Actions?**  
    Автоматизує виконання Workflow у відповідь на події в репозиторії (push, pull_request тощо): на runner (у нас `ubuntu-latest`) виконуються кроки - отримання коду, встановлення Node.js і залежностей, ESLint, тести. Результат (Success/Failure) показується в Actions і в Checks Pull Request.

11. **Для чого використовуються actions/checkout та actions/setup-node?**  
    `actions/checkout` отримує код репозиторію на runner, без нього там немає файлів проєкту. `actions/setup-node` встановлює потрібну версію Node.js (22) і налаштовує кеш npm за `cache-dependency-path: lb7/package-lock.json`.

12. **Чому в CI використовується npm ci?**  
    `npm ci` встановлює залежності строго за `package-lock.json` (точні версії), не змінює lock-файл, видаляє наявний `node_modules` і завершується помилкою, якщо `package.json` і `package-lock.json` не узгоджені. Це дає відтворюване й швидше встановлення, ніж `npm install`.
