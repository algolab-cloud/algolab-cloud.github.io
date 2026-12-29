# Spreadsheet

Gridi ya seli za kuandika, kunakili, kubandika, kujaza na kutendua, kama kwenye lahajedwali.

```elixir
defmodule MyAppWeb.SpreadsheetBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  def mount(socket), do: {:ok, assign(socket, tick: 0, table: TableQuery.new(), goods: goods())}

  def handle_event("edit", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.edit(&1, params, fn _id, column, text -> check(column, text) end)
       )}

  def handle_event("undo", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.undo(&1, params, fn _id, column, text -> check(column, text) end)
       )}

  def handle_event("discard", _params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.discard/1)}

  def handle_event("save", _params, socket) do
    changes = TableQuery.changes(socket.assigns.table)

    goods =
      for item <- socket.assigns.goods do
        # only the columns that `check/2` lets through can be here
        for {column, value} <- Map.get(changes, to_string(item.id), %{}), into: item do
          {String.to_existing_atom(column), value}
        end
      end

    {:noreply, socket |> assign(goods: goods) |> update(:table, &TableQuery.discard/1)}
  end

  defp check("name", text), do: {:ok, String.trim(text)}

  defp check(column, "") when column in ~w(stock price), do: {:ok, nil}

  defp check(column, text) when column in ~w(stock price) do
    case text |> String.replace([",", " "], "") |> Integer.parse() do
      {number, ""} when number >= 0 -> {:ok, number}
      {_number, ""} -> {:error, "Not below zero."}
      _ -> {:error, "Write a whole number."}
    end
  end

  defp check("shelf", shelf) when shelf in ~w(A B C), do: {:ok, shelf}
  defp check("shelf", _shelf), do: {:error, "The shelf is A, B or C."}
  defp check("sold", text) when text in ~w(true false), do: {:ok, text == "true"}
  defp check(_column, _text), do: {:error, "This cannot be changed."}

  defp goods do
    [
      %{
        id: 1,
        name: "Rice, 5 kg",
        stock: 42,
        price: 18_000,
        shelf: "A",
        sold: true
      },
      %{
        id: 2,
        name: "Beans, 1 kg",
        stock: 8,
        price: 3_500,
        shelf: "A",
        sold: true
      },
      %{
        id: 3,
        name: "Cooking oil, 3 l",
        stock: 0,
        price: 16_500,
        shelf: "B",
        sold: false
      },
      %{
        id: 4,
        name: "Tea, 250 g",
        stock: 65,
        price: 4_200,
        shelf: "C",
        sold: true
      },
      %{
        id: 5,
        name: "Sugar, 1 kg",
        stock: 20,
        price: 2_900,
        shelf: "C",
        sold: true
      }
    ]
  end

  defp worth(%{stock: stock, price: price}) when is_integer(stock) and is_integer(price),
    do: (stock * price) |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ",")

  defp worth(_item), do: "—"

  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="w-full p-6">
      <.spreadsheet
        id="sheet"
        label="Stock"
        rows={@goods}
        query={@table}
        on_edit="edit"
        on_undo="undo"
        on_save="save"
        on_discard="discard"
        target={@myself}
      >
        <:col label="Item" key="name" kind="text" width={180} />
        <:col label="In stock" key="stock" kind="number" width={96} />
        <:col label="Price in TZS" key="price" kind="number" />
        <:col :let={g} label="Worth" align="end">{worth(g)}</:col>
        <:col
          label="Shelf"
          key="shelf"
          kind="select"
          options={~w(A B C)}
          width={80}
        />
        <:col label="On sale" key="sold" kind="switch" width={88} />
      </.spreadsheet>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add spreadsheet
```

## Matumizi

Safu wima yenye `kind` inaweza kubadilishwa; isiyo nayo inasomwa tu.

```heex
<.spreadsheet
  id="stock"
  label="Bidhaa"
  rows={@goods}
  query={@query}
  on_edit="edit"
  on_undo="undo"
  on_save="save"
  on_discard="discard"
>
  <:col label="Bidhaa" key="name" kind="text" width={200} />
  <:col label="Ipo" key="stock" kind="number" />
  <:col label="Rafu" key="shelf" kind="select" options={~w(A B C)} />
</.spreadsheet>
```

```elixir
alias MojaUI.TableQuery

def handle_event("edit", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.edit(&1, params, fn _id, column, text -> check(column, text) end))}

def handle_event("undo", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.undo(&1, params, fn _id, column, text -> check(column, text) end))}

def handle_event("discard", _params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.discard/1)}
```

Anza na `query: MojaUI.TableQuery.new()` ndani ya `mount/3`.

## Muundo

```text
spreadsheet
└─ :col
```

## Kagua kila safu wima

`check/2` ni yako. Inarudisha `{:ok, value}` au `{:error, message}`, na inahitaji kipengele cha mwisho kinachokataa: jina la safu wima na maandishi vinatoka kwenye kivinjari. Kumbuka pia maandishi matupu, kwa sababu `Delete` inayatuma.

## Hifadhi mabadiliko mwenyewe

`MojaUI.TableQuery.changes/1` inatoa kilichobadilika, kama `%{id => %{column => value}}`. Kihifadhi, weka `rows` mpya, kisha ita `discard/1`. Bila hatua hiyo ya mwisho seli zinabaki na alama ya kutohifadhiwa.

## Spreadsheet au data table

Tumia `spreadsheet` kuandika na kubandika thamani nyingi. Tumia `data_table` yenye `editable` kwa jedwali linalosomwa kwanza na kubadilishwa mara chache.

## Mifano

### Bajeti kwa mwezi

Mstari chini ya gridi unajumlisha seli unazochagua. Jumla ya safu inafuata unachoandika.

```elixir
defmodule MyAppWeb.SpreadsheetBudget do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  @months ~w(jan feb mar apr may jun)

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new())}

  def handle_event("edit", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.edit(&1, params, fn _id, month, text -> check(month, text) end)
       )}

  def handle_event("undo", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.undo(&1, params, fn _id, month, text -> check(month, text) end)
       )}

  defp check(month, "") when month in @months, do: {:ok, nil}

  defp check(month, text) when month in @months do
    case text |> String.replace(",", "") |> Integer.parse() do
      {number, ""} -> {:ok, number}
      _ -> {:error, "Write a whole number."}
    end
  end

  defp check(_month, _text), do: {:error, "This cannot be changed."}

  defp rows do
    for {{id, name}, n} <-
          Enum.with_index([
            {"rent", "Rent"},
            {"wages", "Wages"},
            {"power", "Power and water"},
            {"travel", "Travel"},
            {"other", "Other costs"}
          ]) do
      costs = for {month, m} <- Enum.with_index(@months), into: %{}, do: {month, cost(n, m)}
      Map.merge(costs, %{id: id, name: name})
    end
  end

  defp cost(0, _month), do: 600
  defp cost(n, month), do: rem(n * 137 + month * 53, 400) + 80

  defp names do
    [
      "January",
      "February",
      "March",
      "April",
      "May",
      "June"
    ]
  end

  defp total(row), do: @months |> Enum.map(&(row[&1] || 0)) |> Enum.sum()

  def render(assigns) do
    assigns = assign(assigns, months: Enum.zip(@months, names()))

    ~H"""
    <div id={@id} class="w-full p-6">
      <.spreadsheet
        id="budget"
        label="Budget in thousands"
        rows={rows()}
        row_key={& &1.id}
        query={@table}
        on_edit="edit"
        on_undo="undo"
        target={@myself}
      >
        <:col :let={row} label="Cost" width={150}>{row.name}</:col>
        <:col :for={{key, name} <- @months} label={name} key={key} kind="number" width={92} />
        <:col :let={row} label="Total" align="end" width={96}>
          <span class="font-medium text-foreground">{total(row)}</span>
        </:col>
      </.spreadsheet>
    </div>
    """
  end
end
```

### Zamu za kujaza

Andika M, E au N, au acha siku wazi. Chagua seli chache na ubonyeze Control na D kuzijaza kwenda chini. Hakuna zamu ya usiku Ijumaa, na seva inasema hivyo.

```elixir
defmodule MyAppWeb.SpreadsheetRoster do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  @days ~w(mon tue wed thu fri)

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new())}

  def handle_event("edit", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.edit(&1, params, fn _id, day, text -> check(day, text) end)
       )}

  def handle_event("undo", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.undo(&1, params, fn _id, day, text -> check(day, text) end)
       )}

  defp check(day, text) when day in @days do
    case {day, text |> String.trim() |> String.upcase()} do
      {_day, ""} -> {:ok, nil}
      {"fri", "N"} -> {:error, "There is no night on Friday."}
      {_day, shift} when shift in ~w(M E N) -> {:ok, shift}
      _ -> {:error, "Write M, E or N."}
    end
  end

  defp check(_day, _text), do: {:error, "This cannot be changed."}

  defp people do
    [
      %{
        id: "1",
        name: "Counter 1",
        mon: "M",
        tue: "M",
        wed: "E",
        thu: "E",
        fri: nil
      },
      %{
        id: "2",
        name: "Counter 2",
        mon: "E",
        tue: "E",
        wed: "N",
        thu: nil,
        fri: "M"
      },
      %{
        id: "3",
        name: "Store",
        mon: "N",
        tue: nil,
        wed: "M",
        thu: "M",
        fri: "E"
      },
      %{
        id: "4",
        name: "Delivery",
        mon: nil,
        tue: "N",
        wed: nil,
        thu: "M",
        fri: "M"
      }
    ]
  end

  defp days do
    [
      {"mon", "Monday"},
      {"tue", "Tuesday"},
      {"wed", "Wednesday"},
      {"thu", "Thursday"},
      {"fri", "Friday"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.spreadsheet
        id="roster"
        label="Shifts of the week"
        rows={people()}
        query={@table}
        on_edit="edit"
        on_undo="undo"
        target={@myself}
      >
        <:col :let={p} label="Place" width={128}>{p.name}</:col>
        <:col :for={{key, name} <- days()} label={name} key={key} kind="text" width={104} />
      </.spreadsheet>
    </div>
    """
  end
end
```

### Kusoma na kunakili

Hakuna safu wima yenye aina, kwa hiyo huwezi kuandika. Bado unaweza kunakili na kujumlisha seli.

```elixir
defmodule MyAppWeb.SpreadsheetReadonly do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new())}

  # nothing can be changed, so an event here is not from the grid
  def handle_event("edit", _params, socket), do: {:noreply, socket}

  defp readings do
    for {place, n} <-
          Enum.with_index([
            "Main tank",
            "Roof tank",
            "Garden"
          ]) do
      %{
        id: n,
        place: place,
        morning: 1240 - n * 310,
        noon: 1105 - n * 280,
        evening: 980 - n * 265
      }
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.spreadsheet
        id="readings"
        label="Water in litres"
        rows={readings()}
        query={@table}
        on_edit="edit"
        target={@myself}
      >
        <:col label="Place" key="place" width={160} />
        <:col label="Morning" key="morning" align="end" />
        <:col label="Noon" key="noon" align="end" />
        <:col label="Evening" key="evening" align="end" />
      </.spreadsheet>
    </div>
    """
  end
end
```

## Kuhusu

Seva inamiliki kila thamani. Seli zinachorwa kutoka safu zako na kutoka rasimu zilizo kwenye `MojaUI.TableQuery`; hook ndogo inasogea kati ya seli, inachagua eneo na kutuma tukio moja lenye seli zote ambazo mtu amebadilisha:

```heex
<.spreadsheet id="stock" label="Stock" rows={@goods} query={@query}
  on_edit="edit" on_undo="undo" on_save="save" on_discard="discard">
  <:col label="Item" key="name" kind="text" width={200} />
  <:col label="In stock" key="stock" kind="number" />
  <:col :let={g} label="Status">{status(g)}</:col>
</.spreadsheet>
```

```elixir
def handle_event("edit", params, socket),
  do: {:noreply, update(socket, :query, &MojaUI.TableQuery.edit(&1, params, fn id, column, text -> check(id, column, text) end))}

def handle_event("undo", params, socket),
  do: {:noreply, update(socket, :query, &MojaUI.TableQuery.undo(&1, params, fn id, column, text -> check(id, column, text) end))}
```

Ni gridi, kwa hiyo ni kituo kimoja cha `Tab`: vitufe vya mishale vinasogea ndani yake. Kwa jedwali linalosomwa kwanza na kubadilishwa mara chache, tumia `data_table` yenye `editable`.

### Seli

Safu wima yenye `kind` inaweza kubadilishwa: `text`, `number`, `select` yenye `options`, au `switch`. Bila hiyo inasomwa tu, na kubandika kunaipita. Ukaguzi unaoipa `MojaUI.TableQuery.edit/3` unaweza kukataa seli mojamoja za ulichobandika: kila moja inabaki na maandishi yake, inawekwa alama, na ujumbe wake unasimama chini ya gridi. `:col` inaweza kuchora seli yenyewe; bila maudhui inaonyesha thamani.

### Nakili na bandika

Eneo linanakiliwa kama maandishi yenye tab, ambayo kila lahajedwali linasoma, na linabandikwa kutoka humo. Thamani moja iliyonakiliwa inajaza eneo lote. Kisichoenea kwenye gridi kinaachwa, na msomaji wa skrini anasikia seli ngapi zimebandikwa. Thamani zinanakiliwa jinsi zilivyohifadhiwa, si jinsi `:col` inavyozichora.

### Kutendua

`Undo` inarudi hatua moja, seli iliyoandikwa au ulichobandika chote, na inauliza ukaguzi uleule tena. Hatua ziko kwenye query. Kuhifadhi hakuziondoi.

### Kugusa

Mguso mmoja unachagua seli na wa pili unaifungua. Eneo, kunakili na kujaza vinahitaji kibodi: kuburuta kwa kidole kunasogeza gridi.

## Marejeo ya API

### `<.spreadsheet>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` |  |
| `label` (Inahitajika) | `string` | `—` | jina la gridi kwa teknolojia saidizi. |
| `rows` (Inahitajika) | `list` | `—` | safu, kwa mpangilio zinavyoonekana. |
| `query` (Inahitajika) | `any` | `—` | `MojaUI.TableQuery` inayoshika ambacho hakijahifadhiwa. |
| `row_key` | `any` | `nil` | function inayotoa ufunguo wa kipekee wa safu. Kawaida ni `id` ya safu. |
| `on_edit` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}`. Inatuma `cells`, orodha. |
| `on_undo` | `any` | `nil` | jina la tukio au `%JS{}`. Inatuma `way`: `undo` au `redo`. |
| `on_save` | `any` | `nil` | jina la tukio au `%JS{}` ya "Hifadhi". |
| `on_discard` | `any` | `nil` | jina la tukio au `%JS{}` ya "Acha mabadiliko". |
| `target` | `any` | `nil` | `phx-target` ya kila tukio. |
| `scroll_class` | `any` | `"max-h-96"` | urefu wa kisanduku ambamo safu zinasogea, chini ya kichwa kinachobaki. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `col` (Inahitajika) | `label`, `key`, `kind`, `options`, `width`, `align` | safu wima. `:let` inatoa safu pamoja na kilichoandikwa ndani yake. |

## Kibodi

Mtindo: Grid

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huingia kwenye gridi na kutoka. Unapoandika, huweka thamani na kwenda seli inayofuata |
| `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight` | Huenda seli inayofuata; kwa `Shift` hupanua eneo; kwa `Control` huenda ukingoni |
| `Home`, `End` | Huenda seli ya kwanza au ya mwisho ya safu; kwa `Control` ya gridi |
| `PageUp`, `PageDown` | Husogea safu kumi |
| `Enter`, `F2` | Hufungua seli kwa kuandika. Unapoandika, `Enter` huweka thamani na kushuka |
| Herufi au tarakimu | Huanza kuandika mahali pa thamani |
| `Escape` | Huacha kinachoandikwa, au eneo |
| `Space` | Hubadilisha swichi |
| `Delete`, `Backspace` | Hufuta thamani za eneo |
| `Control+A` | Huchagua kila seli |
| `Control+C`, `Control+X`, `Control+V` | Hunakili, hukata na kubandika eneo |
| `Control+D` | Hujaza eneo kwenda chini kutoka safu yake ya kwanza |
| `Control+Z`, `Control+Y` | Hutendua na kutenda tena, pia `Control+Shift+Z` |

Kwenye Mac, `Command` ni `Control`.
