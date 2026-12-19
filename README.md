# Cat Energy на Windows
## Методичка для ученика · Модуль 2

Ты соберёшь адаптивную главную страницу Cat Energy из заготовки. В конце работы на странице будут шапка с навигацией, первый экран, две карточки программ, список преимуществ, блок «Живой пример» с переключением фото, контакты и подвал.

## 1. Распакуй проект и открой страницу

1. В Проводнике щёлкни правой кнопкой по архиву «Модуль 2. код (1).zip» и выбери **Извлечь всё**. Для работы подойдёт папка `cat-energy` в «Документах».
2. Найди распакованную папку, где рядом лежат `index.html` и четыре папки из схемы ниже. Служебные файлы `__MACOSX` и `.DS_Store` можно пропустить.
3. Открой `index.html` двойным щелчком в Edge или Chrome. Просмотри страницу сверху вниз. Часть блоков выглядит как обычный HTML — их ты оформишь по ходу работы.
4. В VS Code выбери **Файл → Открыть папку** и укажи папку с `index.html`. Если редактора ещё нет, [скачай VS Code для Windows](https://code.visualstudio.com/Download).

```text
cat-energy/
├── index.html          разметка
├── css/style.css       готовый CSS, который читает браузер
├── sass/
│   ├── style.scss      точка входа для сборки SCSS
│   ├── variables.scss, mixins.scss и normalize.scss
│   ├── blocks/         стили частей страницы
│   └── global/         базовые стили и шрифты
├── fonts/              файлы шрифта Oswald
└── img/                изображения и иконки
```

## 2. Настрой сборку стилей

Исходный CSS уже есть в архиве. Чтобы браузер увидел твои изменения в SCSS, собирай его в тот же файл `css/style.css`.

1. Установи LTS-версию [Node.js для Windows](https://nodejs.org/en/download). После установки заново открой VS Code.
2. Выбери **Терминал → Создать терминал**. В PowerShell выполни команды по одной.

```powershell
Get-Location
Test-Path .\index.html
node --version
npm.cmd --version
```

   У второй команды должен быть результат `True`, у двух последних — номера версий. Если видишь `False`, открой в VS Code папку, в которой лежит `index.html`.
3. Выполни первую сборку. Для первого запуска нужен интернет.

```powershell
npx.cmd --yes sass@1 sass/style.scss css/style.css
```

   Предупреждение о том, что `@import` устаревает, допустимо для схемы импортов из архива. При сообщении `Error` исправь указанную строку и повтори команду. Суффикс `.cmd` позволяет запускать npm и npx через командные файлы Windows.
4. Запусти наблюдение за файлами. Оставь этот терминал открытым, пока работаешь.

```powershell
npx.cmd --yes sass@1 --watch sass/style.scss:css/style.css
```

   После правки нажми **Ctrl+S** в редакторе и **Ctrl+R** в браузере. Чтобы остановить наблюдение, нажми **Ctrl+C** в терминале.

## 3. Сделай первую правку

В `sass/blocks/` создай файл `main-nav.scss`. В конец `sass/style.scss` добавь импорт. Для каждого нового файла из следующих заданий поступай так же.

```scss
@import "blocks/main-nav.scss";
```

Добавь в `main-nav.scss` эти правила и проверь результат на узком и широком экране.

```scss
.main-nav__toggle {
  display: none;
}

.main-nav__items {
  list-style: none;
  margin: 0;
  padding: 0;
}

.main-nav__item-link {
  display: block;
  padding: 12px 20px;
  color: $almost-black;
  font: 500 18px/1.3 "Oswald", sans-serif;
  text-decoration: none;
}

.main-nav__item-link--active {
  text-decoration: underline;
  text-underline-offset: 4px;
}

@media (min-width: $tablets) {
  .main-nav__items {
    display: flex;
    flex-wrap: wrap;
  }
}

@media (min-width: $desktops) {
  .main-nav--index {
    position: relative;
  }

  .main-nav--index .main-nav__item-link {
    color: $white;
  }
}
```

На телефоне пункты идут столбцом, с 768 px — в строку при достаточном месте. Логотип уже меняется через `<picture>`. Проверь, какой файл браузер выбирает при 375, 768 и 1300 px. Пункты меню оставь видимыми на всех ширинах. В архиве отсутствуют страницы `catalog.html` и `form.html`, поэтому эти переходы выходят за рамки задания.

## 4. Оформи первый экран и программы

**Первый экран.** Создай `intro.scss` и подключи его через `sass/style.scss`.

- Для `.intro__container` задай `display: grid`, `gap: 16px` и вертикальные отступы. На телефоне заголовок, изображение и ссылка идут сверху вниз. Для `.intro__title` используй Oswald, размер 36 px и межстрочный интервал 1.1.
- В `<picture>` внутри `.intro` добавь источники перед существующим `<img>`. Браузер берёт первый подходящий источник, поэтому вариант для 1300 px идёт первым.

```html
<source media="(min-width: 1300px)"
        srcset="img/index-can-desktop@1x.png 1x, img/index-can-desktop@2x.png 2x">
<source media="(min-width: 768px)"
        srcset="img/index-can-tablet@1x.jpg 1x, img/index-can-tablet@2x.jpg 2x">
```

- При ширине от 1300 px задай `.intro__container` свойства `position: relative` и `grid-template-columns: 1fr 1fr`, чтобы содержимое было над фоном шапки. Помести текст и ссылку в первую колонку, а `.intro__container > picture` — во вторую. Для картинки можно задать `grid-column: 2; grid-row: 1 / span 2`.
- Сделай `.intro__link` зелёной кнопкой-ссылкой. Используй `display: inline-block`, фон `$green`, белый текст и отступы. Проверь, что ссылка выделяется при переходе клавишей Tab.

**Программы.** Создай и подключи `programs.scss`.

- Для `.programs__layout` задай сетку с промежутком 20 px. По умолчанию будет одна колонка. При ширине от `$desktops` добавь `grid-template-columns: repeat(2, minmax(0, 1fr))`.
- Для `.programs__item` задай фон `$grey95` и внутренний отступ 24 px. Добавь разные иконки к заголовкам карточек. Файлы `icon-cat-slim.svg` и `icon-cat-pro.svg` лежат в `img`. Для фонового изображения в SCSS используй путь вида `url("../img/icon-cat-slim.svg")`. Этот путь браузер разрешает от итогового `css/style.css`.
- Проверь обе карточки. На телефоне они идут друг за другом, на широком экране стоят рядом.

## 5. Оформи блок «Как это работает»

Создай и подключи `features.scss`.

- Убери маркеры и стандартный внутренний отступ у `.features__list`. Задай сетку с промежутками 20 px. На телефоне оставь одну колонку, с 768 px сделай две, с 1300 px — четыре.
- Добавь фоновую иконку для каждого пункта. Используй соответствия ниже. Задай `background-repeat: no-repeat`, размер фона примерно 50 px и левый внутренний отступ не меньше 65 px, чтобы текст не перекрывал иконку.

| Класс пункта | Файл из папки img |
| --- | --- |
| `.features__item--health` | `advantage-leaf@1x.png` |
| `.features__item--form` | `advantage-powder@1x.png` |
| `.features__item--food` | `advantage-dining@1x.png` |
| `.features__item--profit` | `advantage-clock@1x.png` |

## 6. Настрой переключение «Было / Стало»

Создай и подключи `story.scss`. Для `.story` задай светло-серый фон и вертикальные отступы. Для `.story__stats-items` используй Flexbox с промежутком и переносом. С 1300 px можно собрать `.story__layout` в две колонки, поместив заголовок и текст слева, фотографии справа.

В `index.html` добавь атрибут `checked` к радиокнопке с `id="story-input-before"`. Сохрани одинаковый `name` у обеих кнопок. В заготовке между подписями есть декоративная шкала с отдельной кнопкой. Для переключения двумя радиокнопками удали из разметки весь элемент `div.toggle__range` вместе с его содержимым. Оставь обе подписи `label` и их атрибуты `for`.

Добавь следующие правила. Радиокнопки останутся доступны с клавиатуры, а видимая подпись покажет фокус.

```scss
.toggle__input {
  @include visually-hidden;
}

.toggle__item {
  display: none;
}

.toggle__input--before:checked ~ .toggle__items .toggle__item--before,
.toggle__input--after:checked ~ .toggle__items .toggle__item--after {
  display: block;
}

.toggle__control {
  display: flex;
  justify-content: center;
  gap: 16px;
}

.toggle__label {
  padding: 8px;
  cursor: pointer;
}

.toggle__input--before:checked ~ .toggle__control .toggle__label--before,
.toggle__input--after:checked ~ .toggle__control .toggle__label--after {
  font-weight: bold;
  text-decoration: underline;
}

.toggle__input--before:focus-visible ~ .toggle__control .toggle__label--before,
.toggle__input--after:focus-visible ~ .toggle__control .toggle__label--after {
  outline: 2px solid $green;
  outline-offset: 2px;
}
```

Обнови страницу. Сначала видно фото «До». Щёлкни «Стало», затем «Было». Проверь с клавиатуры: доберись до переключателя клавишей Tab и меняй вариант стрелками.

## 7. Доделай контакты и подвал

1. Создай и подключи `contacts.scss`. Для `.contacts__info` добавь вертикальные отступы и светлый фон. Для `.contacts__map-img` задай `display: block` и `width: 100%`. Если адрес и приглашение удобнее читать перед картой, перенеси в HTML весь `.contacts__info` перед `<picture>` внутри `.contacts__map-wrapper`.
2. В `<picture>` карты добавь два `<source>` по примеру первого экрана. Используй `bg-map-desktop@1x.png` и `bg-map-desktop@2x.png` от 1300 px, `bg-map-tablet@1x.png` и `bg-map-tablet@2x.png` от 768 px. Мобильное изображение остаётся в `<img>`. Для этого задания достаточно статичной карты. Удали строку подключения Google Maps в конце `index.html`, чтобы страница с картой открывалась локально без запроса к сервису.
3. В существующем `sass/blocks/page-footer.scss` оформи `.social` как список без маркеров с `display: flex`, `justify-content: center` и промежутком между ссылками. У каждой иконки в соцсетях добавь `alt=""`: имя ссылки уже есть в скрытом текстовом элементе `.visually-hidden`. Проверь, что фокус клавиатуры виден на каждой ссылке.

## 8. Проверь и сдай работу

Открой страницу в Edge или Chrome, нажми **F12**, затем **Ctrl+Shift+M**. В панели адаптивного режима по очереди установи ширину 320, 375, 767, 768, 1299 и 1300 px. При необходимости переключи режим устройства на адаптивный.

- [ ] При каждой ширине видно всё содержимое, горизонтальной прокрутки нет.
- [ ] Логотип, банка и карта меняются на нужные варианты. Все изображения загружаются.
- [ ] Две программы и четыре преимущества перестраиваются по заданию.
- [ ] «Было / Стало» работает мышью и клавиатурой, одновременно видно одно фото.
- [ ] На странице читаются адрес и подписи. При обходе ссылок клавишей Tab виден фокус.
- [ ] Финальная версия `css/style.css` собрана после последних правок. Страница открывается из распакованной папки двойным щелчком по `index.html`.

Если стили не поменялись, проверь сообщения Sass, имя импортированного файла и путь `css/style.css` в `index.html`. Если пропала картинка, проверь имя и расширение файла. В HTML путь обычно начинается с `img/`, а из CSS — с `../img/`.

Упакуй `index.html`, `css`, `sass`, `fonts` и `img` в ZIP и приложи три снимка страницы при ширине 375, 768 и 1300 px. Для снимков в Windows можно использовать **Win+Shift+S**. Перед сдачей извлеки свой ZIP в другую папку и ещё раз открой `index.html`.

