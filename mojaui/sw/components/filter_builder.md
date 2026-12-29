# Filter Builder

Vichujio ambavyo mtu anaviunda kwa sehemu, kilinganishi na thamani, vinavyoonyeshwa kama lebo na kutumwa kama data ya kawaida.

```elixir
defmodule MyAppWeb.FilterBuilderBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterBuilder

  @invoices [
    %{number: "2041", tenant: "Amina Juma", status: "paid", amount: 450_000, due: "2026-10-05"},
    %{
      number: "2042",
      tenant: "Baraka Mushi",
      status: "overdue",
      amount: 320_000,
      due: "2026-10-05"
    },
    %{number: "2043", tenant: "Neema Paulo", status: "open", amount: 610_000, due: "2026-11-05"},
    %{number: "2044", tenant: "Juma Said", status: "overdue", amount: 275_000, due: "2026-11-05"},
    %{number: "2045", tenant: "Rehema Ally", status: "paid", amount: 540_000, due: "2026-12-05"}
  ]

  @impl true
  def mount(socket) do
    first = %{"id" => "first", "field" => "status", "operator" => "is", "value" => "overdue"}
    {:ok, assign(socket, filter: %{"match" => "all", "filters" => [first]}, tick: 0)}
  end

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, filter: cast(params, fields()))}

  defp fields do
    [
      %{id: "tenant", label: "Tenant", type: "text", icon: "user"},
      %{
        id: "status",
        label: "Status",
        type: "select",
        icon: "circle-dashed",
        operators: ~w(is is_not any_of),
        options: Enum.map(~w(paid open overdue), &{status(&1), &1})
      },
      %{
        id: "amount",
        label: "Amount",
        type: "number",
        icon: "calculator",
        unit: "TZS",
        format: &money/1
      },
      %{id: "due", label: "Due date", type: "date", icon: "calendar"}
    ]
  end

  defp status("paid"), do: "Paid"
  defp status("open"), do: "Not paid yet"
  defp status("overdue"), do: "Overdue"

  # In an app this is a query; here the list is in memory.
  defp keep?(_invoice, %{"filters" => []}), do: true

  defp keep?(invoice, %{"match" => "any", "filters" => filters}),
    do: Enum.any?(filters, &fits?(invoice, &1))

  defp keep?(invoice, %{"filters" => filters}), do: Enum.all?(filters, &fits?(invoice, &1))

  defp fits?(invoice, %{"field" => "tenant", "operator" => operator, "value" => value}),
    do: compare(operator, String.downcase(invoice.tenant), value && String.downcase(value))

  defp fits?(invoice, %{"field" => "amount", "operator" => operator, "value" => value}),
    do: compare(operator, invoice.amount, number(value))

  defp fits?(invoice, %{"field" => field, "operator" => operator, "value" => value}),
    do: compare(operator, Map.fetch!(invoice, String.to_existing_atom(field)), value)

  defp compare("is", have, value), do: have == value
  defp compare("is_not", have, value), do: have != value
  defp compare("contains", have, value), do: String.contains?(have, value)
  defp compare("not_contains", have, value), do: not String.contains?(have, value)
  defp compare("starts_with", have, value), do: String.starts_with?(have, value)
  defp compare("any_of", have, values), do: have in values
  defp compare(operator, have, value) when operator in ~w(more after), do: have > value
  defp compare(operator, have, value) when operator in ~w(less before), do: have < value
  defp compare("between", have, [low, high]), do: have >= low and have <= high
  defp compare("empty", have, _value), do: have in [nil, ""]
  defp compare("not_empty", have, _value), do: have not in [nil, ""]

  defp number(values) when is_list(values), do: Enum.map(values, &number/1)
  defp number(nil), do: nil
  defp number(value), do: value |> Float.parse() |> elem(0)

  defp money(value) do
    value
    |> number()
    |> round()
    |> Integer.to_string()
    |> String.replace(~r/(?<=\d)(?=(\d{3})+$)/, ",")
  end

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        fields: fields(),
        invoices: Enum.filter(@invoices, &keep?(&1, assigns.filter))
      )

    ~H"""
    <div id={@id} data-tick={@tick} class="grid w-full max-w-2xl gap-4">
      <.filter_builder
        id="invoices-filter"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
      />
      <ul id="invoices" class="divide-y rounded-lg border text-sm">
        <li :for={invoice <- @invoices} class="flex items-center gap-4 px-4 py-2.5">
          <span class="text-muted-foreground tabular-nums">{invoice.number}</span>
          <span class="flex-1 truncate font-medium">{invoice.tenant}</span>
          <span class="text-muted-foreground max-sm:hidden">{status(invoice.status)}</span>
          <span class="tabular-nums">{money("#{invoice.amount}")}</span>
        </li>
        <li :if={@invoices == []} class="px-4 py-6 text-center text-muted-foreground">
          No invoice fits these filters.
        </li>
      </ul>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add filter_builder
```

## Matumizi

```heex
<.filter_builder
  id="invoices-filter"
  fields={[
    %{id: "tenant", label: "Mpangaji", type: "text"},
    %{id: "status", label: "Hali", type: "select", options: [{"Imelipwa", "paid"}, {"Imechelewa", "overdue"}]},
    %{id: "amount", label: "Kiasi", type: "number", unit: "TZS"}
  ]}
  value={@filter}
  on_change="filter"
/>
```

Weka sehemu za kuchuja kwenye function moja, kwa sababu tukio linazihitaji pia.

```elixir
def handle_event("filter", params, socket) do
  {:noreply, assign(socket, :filter, cast(params, fields()))}
end
```

## Hifadhi kinachorudishwa na cast

Vichujio vinavyoonekana ni vile ambavyo seva inavyo. Tukio lisipoweka `value` mpya, kichujio hakionekani. `cast/2` inaondoa kila sehemu, kiendeshi na thamani isiyo yako, kwa hiyo usitengeneze query kutoka kwenye params ghafi.

## Chaguo moja lisilobadilika

Kwa kichujio chenye sehemu moja na orodha fupi, `filter_chip/1` ni rahisi zaidi.

## Mifano

### Seva inapata nini

Data ya kawaida, tayari kwa hoja au anwani. Seva hii inapokea vichujio vitatu tu, kwa hiyo cha nne hakibaki.

```elixir
defmodule MyAppWeb.FilterBuilderUrl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterBuilder

  @impl true
  def mount(socket) do
    filters = [
      %{"id" => "a", "field" => "city", "operator" => "any_of", "value" => ["dar", "mwanza"]},
      %{"id" => "b", "field" => "rent", "operator" => "between", "value" => ["200000", "500000"]}
    ]

    {:ok, assign(socket, filter: %{"match" => "all", "filters" => filters})}
  end

  @impl true
  def handle_event("filter", params, socket) do
    filter = cast(params, fields())

    if length(filter["filters"]) <= 3,
      do: {:noreply, assign(socket, filter: filter)},
      else: {:noreply, socket}
  end

  defp fields do
    [
      %{
        id: "city",
        label: "City",
        type: "select",
        options: [
          {"Dar es Salaam", "dar"},
          {"Mwanza", "mwanza"},
          {"Arusha", "arusha"},
          {"Dodoma", "dodoma"}
        ]
      },
      %{id: "rent", label: "Monthly rent", type: "number"},
      %{id: "free", label: "Free now", type: "boolean"}
    ]
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, fields: fields())

    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-4">
      <.filter_builder
        id="rooms-filter"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
        label="Filters for rooms"
      />
      <pre
        id={"#{@id}-kept"}
        tabindex="0"
        class="overflow-x-auto rounded-lg bg-muted p-4 text-xs whitespace-pre-wrap"
        phx-no-format
      >{inspect(@filter)}</pre>
    </div>
    """
  end
end
```

### Sehemu na chaguo nyingi

Orodha ndefu ya sehemu au chaguo inapata sehemu yake ya kutafuta.

```elixir
defmodule MyAppWeb.FilterBuilderManyFields do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterBuilder

  @regions ~w(Arusha Dodoma Geita Iringa Kagera Katavi Kigoma Kilimanjaro Lindi Manyara Mara
              Mbeya Morogoro Mtwara Mwanza Njombe Pwani Rukwa Ruvuma Shinyanga Simiyu Singida
              Songwe Tabora Tanga)

  @impl true
  def mount(socket), do: {:ok, assign(socket, filter: %{})}

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, filter: cast(params, fields()))}

  defp fields do
    [
      %{id: "region", label: "Region", type: "select", options: @regions},
      %{id: "name", label: "Name", type: "text"},
      %{id: "phone", label: "Phone", type: "text"},
      %{id: "email", label: "Email", type: "text"},
      %{id: "rooms", label: "Rooms", type: "number"},
      %{id: "floor", label: "Floor", type: "number"},
      %{id: "moved_in", label: "Moved in", type: "date"},
      %{id: "moved_out", label: "Moved out", type: "date"},
      %{id: "pets", label: "Has pets", type: "boolean"}
    ]
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, fields: fields())

    ~H"""
    <div id={@id} class="w-full max-w-2xl">
      <.filter_builder
        id="people-filter"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
        label="Filters for people"
      />
    </div>
    """
  end
end
```

### Ndogo, rahisi na iliyozimwa

Lebo ndogo zaidi, maandishi yako ya kitufe, bila uchaguzi kati ya zote na yoyote, na moja iliyozimwa.

```elixir
defmodule MyAppWeb.FilterBuilderOptions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterBuilder

  @impl true
  def mount(socket) do
    filters = [
      %{"field" => "task", "operator" => "contains", "value" => "roof"},
      %{"field" => "done", "operator" => "is", "value" => "false"}
    ]

    {:ok, assign(socket, filter: %{"filters" => filters})}
  end

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, filter: cast(params, fields()))}

  defp fields do
    [
      %{id: "task", label: "Task", type: "text", operators: ["contains"]},
      %{id: "done", label: "Finished", type: "boolean"}
    ]
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, fields: fields())

    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-6">
      <.filter_builder
        id="tasks-small"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
        size="sm"
        match={false}
        clearable={false}
        add_text="Narrow down"
        label="Small"
      />
      <.filter_builder
        id="tasks-off"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
        disabled
        label="Disabled"
      />
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Lebo zinaanzia kulia, na mshale wa kurudi unageuka.

```elixir
defmodule MyAppWeb.FilterBuilderRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterBuilder

  @fields [
    %{
      id: "status",
      label: "الحالة",
      type: "select",
      options: [{"مدفوع", "paid"}, {"متأخر", "late"}]
    },
    %{id: "name", label: "الاسم", type: "text"}
  ]

  @impl true
  def mount(socket) do
    first = %{"id" => "a", "field" => "status", "operator" => "is", "value" => "late"}
    {:ok, assign(socket, filter: %{"filters" => [first]})}
  end

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, filter: cast(params, @fields))}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, fields: @fields)

    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-2xl">
      <.filter_builder
        id="rtl-filter"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
        label="عوامل التصفية"
        add_text="إضافة عامل"
      />
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya `popover` (`import "moja_ui/popover"`), na hook ndogo ya ndani kwa hatua.

```heex
<.filter_builder id="invoices-filter" fields={fields()} value={@filter} on_change="filter" />
```

```elixir
def fields do
  [
    %{id: "tenant", label: "Mpangaji", type: "text"},
    %{id: "status", label: "Hali", type: "select", options: [{"Imelipwa", "paid"}, {"Imechelewa", "overdue"}]},
    %{id: "amount", label: "Kiasi", type: "number"},
    %{id: "due", label: "Tarehe ya mwisho", type: "date"}
  ]
end
```

"Ongeza kichujio" inauliza sehemu, kisha kilinganishi, kisha thamani. Kila kichujio kinakuwa lebo: kuibonyeza kunaibadilisha, msalaba unaiondoa. Kukiwa na vichujio viwili au zaidi, orodha inasema kama vyote lazima vilingane, au chochote.

Pale kichujio ni uchaguzi mmoja tu, `filter_chip` ni rahisi zaidi.

### Tukio

Kila badiliko linatuma tukio moja lenye kila kitu, kama data ya kawaida:

```elixir
%{
  "id" => "invoices-filter",
  "match" => "all",
  "filters" => [
    %{"id" => "f1", "field" => "status", "operator" => "any_of", "value" => ["paid", "overdue"]},
    %{"id" => "f2", "field" => "amount", "operator" => "between", "value" => ["100", "500"]}
  ]
}
```

Linatoka kwenye kivinjari, kwa hiyo lipitishe `cast/2` kwanza. Hiyo inaondoa kichujio chenye sehemu, kilinganishi, chaguo, namba au tarehe isiyo yako, na kupanga masafa kwa mpangilio sahihi. Inachorudisha ndicho `value` ya kuhifadhi, kuweka kwenye URL, au kugeuza kuwa hoja:

```elixir
def handle_event("filter", params, socket) do
  {:noreply, assign(socket, :filter, cast(params, fields()))}
end
```

Lebo ni kile ambacho seva inashikilia. Kichujio ambacho inakiacha hakionyeshwi.

### Sehemu

Sehemu ni map yenye `:id`, `:label` na `:type` (`text`, `number`, `date`, `select` au `boolean`), na ukipenda:

- `:options` kwa `select`: maandishi, au `{label, value}`
- `:operators`: vya kutoa, badala ya vyote vinavyofaa aina hiyo
- `:icon`: jina la ikoni
- `:unit`: maandishi baada ya namba, kama sarafu
- `:format`: function inayoandika namba au tarehe kwenye lebo

Vilinganishi ni `is`, `is_not`, `contains`, `not_contains`, `starts_with`, `more`, `less`, `before`, `after`, `between` (thamani mbili), `any_of`, `none_of` (orodha), `empty` na `not_empty` (bila thamani).

## Marejeo ya API

### `<.filter_builder>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | inahitajika. |
| `fields` (Inahitajika) | `list` | `—` | sehemu zinazoweza kuchujwa, kama map. Tazama "Sehemu". |
| `value` | `map` | `%{}` | kile `cast/2` ilichorudisha: `%{"match" => "all", "filters" => [...]}`. |
| `on_change` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}`; hupokea vichujio vyote na `match`, baada ya kila badiliko. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `size` | `"sm" \| "default"` | `"default"` | urefu wa lebo: pikseli 28 au 32. |
| `match` | `boolean` | `true` | hutoa "zote" au "yoyote" kukiwa na vichujio viwili au zaidi. |
| `clearable` | `boolean` | `true` | huongeza kitufe kinachoondoa vichujio vyote. |
| `add_text` | `string` | `nil` | maandishi ya kitufe. Kawaida ni "Ongeza kichujio". |
| `label` | `string` | `nil` | jina la kisoma skrini. Kawaida ni "Vichujio". |
| `disabled` | `boolean` | `false` | imezimwa. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

## Kibodi

Mtindo: Dialog (non-modal)

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Kwenye lebo au "Ongeza kichujio": hufungua hatua. Kwenye chaguo: hulichukua |
| `ArrowDown`, `ArrowUp` | Hupita kwenye chaguo za hatua |
| `Enter` | Kwenye thamani: hutumia kichujio |
| `Delete`, `Backspace` | Kwenye lebo: huondoa kichujio |
| `Escape` | Hufunga hatua, bila badiliko |
