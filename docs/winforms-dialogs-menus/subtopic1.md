---
sidebar_label: Вікна, діалоги й меню
sidebar_position: 1
---

# Вікна, діалоги та меню

*Розділ 6. Графічний інтерфейс користувача (Windows Forms) · 2 години лекції*

Калькулятору вистачає однієї форми. Застосунку обліку вже потрібно більше:
окреме вікно для редагування запису, вибір файлу для збереження, підтвердження
перед видаленням, меню з командами. На лекції розберемо, як побудувати програму
з кількох вікон.

## Кілька форм в одному застосунку

Нову форму додають командою **Project → Add Form (Windows Forms)**, наприклад
з іменем `EditForm`. З'являться файли `EditForm.cs` і `EditForm.Designer.cs`,
така сама пара, як у `Form1`.

Форма - це клас. Щоб показати вікно, створюють об'єкт цього класу й викликають
один із двох методів.

### Модальне вікно: `ShowDialog`

```csharp
EditForm form = new EditForm();
form.ShowDialog();
// цей рядок виконається лише після закриття EditForm
```

Модальне вікно блокує вікно-власника: поки його не закрито, головна форма
не реагує на клацання. Код теж зупиняється на `ShowDialog()` і йде далі лише
після закриття вікна.

Модальними роблять вікна, від яких чекають відповіді: редагування запису,
налаштування.

### Немодальне вікно: `Show`

```csharp
HelpForm help = new HelpForm();
help.Show();
// цей рядок виконається одразу
```

Немодальне вікно працює паралельно з головним, і між ними можна перемикатися.
Код після `Show()` виконується відразу. Так показують довідку або панель
статистики, яка оновлюється.

| | `ShowDialog()` | `Show()` |
|---|---|---|
| Головне вікно доступне | ні | так |
| Код чекає закриття | так | ні |
| Повертає результат | `DialogResult` | нічого |
| Типове застосування | діалог з відповіддю | допоміжне вікно |

## Передавання даних між формами

### З головної форми в діалог

Дані передають через конструктор форми:

```csharp
public partial class EditForm : Form
{
    public EditForm(string title, int year)
    {
        InitializeComponent();
        textBoxTitle.Text = title;
        numericYear.Value = year;
    }
}
```

```csharp
// у головній формі
EditForm form = new EditForm(books[i].Title, books[i].Year);
```

### З діалогу назад

Результат повертають через властивості форми й `DialogResult`:

```csharp
public partial class EditForm : Form
{
    public string ResultTitle { get; private set; } = "";
    public int ResultYear { get; private set; }

    // ...конструктор

    private void buttonOk_Click(object sender, EventArgs e)
    {
        if (string.IsNullOrWhiteSpace(textBoxTitle.Text))
        {
            MessageBox.Show("Введіть назву.");
            return;                         // вікно лишається відкритим
        }

        ResultTitle = textBoxTitle.Text.Trim();
        ResultYear = (int)numericYear.Value;
        DialogResult = DialogResult.OK;     // закриває вікно з результатом OK
    }
}
```

Коли модальній формі присвоюють `DialogResult`, вона закривається, а це значення
повертає `ShowDialog()`.

```csharp
// у головній формі
private void buttonEdit_Click(object sender, EventArgs e)
{
    int i = listBoxBooks.SelectedIndex;
    if (i < 0) return;

    using EditForm form = new EditForm(books[i].Title, books[i].Year);

    if (form.ShowDialog() == DialogResult.OK)
    {
        books[i] = books[i] with { Title = form.ResultTitle, Year = form.ResultYear };
        RefreshList();
    }
}
```

Якщо користувач натиснув «Скасувати» або ✕, результатом буде `DialogResult.Cancel`,
і зміни не застосовуються.

Кнопці «Скасувати» можна взагалі не писати обробник. Задайте їй у властивостях
`DialogResult = Cancel`, а формі `CancelButton = buttonCancel`, і натискання
кнопки або Esc закриє вікно з результатом `Cancel`.

`using` перед `EditForm` потрібен тому, що модальна форма після `ShowDialog`
сама не знищується, а `using` звільняє її ресурси.

## Вікно повідомлення `MessageBox`

```csharp
DialogResult r = MessageBox.Show(
    "Видалити запис «Кобзар»?",     // текст
    "Підтвердження",                // заголовок
    MessageBoxButtons.YesNo,        // кнопки
    MessageBoxIcon.Question);       // піктограма

if (r == DialogResult.Yes)
{
    // видалити
}
```

| `MessageBoxButtons` | Кнопки |
|---|---|
| `OK` | ОК |
| `OKCancel` | ОК, Скасувати |
| `YesNo` | Так, Ні |
| `YesNoCancel` | Так, Ні, Скасувати |
| `RetryCancel` | Повторити, Скасувати |

| `MessageBoxIcon` | Коли вживати |
|---|---|
| `Information` | повідомлення про успіх |
| `Question` | питання з вибором |
| `Warning` | помилка введення, ризикована дія |
| `Error` | дію не вдалося виконати |

## Стандартні діалоги

Для типових задач у Windows є готові вікна. Їх беруть з Toolbox (розділ Dialogs)
або створюють у коді.

| Діалог | Для чого | Результат |
|---|---|---|
| `OpenFileDialog` | вибрати файл для відкриття | `FileName` |
| `SaveFileDialog` | вибрати, куди зберегти | `FileName` |
| `FolderBrowserDialog` | вибрати каталог | `SelectedPath` |
| `ColorDialog` | вибрати колір | `Color` |
| `FontDialog` | вибрати шрифт | `Font` |

```csharp
private void menuOpen_Click(object sender, EventArgs e)
{
    using OpenFileDialog dialog = new OpenFileDialog();
    dialog.Title = "Відкрити файл даних";
    dialog.Filter = "Файли CSV (*.csv)|*.csv|Усі файли (*.*)|*.*";

    if (dialog.ShowDialog() == DialogResult.OK)
    {
        LoadFromFile(dialog.FileName);
    }
}
```

`Filter` складається з пар «опис|маска», розділених `|`. Перша пара вибрана
за замовчуванням.

`OpenFileDialog` сам файл не відкриває, а `SaveFileDialog` нічого не зберігає.
Вони лише повертають шлях, який вибрав користувач, а читає й записує файл ваш
код з теми 18.

## Меню, панель інструментів, рядок стану

### Головне меню: `MenuStrip`

Перетягніть `MenuStrip` на форму, і пункти можна набирати прямо в конструкторі:
«Файл» → «Відкрити», «Зберегти», «Вихід». Кожен пункт є об'єктом
`ToolStripMenuItem` з подією `Click`.

У властивості `ShortcutKeys` пункту задають комбінацію клавіш (`Ctrl+S`). Символ
`&` у тексті підкреслює літеру для Alt: `&Файл` відкривається через Alt+Ф.
`Enabled = false` робить пункт сірим, коли дія зараз неможлива. Роздільник між
групами пунктів додають, вписавши `-` як текст пункту.

### Контекстне меню: `ContextMenuStrip`

Це меню з'являється по правій кнопці миші. Створіть його й призначте
у властивість `ContextMenuStrip` потрібного елемента, наприклад списку
з пунктами «Редагувати» і «Видалити».

### Панель інструментів: `ToolStrip`

Ряд кнопок-піктограм під меню для дій, які виконують найчастіше. Кнопка панелі
зазвичай викликає той самий обробник, що й пункт меню:

```csharp
toolButtonSave.Click += menuSave_Click;
```

### Рядок стану: `StatusStrip`

Смуга внизу вікна. Усередину кладуть `ToolStripStatusLabel` для коротких
повідомлень:

```csharp
statusLabel.Text = $"Записів: {books.Count} · збережено о {DateTime.Now:HH:mm}";
```

Тут зручно показувати підтвердження на зразок «Збережено», щоб не відкривати
для цього окреме вікно.

## Застосунок з кількох вікон

Типова структура навчального застосунку обліку:

```text
MainForm (головне вікно)
 ├── MenuStrip: Файл (Відкрити, Зберегти, Вихід) · Запис (Додати, Редагувати, Видалити) · Довідка
 ├── ToolStrip: ті самі дії піктограмами
 ├── список або таблиця записів
 ├── StatusStrip: кількість записів, стан збереження
 │
 ├── EditForm (модальне)     додавання й редагування одного запису
 ├── StatsForm (модальне)    підсумки й статистика
 └── AboutForm (модальне)    про програму
```

Дані зберігаються в одному місці: у списку, який належить головній формі, або
в окремому статичному класі. Діалог отримує копію запису й повертає результат,
а сам список не змінює.

Для однієї дії пишуть один обробник і прив'язують до нього пункт меню, кнопку
панелі й пункт контекстного меню.

Перед небезпечними діями питають підтвердження (`MessageBox` з `YesNo`),
а закриття з незбереженими змінами перехоплюють у `FormClosing`.

## Висновок

- Додаткове вікно - це новий клас форми; його показують через `ShowDialog()`
  (модально) або `Show()` (немодально).
- Дані в діалог передають через конструктор, назад через властивості
  й `DialogResult`.
- `MessageBox.Show` показує повідомлення й повертає, яку кнопку натиснули.
- Стандартні діалоги (`OpenFileDialog`, `SaveFileDialog`, `ColorDialog`, `FontDialog`)
  лише дають вибрати файл, колір чи шрифт; читання й запис робить ваш код.
- `MenuStrip`, `ContextMenuStrip`, `ToolStrip` і `StatusStrip` - це меню,
  контекстне меню, панель інструментів і рядок стану.
