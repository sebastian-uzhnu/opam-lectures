---
sidebar_label: Перевірка введення
sidebar_position: 1
---

# Введення й перевірка даних у віконній програмі

*Розділ 6. Графічний інтерфейс користувача (Windows Forms) · 2 години лекції*

У консолі некоректне введення ми обробляли циклом: просили ввести число, при
помилці просили ще раз. У віконній програмі так зробити не можна. Якщо програма
крутитиметься в циклі, чекаючи правильного значення, вікно перестане реагувати
на все інше.

Віконна програма перевіряє введене, показує, що саме не так, і дає користувачеві
це виправити. Аварійно завершуватися через погане введення вона не повинна.

## Зчитування й перетворення

Властивість `Text` будь-якого поля містить рядок. Число з нього отримують так
само, як із `Console.ReadLine()`:

```csharp
// ❌ впаде, якщо поле порожнє або там букви
int year = int.Parse(textBoxYear.Text);

// ✅ безпечно
if (!int.TryParse(textBoxYear.Text, out int year))
{
    // показати помилку
    return;
}
```

:::danger[Неперехоплений виняток у вікні]
Якщо `int.Parse` викине виняток в обробнику кнопки, користувач побачить вікно
«Unhandled exception has occurred in your application». Після натискання «Quit»
програма закриється разом з усіма незбереженими даними. Тому для введення
користувача у віконній програмі `Parse` не використовують.
:::

## Що перевіряти

| Перевірка | Приклад умови | Повідомлення |
|---|---|---|
| Поле не порожнє | `string.IsNullOrWhiteSpace(t)` | «Введіть назву книги» |
| Значення є числом | `int.TryParse(t, out n)` | «Рік має бути цілим числом» |
| Число в діапазоні | `n >= 1450 && n <= DateTime.Now.Year` | «Рік від 1450 до 2026» |
| Формат | `t.Length == 13 && t.All(char.IsDigit)` | «ISBN — 13 цифр» |
| Поля узгоджені між собою | `dateTo >= dateFrom` | «Кінцева дата раніше за початкову» |

Повідомлення має пояснювати, що саме не так і як правильно. «Помилка введення»
нічого не пояснює, а «Рік має бути від 1450 до 2026» пояснює.

## Як показати помилку

### Вікно повідомлення

```csharp
MessageBox.Show("Рік має бути від 1450 до 2026.", "Помилка введення",
    MessageBoxButtons.OK, MessageBoxIcon.Warning);
textBoxYear.Focus();          // повернути курсор у хибне поле
textBoxYear.SelectAll();      // виділити текст, щоб одразу набрати новий
```

Це просто й помітно, але якщо помилок кілька, вікно вискакуватиме на кожну.

### `ErrorProvider`

Компонент `ErrorProvider` (у Toolbox, розділ Components) показує червоний значок
поруч із полем, а при наведенні мишею з'являється текст помилки.

```csharp
errorProvider1.SetError(textBoxYear, "Рік має бути від 1450 до 2026");  // показати
errorProvider1.SetError(textBoxYear, "");                                // прибрати
```

Так користувач бачить усі проблемні поля одночасно й виправляє їх у зручному
для себе порядку.

### Підказка на формі

Можна вивести червоний напис під полем або вказати в `PlaceholderText` приклад
формату («напр. 9786171234567»). Такий спосіб найменше відволікає.

## Перевірка під час натискання кнопки

Найнадійніше зібрати всі перевірки в одну функцію і викликати її перед дією:

```csharp
private bool ValidateInput()
{
    bool ok = true;
    errorProvider1.Clear();

    if (string.IsNullOrWhiteSpace(textBoxTitle.Text))
    {
        errorProvider1.SetError(textBoxTitle, "Введіть назву");
        ok = false;
    }

    if (!int.TryParse(textBoxYear.Text, out int year) ||
        year < 1450 || year > DateTime.Now.Year)
    {
        errorProvider1.SetError(textBoxYear, $"Рік від 1450 до {DateTime.Now.Year}");
        ok = false;
    }

    return ok;
}

private void buttonAdd_Click(object sender, EventArgs e)
{
    if (!ValidateInput())
    {
        return;
    }

    books.Add((textBoxTitle.Text.Trim(), int.Parse(textBoxYear.Text)));
    RefreshList();
    ClearInputs();
}
```

Тут `int.Parse` в обробнику безпечний, бо `ValidateInput` уже перевірила,
що рядок є числом.

## Подія `Validating`

У кожного елемента є подія `Validating`, яка спрацьовує, коли фокус залишає поле.
Тут зручно перевіряти значення одразу після введення.

```csharp
private void textBoxYear_Validating(object sender, CancelEventArgs e)
{
    if (!int.TryParse(textBoxYear.Text, out int year) || year < 1450)
    {
        errorProvider1.SetError(textBoxYear, "Рік — ціле число від 1450");
    }
    else
    {
        errorProvider1.SetError(textBoxYear, "");
    }
}
```

:::warning[Обережно з `e.Cancel = true`]
Якщо в `Validating` встановити `e.Cancel = true`, фокус не вийде з поля, доки
значення не стане коректним. Користувач не зможе навіть натиснути «Скасувати»
чи закрити вікно. У навчальних програмах краще лише показувати помилку через
`ErrorProvider`, а остаточно перевіряти при натисканні кнопки.
:::

## Блокування кнопки

Можна не давати натиснути кнопку, доки дані некоректні:

```csharp
private void Inputs_TextChanged(object sender, EventArgs e)
{
    buttonAdd.Enabled =
        !string.IsNullOrWhiteSpace(textBoxTitle.Text) &&
        int.TryParse(textBoxYear.Text, out int y) && y >= 1450;
}
```

Цей обробник підписують на `TextChanged` обох полів, і кнопка стає доступною,
щойно все заповнено правильно.

Але сіра кнопка без пояснень збиває з пантелику, бо незрозуміло, чому вона
не натискається. Тому блокування варто поєднувати з `ErrorProvider` або
підказкою, що саме треба виправити.

## Обмеження на рівні елемента

Багатьох помилок можна уникнути, якщо вибрати відповідний елемент:

| Замість | Використайте |
|---|---|
| `TextBox` для числа | `NumericUpDown` з `Minimum` / `Maximum` |
| `TextBox` для дати | `DateTimePicker` |
| `TextBox` для вибору з переліку | `ComboBox` з `DropDownStyle = DropDownList` |
| `TextBox` без обмеження довжини | `TextBox` з `MaxLength` |

У звичайному полі можна відкидати недопустимі символи ще під час набору:

```csharp
private void textBoxIsbn_KeyPress(object sender, KeyPressEventArgs e)
{
    if (!char.IsDigit(e.KeyChar) && !char.IsControl(e.KeyChar))
    {
        e.Handled = true;      // символ не потрапить у поле
    }
}
```

`char.IsControl` пропускає Backspace, інакше користувач не зміг би стирати.
Вставку з буфера обміну (`Ctrl+V`) `KeyPress` не перехоплює, тож остаточна
перевірка перед дією все одно потрібна.

## Виведення результату й очищення

```csharp
private void ClearInputs()
{
    textBoxTitle.Clear();
    textBoxYear.Clear();
    errorProvider1.Clear();
    textBoxTitle.Focus();       // курсор у перше поле — можна вводити наступний запис
}
```

Після успішного додавання оновіть список, таблицю чи лічильник, очистіть поля
й поверніть фокус у перше поле. Підтвердження зручно показати в рядку стану,
без окремого вікна.

## Помилки з файлами

Навіть після всіх перевірок щось може піти не так: файл зайнятий, диск
переповнений. Операції з файлами обгортають у `try` / `catch` (тема 19):

```csharp
try
{
    Storage.SaveToFile(path, books);
    toolStripStatusLabel.Text = "Збережено";
}
catch (IOException ex)
{
    MessageBox.Show($"Не вдалося зберегти: {ex.Message}", "Помилка",
        MessageBoxButtons.OK, MessageBoxIcon.Error);
}
```

Віконна програма вважається надійною, якщо ні введення користувача, ні проблема
з файлом не призводять до її аварійного завершення.

## Висновок

- `Text` будь-якого поля містить рядок; перетворюйте його через `TryParse`, а не `Parse`.
- Перевіряйте, чи поле не порожнє, формат, діапазон і узгодженість полів.
- Повідомлення має пояснювати, що не так і як правильно.
- Помилки показують через `MessageBox`, `ErrorProvider` або підказку на формі;
  `ErrorProvider` показує всі помилки одночасно.
- Перевірки зручно зібрати у функцію `ValidateInput()` і викликати її перед дією.
- `Validating` спрацьовує при виході з поля; з `e.Cancel = true` будьте обережні.
- `NumericUpDown`, `DateTimePicker` і `ComboBox` не дають ввести некоректне значення.
- Операції з файлами обгортають у `try` / `catch`.
