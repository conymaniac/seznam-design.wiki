# Přístupnost

Pokud je v css zrušený standardní `outline` rámeček u aktivních prvků (odkazy, buttony, formulářové prvky, ...). Je vhodné pro tyto elementy vytvářet pravidla pro stav `:focus`, často stačí použít stejná pravidla jako pro `:hover`.

## Připravené css třídy

| Css třída   | Popis třídy |
| ----------- | ----------- |
| .szd-blind | Skrytí pomocného obsahu. Je viditelný pro čtečky. |
| .szd-blind-focusable | Focusem zobrazitelný skrytý obsah. |