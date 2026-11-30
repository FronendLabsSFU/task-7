# Короткая памятка: @media и @container

## Mobile-first

Базовая узкая версия пишется без media query:

```css
.catalog {
  display: grid;
  grid-template-columns: 1fr;
}

@media (min-width: 48rem) {
  .catalog {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
```

Breakpoint выбирается там, где содержимому нужна перестройка, а не по названию
конкретного устройства.

## Media query

`@media` проверяет viewport или другие характеристики среды:

```css
@media (min-width: 70rem) {
  .page-layout {
    grid-template-columns: minmax(0, 3fr) minmax(16rem, 1fr);
  }
}
```

Используйте его для крупной композиции страницы.

## Container query

Сначала создаётся container на родителе:

```css
.card-slot {
  container: card / inline-size;
}
```

Затем стилизуются его потомки:

```css
@container card (min-width: 32rem) {
  .card {
    grid-template-columns: 12rem minmax(0, 1fr);
  }
}
```

Используйте container query, когда один компонент встречается в разных областях
и должен зависеть от реально доступной ширины.

## Не маскируйте переполнение

Плохая страховка:

```css
.page {
  overflow-x: hidden;
}
```

Сначала найдите реальную причину: фиксированную ширину, длинную строку,
`min-width: auto`, слишком широкое изображение или неверный Grid-track.
