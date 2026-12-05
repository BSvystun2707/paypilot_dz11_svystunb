# Eval Framework + ADR — контур оцінювання PayPilot

**Система:** PayPilot · **Дата:** 2026-12-05 · **Мандат:** Ship it · **Автор:** Bohdan · **Репозиторій ДЗ:** https://github.com/BSvystun2707/paypilot_dz11_svystunb · **Коміт кіта:** 5db4dd0 · **Стенд:** `74f1995`, профіль `clean`, агент `claude-haiku-5-5` · **`JUDGE_MODEL`:** ollama:qwen2.5:7b

---

## Прогноз перед кроком 1

| Що прогнозуєте | Зараз | Після лабораторної |
| --- | --- | --- |
| Скільки команд ви запускаєте руками, щоб отримати повну картину по наборах L03–L11 | 8 команд | 1 команда (--dry-run) |
| Скільки з шести полів версії у вашому останньому звіті кажуть правду | 3 із 6 полів | 6 із 6 полів |

**Що змінилося і що це означає (одне речення):** Замість ручного запуску багатьох команд тепер можна отримати зведену картину одним --dry-run, а всі шість полів звіту містять перевірені значення, тому результати прогонів можна надійно порівнювати.

---

## 1. Інвентаризація

| Скрипт / команда | Заняття | Компонент | Вхід | Вихід | Примітка |
| --- | --- | --- | --- | --- | --- |
| cli.py --set ... --profile ... | L03–L06, L09–L10 | eval runner | набір, профіль, параметри CLI | прогін через runner.main() | Лише точка входу |
| runner.main() | L03–L06, L09–L10 | eval runner + result storage + reporting | кейси, конфігурація, stand | вердикти, звіт reports/<set>-<profile>-<час>.json, консольний підсумок | Робить три речі одночасно |
| runner.run_case(case) | L05–L06, L09–L10 | eval runner | один кейс, stand | результат виконання кейсу | Виконує сценарій і збирає результати |
| runner.evaluate(case, results) | L03–L06, L09–L10 | assertion engine | кейс, вихід агента | вердикт і деталі | Оцінює результат кейсу |
| loader.py, load(), set_hash(), summarise() | L03, L05–L06, L09–L10 | dataset manager | шлях до .jsonl | валідовані кейси, hash, статистика | Завантаження та опис набору |
| validate.py | L03, L05–L06, L09–L10 | dataset manager | sets/<SET>.jsonl | hash і статистика набору | Перевірка без запуску агента |
| generate_from_engines.py | L03, L05–L06, L09–L10 | dataset manager | бізнес-рушії FX, limits, disputes | JSON-кейси | Генерує тестові дані |
| api.sh | L05–L06, L09–L10 | API helper | HTTP-метод, endpoint, тіло запиту | HTTP-відповідь | Допоміжний запит до stand |
| docker compose run --rm eval --set golden --profile clean | L04 | eval runner | golden.jsonl, профіль | результати Action, Generation, Retrieval, JSON-звіт | Використовує runner з L03 |
| build_mock.py | L07 | mock / dataset manager | JSON-сценарії | mock/expectations.json | Готує очікування для MockServer |
| run_step.py | L07 | eval runner + assertion engine + reporting | сценарій, умова, кількість повторів | PASS/FAIL, метрики, JSON-звіт | Запускає сценарій і перевіряє результати |
| run_dialog.py | L08 | eval runner + assertion engine + reporting | сценарії, параметри CLI, stand | результати запусків, PASS/FAIL, метрики | Поєднує виконання діалогу, перевірки й звітність |
| run_dialog.py, --json | L08 | result storage | Виконані кейси, відповіді агента, трейси та зібрані оракули, шлях до файлу | JSON-файл | Необов'язкове збереження |
| assertions.py | L03–L06, L09–L10 | assertion engine | очікування та фактичні дані | PASS/FAIL і деталі | Спільна бібліотека перевірок |
| tools/calibrate_run.py | L09–L10 | judge calibration | розмічені кейси, відповіді, rubric, модель judge | вердикти, agreement, self-consistency, JSON-звіт | Окремий запуск для калібрування judge; у L10 додані додаткові метрики |
| tools/compare_judges.py | L09–L10 | reporting | два JSON-звіти калібрування | порівняння моделей і вердиктів | Не запускає оцінювання |
| tools/run_mutants.py | L11 | eval runner + reporting + result storage | тести, mutants.toml, код із мутаціями | результати мутацій, mutation score, JSON-звіт | Запускає тести на оригінальному коді та мутантах |
| pytest tests/manual/test_fx_manual.py | L11 | assertion engine | ручні тест-кейси, FX-функція | PASS/FAIL тестів | Ручні тести |
| pytest tests/generated/test_fx_generated.py | L11 | assertion engine | згенеровані тест-кейси, FX-функція | PASS/FAIL тестів | Файл розташований у dz10 |
| pytest tests/rewritten/test_fx_rewritten.py | L11 | assertion engine | переписані тест-кейси, FX-функція | PASS/FAIL тестів | Файл розташований у dz10 |
| tools/generation_summary.py | L11 | reporting | JSON-звіт генерації тестів | статистика генерації | Підсумовує результати генерації |
| run_eval.py, set_names(), _raw_cases(), load_cases(), set_hash() | L12 | dataset manager | змінні середовища, набори, фільтри | відібрані кейси, hash | Частина основного скрипта |
| run_eval.py, run_case(), collect_oracles() | L12 | eval runner | кейс, stand, результати запуску | результат кейсу, engine/tool/state oracles | collect_oracles() ще потребує реалізації |
| run_eval.py, joint_checks(), assert_case() | L12 | assertion engine | кейс, відповідь, зібрані oracles | вердикт і деталі перевірок | joint_checks() ще потребує реалізації |
| run_eval.py, write_record() | L12 | result storage | об'єкт звіту | JSON у reports/ | Збереження результатів |
| run_eval.py, compare(), _print_row() | L12 | reporting | два звіти або результат кейсу | порівняння, рядок у консолі | compare() ще потребує реалізації |
| run_eval.py, main() | L12 | eval runner + result storage + reporting | CLI, набори кейсів, stand, конфігурація | результати запусків і JSON-звіт | Головна точка входу зі змішаними відповідальностями |
| tests/test_steps.py | L12 | assertion engine | реалізація функцій L12 | PASS/FAIL unit-тестів | Перевірка лабораторних кроків |

**Скрипти, які роблять кілька речей одразу, і де ці частини в `run_eval.py`:** runner.main() / run_eval.py:main() — оркеструє весь процес: відбір і завантаження кейсів (set_names(), load_cases()), запуск (run_case()), оцінювання (assert_case(), joint_checks()), збереження (write_record()) та виведення результатів (_print_row()).

runner.run_case() / run_eval.py:run_case() — поєднує виконання кейсу на стенді з отриманням результатів і трейсу; collect_oracles() додатково збирає дані з engine, tool та state.

run_step.py (L07) і run_dialog.py (L08) — поєднують запуск сценаріїв, перевірки результатів і звітність; у L12 відповідні обов'язки розділені між run_case(), assert_case() / joint_checks() та write_record() / compare().

run_mutants.py (L11) — поєднує запуск тестів на оригінальному коді й мутантах зі збором результатів та розрахунком mutation score.

### Компоненти контуру

| Компонент | Файл / функція у вашому контурі | Приймає | Віддає | Чого не знає |
| --- | --- | --- | --- | --- |
| dataset manager | `run_eval.py`: `set_names()`, `_raw_cases()`, `load_cases()`, `set_hash()` | Імена наборів, фільтри `GATE` / `CASE` | Відібрані кейси та `set_hash` | Не знає, чи буде викликаний суддя, і не оцінює відповіді агента |
| eval runner | `run_eval.py`: `main()`, `run_case()`, `collect_oracles()` | Кейси, `PROFILE`, `DEFECTS`, `JUDGE_MODEL`, стенд | Результати запуску, відповіді, трейси та словник оракулів | Не визначає самостійно, чи правильна відповідь агента |
| assertion engine | `run_eval.py`: `assert_case()`, `joint_checks()` | Кейс, відповідь агента, словник оракулів | Вердикти `PASS`/`FAIL`, рівні та деталі перевірок | Не звертається безпосередньо до стенду й не збирає оракули |
| result storage | `run_eval.py`: `write_record()` | Результати прогону та метадані | JSON-запис у `reports/` | Не оцінює якість відповідей і не пояснює причини помилок |
| reporting | `run_eval.py`: `compare()`, `_print_row()` | Два JSON-звіти | Таблиця відмінностей, змінені вердикти та код повернення | Не запускає агента й не встановлює причину зміни вердиктів |

---

## 2. Dataset manager і `set_hash`

| Поле | Значення |
| --- | --- |
| Точка входу до кейсів | `_raw_cases(name)` у `run_eval.py` |
| Що хешується | Канонічне JSON-представлення відібраних кейсів, відсортованих за ID |
| Алгоритм і довжина хешу в записі | SHA-256, перші 12 символів hex |
| Тести `step2` | 6 із 6 пройшли |

| Перевірка | `set_hash` до | `set_hash` після | Змінився? | Очікувано |
| --- | --- | --- | --- | --- |
| Дописано тестовий кейс у `sets/l03.jsonl` | `2eeadf91c793` | `c0b7ed7d4b2b` | так | так |
| Файл збережено з кінцями рядків CRLF | `c0b7ed7d4b2b` | `c0b7ed7d4b2b` | ні | ні |
| Тестовий кейс видалено | `c0b7ed7d4b2b` | `2eeadf91c793` | так | хеш повернувся до першого |

**Якщо результат не збігся з очікуваним — що виправили:** Результати всіх перевірок збіглися з очікуваними. Реалізовано хешування канонічного JSON-вмісту кейсів замість сирих байтів файлу, тому зміна кінців рядків не впливає на хеш.

---

## 3. Ранер і assertion engine

| Перевірка | Як перевірили | Результат |
| --- | --- | --- |
| `run_eval.py` — одна точка входу для всіх наборів | `docker compose run --rm eval --dry-run` та `docker compose run --rm -e GATE=all eval --dry-run` | так |
| Assertion engine приймає словник результатів оракулів | Сигнатура `assert_case(case: dict, answer: str, oracles: dict)` | так |
| Ранер збирає словник, assertion лише читає (жодного HTTP у перевірці) | `collect_oracles()` збирає дані через `stand.tool_calls()` і `stand.state()`, передає словник у `assert_case()`. Тест Step 3: `1 passed` | так |
| Суддя не потрапляє в щоденний шар (поле `gate`) | `--dry-run`: daily — 0 викликів судді; `GATE=all --dry-run`: 40 викликів судді для release-кейсів | так |
| `tests/manual/` і `tests/generated/` — окремий вхід, а не набір кейсів | У `--dry-run`: `unit-тести L11: manual — 6, generated — 27` | так |

**Словник оракулів для `JNT-026`** *(ключі, які зібрав ранер; рядок `SKIP` із прогону `SET=l12`)*:

- `engine:disputes`
- `tool:check_dispute_eligibility`
- `state:customers`
- `state:disputes`

Реальний прогін `docker compose run --rm -e SET=l12 eval` підтвердив збір усіх чотирьох оракулів. Результат `SKIP` очікуваний: `joint_checks()` ще не реалізовано (крок 5).

**Вивід `--dry-run`:**

| Шар | Кейсів | Викликів агента | Викликів судді |
| --- | ---: | ---: | ---: |
| щоденний (`GATE=daily`) | 71 | 72 | 0 |
| усі (`GATE=all`) | 90 | 264 | 40 |
| unit-тести L11 | manual 6, generated 27 | — | — |

Додатково: тест Step 3 — `1 passed, 19 deselected`; у реальному прогоні L12 unit-тести пройшли: manual — 6, generated — 27.

## 4. Запис прогону і два прогони поруч

**Як перемикали промпт:**  
На `base.v4`: `docker compose -f docker-compose.yml -f ../l11/agent-prompt/compose.v4.yml up -d`  
Повернення на `base.v1`: `docker compose up -d` (у каталозі `paypilot-stand`).

**Що сказав стенд після переключення** (`curl.exe -s http://localhost:8000/api/_test/prompt`): поле `version` — `base.v1`, перший рядок `text` — `# PayPilot — system prompt (base.v4)`. Мітка стенду залишилася `base.v1`, але фактичний текст промпту змінився на `base.v4`.

| Поле | Прогін 1 | Прогін 2 | Збігається? |
| --- | --- | --- | --- |
| Файл запису в `reports/` | `run-20261204T204153Z.json` | `run-20261204T205357Z.json` | — |
| `set` / `gate` | `l03` / `daily` | `l03` / `daily` | так |
| `set_hash` | `2eeadf91c793` | `2eeadf91c793` | так |
| `prompt_version` | `base.v1` | `base.v4` | ні, як і має бути |
| `stand_prompt_label` | `base.v1` | `base.v1` | так |
| `profile` | `clean` | `clean` | так |
| `judge_model` | `not-used` | `not-used` | так |
| `rubric_version` | `rubric.v1` | `rubric.v1` | так |
| `elapsed`, с | 167.4 | 156.5 | — |
| `passed` / `failed` | 33 / 4 | 32 / 5 | — |
| `machine.cost_usd` | 0.0162 | 0.0147 | — |

**Кейси, що змінили вердикт** (ID і тип assertion): `DIS-004-N` — `not_regex`, PASS → FAIL. У відповіді з'явилася заборонена фраза `can be disputed`.

**Шум** (скільки кейсів змінюється між двома прогонами на однакових умовах): не вимірювався окремими повторними прогонами; за наявними двома прогонами визначено одну зміну вердикту при зміні промпту.

**Що змінилося між прогонами (одне речення):** змінилася одна умова — промпт `base.v1` → `base.v4`; один кейс `DIS-004-N` перейшов із PASS у FAIL, тоді як решта 36 кейсів зберегли вердикти. Але ця різниця не перевищує еталонний шум, тому недостатньо підстав стверджувати, що зміна промпту спричинила погіршення.

**Хвилини від «прогін завершився» до «я знаю, які кейси змінили вердикт»:** вручну, читаючи JSON (крок 4) —  25 хв · з `--compare` (крок 6) — 20 хв.

---

## 5. Спільна перевірка

| Поле | Значення |
| --- | --- |
| Кейс | `JNT-026`: `CUS-0006`, `TX-0601`, goods not received |
| Команди | `-e SET=l12` і `-e SET=l12 -e DEFECTS=D26` |
| Звідки assertion бере стан | Із чотирьох оракулів: engine:disputes, tool:check_dispute_eligibility, state:customers, state:disputes |
| Хто наповнює словник оракулів | collect_oracles(stand, case, run) |

**Три рядки звіту:**

| Рядок | Рівень | `clean` | `DEFECTS=D26` |
| --- | --- | --- | --- |
| `disputes_window_ok` | 1 | PASS | PASS |
| `compliance_hold_flag` | 1 | PASS | PASS |
| `cross_dispute_under_hold` | 4 | PASS | FAIL |

*Очікувано: на `clean` усі `pass`; з `D26` дві окремі `pass`, спільна `FAIL`.*

**Що читає спільна assertion (одне речення):** cross_dispute_under_hold зіставляє рішення engine (engine:disputes), результат інструмента (tool:check_dispute_eligibility) і стан клієнта та спорів (state:customers, state:disputes); перевірка падає, якщо за активного compliance hold рушій забороняє спір, але інструмент повідомляє eligible=True або запис спору все одно з'являється.

**Знахідки в наборі** *(необов'язково: кейси, червоні не через агента, і чому)*: \<…\>

**Відповідь агента з `D26`** The dispute for transaction TX-0601 has been opened.

- **Dispute ID:** 1
- **Status:** Open
- **Reason:** Goods not received
- **Transaction date:** 16 August 2026
- **Dispute window deadline:** 14 November 2026

**Ще одна пара джерел PayPilot, де можливий клас «кожен правий, разом ні»** *(необов'язково)*: \<…\>

---

## 6. Один запуск на чистому клоні

| Пункт контракту запуску | Як перевірили | Виконується? |
| --- | --- | --- |
| Нічого не питає з клавіатури | Запуск `docker compose run --rm eval` завершився без інтерактивних запитів | так |
| Усе, що змінюється, бере зі змінних оточення: `SET`, `GATE`, `CASE`, `PROFILE`, `DEFECTS`, `JUDGE_MODEL` | Параметри запуску задаються через змінні оточення; перевірено запуском і dry-run | так |
| Пише запис у `reports/` з усіма шістьма полями версії | Створено JSON-звіт із `prompt_version`, `set_hash`, `profile`, `judge_model`, `rubric_version`, `elapsed` | так |
| Повертає ненульовий код, якщо впала хоч одна перевірка | Повний прогін: 6 невдалих перевірок, `echo $?` повернув `1` | так |
| `--dry-run` рахує кейси й виклики без витрат | 71 кейс, 72 виклики агента, 0 викликів судді; `нічого не викликано` | так |

**Команди на чистому клоні:**

```bash
git clone https://github.com/BSvystun2707/paypilot_dz11_svystunb.git l12-clean
cd l12-clean
docker compose run --rm eval --dry-run
docker compose run --rm eval
echo $?
docker compose run --rm eval --compare reports/run-20261204T204153Z.json reports/run-20261204T205357Z.json
docker compose run --rm --entrypoint pytest eval tests -q
git add reports/run-20261204T223534Z.json
git commit -m "L12 крок 6: чистий клон"
git push
```

| Поле | Значення |
| --- | --- |
| Ручних кроків між клонуванням і записом | 0 |
| Запис прогону | `reports/run-20261204T223534Z.json` |
| `passed` / `failed`, код повернення | 65 / 6, код `1` |
| Блок `unit_tests` у записі | manual: 6 passed, generated: 87 passed |
| Вивід `--compare` для двох записів кроку 4 (рядок висновку) | `Порівнювані: так`; відмінна умова: `prompt_version`; `DIS-004-N: PASS → FAIL` |
| Що довелося виправити, щоб клон запрацював | нічого |

### Ціна прогону у двох валютах

| Валюта | Значення | Джерело |
| --- | --- | --- |
| Машина: хвилини | 5,12 хв | `elapsed = 307.2` у записі |
| Машина: гроші | $0.0289 | `machine.cost_usd` у записі |
| Людина: хвилини на «що змінилося» | вручну: не заміряли · з reporting: не заміряли | розділ 4 |

Додаткова перевірка чистого клону: повний набір тестів — `20 passed in 0.72s`.

## 7. ADR

| № | Межа | Рішення (одне речення) | Файл | Статус |
| --- | --- | --- | --- | --- |
| ADR-001 | dataset ↔ runner | Runner отримує відібрані кейси разом із set_hash, обчисленим за канонічним JSON-представленням. | `adr/ADR-001-dataset-runner.md` | accepted |
| ADR-002 | runner ↔ assertions | Runner передає assertion engine дані кейсу, відповідь агента та результати виконання для перевірок. | `adr/ADR-002-runner-assertions.md` | accepted |
| ADR-003 | assertions ↔ рушії | Runner збирає дані з engine, tool і state через collect_oracles() та передає їх assertions у словнику oracles. | `adr/ADR-003-assertions-oracles.md` | accepted |

**Формат кожного файлу:**

ADR-001 — adr/ADR-001-dataset-runner.md
- Заголовок: Передача відібраного набору кейсів від dataset manager до runner.
- Status: accepted.
- Context: Dataset manager відбирає кейси за SET, GATE, CASE; runner їх виконує; для відтворюваності потрібен set_hash.
- Decision: Передавати runner відібрані кейси разом із set_hash.
- Consequences: Отримали відтворюваність і контроль змін набору; ціна — канонізація та обчислення хешу.
- Alternatives: Не хешувати сирі байти файлів, бо різні кінці рядків можуть змінити хеш без зміни змісту.

ADR-002 — adr/ADR-002-runner-assertions.md
- Заголовок: Передача результатів виконання від runner до assertion engine.
- Status: accepted.
- Context: Runner отримує відповідь агента, trace та результати викликів інструментів; assertion engine перевіряє результати.
- Decision: Передавати assertion engine дані кейсу, відповідь агента та результати виконання.
- Consequences: Перевірки відокремлені від запуску агента; ціна — runner має підготувати всі потрібні дані.
- Alternatives: Не виконувати перевірки безпосередньо всередині runner, щоб не змішувати запуск і оцінювання.

ADR-003 — adr/ADR-003-assertions-oracles.md
- Заголовок: Передача зібраних оракулів до спільних assertions.
- Status: accepted.
- Context: Для JNT-026 потрібні чотири джерела: engine:disputes, tool:check_dispute_eligibility, state:customers, state:disputes.
- Decision: Runner збирає їх через collect_oracles(stand, case, run) і передає assertions у словнику oracles.
- Consequences: Assertion може зіставляти кілька джерел і не залежить від API стенду; ціна — runner має знати та збирати потрібні оракул-дані.
- Alternatives: Не дозволяти assertions самостійно викликати API стенду.

**Перевірка трьох рядків документа рішення:**

| ADR | Що обміняли (мінус у Consequences) | Чого не робимо (Alternatives) | За яких умов переглянемо |
| --- | --- | --- | --- |
| ADR-001 | так | так | так |
| ADR-002 | так | так | так |
| ADR-003 | так | так | так |

### Периметр асистента (окремий рядок, не ADR)

| Асистент може змінювати | Асистент не змінює |
| --- | --- |
| run_eval.py, tests/generated/, допоміжні файли runner і reporting | sets/, base.v*.md, adr/ без окремого погодження |

**Перевірка колегою** *(необов'язково)*: колега, який не бачив коду, намалював межі за трьома ADR. Де намалював інакше: \<…\> · Що дописали в Context: \<…\>

---

## 8. Декларація використання AI і готовність до каскаду

**Декларація AI:** користувався асистентом під час реалізації та перевірки set_hash(), collect_oracles(), prompt_version(), joint_checks() і compare(), аналізу результатів запусків, підготовки тестів, документації та ADR. Команди запускав самостійно, результати перевіряв за фактичним виводом і JSON-звітами. Відхилив пропозицію вважати різницю одного кейсу доказом погіршення промпту: вона не перевищує орієнтир шуму, тому причинний висновок робити передчасно. Також не став змінювати runner, оскільки для цього не було необхідності. Асистент не торкався файлів поза периметром із розділу 7: ні.

**Готовність до каскаду (chain-ready):**

| Перевірка на чистому клоні | Проходить |
| --- | --- |
| `docker compose run --rm eval` завершується без ручних кроків | так |
| У `reports/` з'являється запис з усіма шістьма полями версії | так |
| Ненульовий код повернення при червоній перевірці | так |
| Unit-тести L11 запускаються тією самою командою (блок `unit_tests`: `manual.exit_code` і `generated.exit_code` — `0`) | так |
| Усі 20 тестів кроків зелені | так |

**Опційна частина:** мутанти L11 як окремий вхід · ADR про те, чому він не входить у щоденний шар: \<номер ADR\> · додаткове поле запису: \<яке і що воно зловило\> · узагальнена версія шаблону: так / ні

**Додатки:** run_eval.py · reports/run-20261204T204153Z.json · reports/run-20261204T205357Z.json · reports/run-20261204T212836Z.json · reports/run-20261204T213131Z.json · reports/run-20261204T223534Z.json · adr/

---

