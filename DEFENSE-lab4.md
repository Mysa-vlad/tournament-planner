> Розділ «Своїми словами» написав я сам. Решту тексту готував AI-асистент (Claude) — історія промптів і аудитів у [`ai/`](ai/README.md).

# DEFENSE — Завдання 4: CI/CD і розгортання

**PR:** [Mysa-vlad/tournament-planner#4](https://github.com/Mysa-vlad/tournament-planner/pull/4) ·
Spec: [spec-lab4.md](spec-lab4.md) · Стейдж: [tournament-planner-staging.onrender.com/version](https://tournament-planner-staging.onrender.com/version)

**1. Що я просив у AI.** Налаштувати дві речі:

- **CI** — автоматичні перевірки на GitHub. Поки вони не зелені, змерджити PR у `main` не можна.
- **CD** — після merge код сам викладається на публічний сервер (стейдж), а `/version`
  показує, яка саме версія там працює.

Плюс оновлення бази без простою і доказ, що CI справді ловить порушення. Хостинг і захист
гілки обирав я. Промпт і мої відповіді: [`ai/07-lab4-prompt.md`](ai/07-lab4-prompt.md).

**2. Доказ, що CI справді падає.** Я навмисно зламав код трьома способами в обхід локальних
перевірок (`--no-verify`) і відкрив PR:

| #   | Що зламано                                      | Яка перевірка почервоніла | PR / прогін                                                                                                                                    |
| --- | ----------------------------------------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | неформатований файл `src/shared/ids.ts`         | `quality`                 | [#5](https://github.com/Mysa-vlad/tournament-planner/pull/5) · [run](https://github.com/Mysa-vlad/tournament-planner/actions/runs/43592596162) |
| 2   | перемога = 2 очки замість 3                     | `test`, `test-postgres`   | [#6](https://github.com/Mysa-vlad/tournament-planner/pull/6) · [run](https://github.com/Mysa-vlad/tournament-planner/actions/runs/43592643982) |
| 3   | текст коміту `updated readme` (не за правилами) | `commits`                 | [#7](https://github.com/Mysa-vlad/tournament-planner/pull/7) · [run](https://github.com/Mysa-vlad/tournament-planner/actions/runs/43592698740) |

На кожному такому PR GitHub пише «Some checks were not successful», і кнопка merge заблокована.
Цікава знахідка: на #6 E2E-тест лишився зеленим, бо він рахує кількість матчів, а не очки.
Очки ловлять unit- та інтеграційні тести. Докази: [`docs/evidence/15`](docs/evidence/15-ci-blocks-dirty-prs.md).

**3. Головні рішення.**

- GitHub Actions (перевірки) + Render (сервер у Docker) + Neon (база PostgreSQL у хмарі).
  Сервер оновлюється лише **після** зелених перевірок і оновлення бази. Автодеплой Render
  я не вмикав, бо він викладає код ще до оновлення бази і навіть коли CI червоний
  ([`adr/0007`](adr/0007-ci-cd-github-actions-render-neon.md)).
- **Оновлення бази без простою.** Зміни бази йдуть окремими кроками: спершу структура,
  потім дані, потім індекси. Нова версія коду отримує запити лише тоді, коли `/health/ready`
  каже «готово». Стара версія тим часом продовжує працювати
  ([`adr/0008`](adr/0008-zero-downtime-migrations.md)).
- **Чесне обмеження.** Повністю без простою Render уміє лише на платному тарифі. Все, що
  від мене залежить, зроблено, але на безкоштовному тарифі при перемиканні може бути коротка пауза.
- Тимчасовий дозвіл адміністратору мерджити без CI був потрібен лише для PR #1–#3, бо вони
  з'явилися ще до CI. Після їх merge я цей дозвіл прибрав. Тепер у `main` без 5 зелених
  перевірок не потрапить ніхто, навіть я.

**4. Як я це перевірив.**

- CI на PR #4: 5 з 5 перевірок зелені, зокрема тести на справжньому PostgreSQL 16 і збірка
  Docker-образу ([run](https://github.com/Mysa-vlad/tournament-planner/actions/runs/43592116718)).
- Захист `main`: лише через PR, 5 обов'язкових перевірок, без force-push.
- Перший деплой ([прогін #1](https://github.com/Mysa-vlad/tournament-planner/actions/runs/44299727039))
  оновив базу і виклав код, але **впав на останньому кроці**: `/version` показував
  `"unknown"` замість номера коміту. Причина: у Dockerfile стояла заглушка `GIT_SHA=unknown`,
  яка перекривала справжнє значення від Render. Виправив у PR
  [#8](https://github.com/Mysa-vlad/tournament-planner/pull/8) і додав тест, щоб це не повторилось.
  [Прогін #2](https://github.com/Mysa-vlad/tournament-planner/actions/runs/44301921882) зелений,
  і `/version` показує правильний коміт ([`docs/evidence/16`](docs/evidence/16-cd-staging-deploy.md)).
- Локально: `npm run db:migrate -- schema` (і так само `data`, `indexes`), `npm run db:seed`, `npm run check`.

## Своїми словами (написав я)

**CI.** CI — це перевірки на GitHub.

**Доказ, що CI блокує поганий код.** Навмисно трохи зламав код і зробив неправильний текст
коміту. Тоді CI не дав змерджити.

**CD.** CD сам автоматично розгортає код програми після успішного мерджу.

**Навіщо `/version`.** Ця сторінка показує номер коміту, який зараз працює.
