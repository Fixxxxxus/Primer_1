# Пошаговая настройка репозитория Primer_1 и GitHub Pages

Репозиторий **Primer_1** уже создан на GitHub. Делай по шагам.

---

## Шаг 1. Подключи папку проекта к новому репозиторию

Открой терминал и выполни:

```bash
cd /Users/bagdangalimullin/Desktop/Modul_Houses
```

Потом — **один из двух вариантов.**

### Вариант А: в папке ещё нет git (первый раз)

```bash
git init
git remote add origin https://github.com/ТВОЙ_ЛОГИН/Primer_1.git
```

Замени **ТВОЙ_ЛОГИН** на свой логин GitHub (например `bagdangalimullin`).

### Вариант Б: git уже был (старый репозиторий)

```bash
git remote set-url origin https://github.com/ТВОЙ_ЛОГИН/Primer_1.git
```

Снова подставь свой логин вместо **ТВОЙ_ЛОГИН**.

Проверь, что привязалось:

```bash
git remote -v
```

Должно быть: `origin` → `https://github.com/.../Primer_1.git`.

---

## Шаг 2. Добавь файлы и сделай первый коммит

```bash
git add .
git status
```

Убедись, что в списке нет лишнего (например `node_modules` не должен быть — он обычно в `.gitignore`).

```bash
git commit -m "Initial commit: landing Module Houses"
```

Если уже есть коммиты и хочешь просто отправить в новый репо:

```bash
git push -u origin main
```

Если твоя ветка называется `master`:

```bash
git push -u origin master
```

Если Git попросит логин/пароль — пароль должен быть **Personal Access Token** (GitHub → Settings → Developer settings → Personal access tokens).

---

## Шаг 3. Собери проект и задеплой на GitHub Pages

В той же папке:

```bash
npm install
npm run deploy
```

При запросе пароля снова подставь **токен**, не обычный пароль.

Эта команда:
- собирает сайт в папку `dist/`;
- создаёт ветку **gh-pages** и пушит в неё **только** содержимое `dist/` (никаких `src/`, `node_modules/`).

---

## Шаг 4. Включи GitHub Pages в настройках репо

1. Открой на GitHub репозиторий **Primer_1**.
2. **Settings** → слева **Pages**.
3. В блоке **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** выбери **gh-pages**, папка **/ (root)**
4. Нажми **Save**.

Подожди 1–2 минуты.

---

## Шаг 5. Открой сайт

Адрес (подставь свой логин):

**https://ТВОЙ_ЛОГИН.github.io/Primer_1/**

Обязательно со **слэшем в конце**.

---

## Если что-то пошло не так

- **404:** подожди 2–3 минуты; проверь, что в Settings → Pages выбран branch **gh-pages**, folder **/(root)**.
- **Пустая страница / не грузятся стили:** открой сайт именно по ссылке со слэшем в конце: `.../Primer_1/`.
- **Ошибка при push:** проверь, что используешь токен, а не пароль от аккаунта.

Готово. Дальше можно править код, потом снова запускать `npm run deploy` — сайт обновится.
