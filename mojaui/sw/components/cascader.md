# Cascader

Uchaguzi kupitia ngazi kadhaa, kama mkoa, wilaya na kata, wenye njia ya kurudi na utafutaji katika zote.

```elixir
defmodule MyAppWeb.CascaderBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Cascader

  @places [
    {"Dar es Salaam", "dar",
     [
       {"Ilala", "ilala",
        [{"Kariakoo", "kariakoo"}, {"Upanga", "upanga"}, {"Gerezani", "gerezani"}]},
       {"Kinondoni", "kinondoni", [{"Mikocheni", "mikocheni"}, {"Msasani", "msasani"}]},
       {"Temeke", "temeke", [{"Chang'ombe", "changombe"}, {"Mbagala", "mbagala"}]}
     ]},
    {"Arusha", "arusha",
     [
       {"Arusha Mjini", "arusha-mjini", [{"Kaloleni", "kaloleni"}, {"Sekei", "sekei"}]},
       {"Karatu", "karatu", [{"Rhotia", "rhotia"}, {"Mang'ola", "mangola"}]}
     ]},
    {"Mwanza", "mwanza",
     [
       {"Ilemela", "ilemela", [{"Kirumba", "kirumba"}, {"Buswelu", "buswelu"}]},
       {"Nyamagana", "nyamagana", [{"Pamba", "pamba"}, {"Igoma", "igoma"}]}
     ]}
  ]

  @impl true
  def mount(socket), do: {:ok, assign(socket, value: nil, places: @places, tick: 0)}

  @impl true
  def handle_event("place", %{"value" => value}, socket),
    do: {:noreply, assign(socket, value: value)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="grid w-full max-w-xs gap-3">
      <.cascader
        id="place"
        value={@value}
        options={@places}
        levels={[
          "Region",
          "District",
          "Ward"
        ]}
        placeholder="Choose a ward"
        label="Ward"
        on_change="place"
        target={@myself}
      />
      <p class="text-sm text-muted-foreground">
        On the server:
        <code id={"#{@id}-kept"} class="text-foreground">{@value}</code>
      </p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add cascader
```

## Matumizi

Chaguo ni `{label, value}`, au `{label, value, children}` kwa lenye ngazi chini yake.

```heex
<.cascader
  id="place"
  name="place"
  label="Kata"
  levels={["Mkoa", "Wilaya", "Kata"]}
  options={[
    {"Dar es Salaam", "dar", [{"Ilala", "ilala", [{"Upanga", "upanga"}, {"Kariakoo", "kariakoo"}]}]},
    {"Arusha", "arusha", [{"Karatu", "karatu", [{"Rhotia", "rhotia"}]}]}
  ]}
/>
```

## Ngazi kando kwa kando

```heex
<.cascader id="goods" name="goods" view="columns" any_level clearable label="Bidhaa" options={[{"Paa", "roof", [{"Mabati", "sheets"}, {"Misumari", "nails"}]}]} />
```

`any_level` inamruhusu mtu achague kundi zima pia. Kwenye simu ngazi zinabaki moja baada ya nyingine.

## Thamani moja, isiyojirudia

Fomu inatuma `value` ya chaguo lililochaguliwa, si ngazi za juu yake; `path/2` inatoa hizo. Kila thamani lazima iwe ya pekee kwenye mti mzima, kwa hiyo tumia id na si jina: sehemu mbili zinaweza kuwa na jina moja.

## Orodha ndefu sana

Mti mzima unaenda kwenye kivinjari. Zaidi ya chaguo elfu kadhaa, tafuta kwenye seva kwa `combobox/1`.

## Mifano

### Kando kwa kando

Ngazi zinasimama kando kwa kando. Kwenye simu zinakuja moja baada ya nyingine.

```elixir
defmodule MyAppWeb.CascaderColumns do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Cascader

  @places [
    {"Dar es Salaam", "dar",
     [
       {"Ilala", "ilala",
        [{"Kariakoo", "kariakoo"}, {"Upanga", "upanga"}, {"Gerezani", "gerezani"}]},
       {"Kinondoni", "kinondoni", [{"Mikocheni", "mikocheni"}, {"Msasani", "msasani"}]},
       {"Temeke", "temeke", [{"Chang'ombe", "changombe"}, {"Mbagala", "mbagala"}]}
     ]},
    {"Arusha", "arusha",
     [
       {"Arusha Mjini", "arusha-mjini", [{"Kaloleni", "kaloleni"}, {"Sekei", "sekei"}]},
       {"Karatu", "karatu", [{"Rhotia", "rhotia"}, {"Mang'ola", "mangola"}]}
     ]},
    {"Mwanza", "mwanza",
     [
       {"Ilemela", "ilemela", [{"Kirumba", "kirumba"}, {"Buswelu", "buswelu"}]},
       {"Nyamagana", "nyamagana", [{"Pamba", "pamba"}, {"Igoma", "igoma"}]}
     ]}
  ]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, places: @places)

    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.cascader
        id="columns"
        value="mikocheni"
        options={@places}
        view="columns"
        show="last"
        levels={[
          "Region",
          "District",
          "Ward"
        ]}
        label="Ward"
      />
    </div>
    """
  end
end
```

### Ndani ya fomu

Fomu inapata kata peke yake. Seva inatafuta njia ya kuifikia.

```elixir
defmodule MyAppWeb.CascaderForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Cascader
  import MyAppWeb.Components.UI.Field

  @places [
    {"Dar es Salaam", "dar",
     [
       {"Ilala", "ilala",
        [{"Kariakoo", "kariakoo"}, {"Upanga", "upanga"}, {"Gerezani", "gerezani"}]},
       {"Kinondoni", "kinondoni", [{"Mikocheni", "mikocheni"}, {"Msasani", "msasani"}]},
       {"Temeke", "temeke", [{"Chang'ombe", "changombe"}, {"Mbagala", "mbagala"}]}
     ]},
    {"Arusha", "arusha",
     [
       {"Arusha Mjini", "arusha-mjini", [{"Kaloleni", "kaloleni"}, {"Sekei", "sekei"}]},
       {"Karatu", "karatu", [{"Rhotia", "rhotia"}, {"Mang'ola", "mangola"}]}
     ]},
    {"Mwanza", "mwanza",
     [
       {"Ilemela", "ilemela", [{"Kirumba", "kirumba"}, {"Buswelu", "buswelu"}]},
       {"Nyamagana", "nyamagana", [{"Pamba", "pamba"}, {"Igoma", "igoma"}]}
     ]}
  ]

  @impl true
  def mount(socket) do
    {:ok,
     assign(socket, form: to_form(%{"ward" => ""}, as: "address"), saved: nil, places: @places)}
  end

  @impl true
  def handle_event("change", %{"address" => params}, socket) do
    form = to_form(params, as: "address", errors: errors(params))
    {:noreply, assign(socket, form: form, saved: nil)}
  end

  def handle_event("save", %{"address" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _value} -> String.starts_with?(key, "_unused_") end)
    way = path(@places, params["ward"])

    {:noreply,
     assign(socket,
       form: to_form(params, as: "address", errors: errors(params)),
       saved: if(way != [], do: way |> Enum.reverse() |> Enum.map_join(", ", &elem(&1, 0)))
     )}
  end

  defp errors(params) do
    if path(@places, params["ward"]) == [], do: [ward: {"can't be blank", []}], else: []
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="change"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:ward]}
          label="Where the house is"
          description="Region, district and ward."
        >
          <.cascader {c} options={@places} clearable />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">{@saved}</p>
      </.form>
    </div>
    """
  end
end
```

### Ngazi yoyote, na ukubwa

Kundi zima linaweza kuchaguliwa pia. Chaguo linaweza kuzimwa, na uchaguzi kuondolewa.

```elixir
defmodule MyAppWeb.CascaderAnyLevel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Cascader

  defp goods do
    [
      %{
        label: "For building",
        value: "building",
        children: [
          {"Cement", "cement"},
          %{label: "Roof sheets", value: "sheets", disabled: true},
          {"Paint", "paint"}
        ]
      },
      {"Water", "water",
       [{"Pipes", "pipes"}, {"Tanks", "tanks"}]},
      {"Other", "other"}
    ]
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, goods: goods())

    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-4">
      <.cascader
        id="goods"
        value="cement"
        options={@goods}
        any_level
        clearable
        label="Kind of goods"
      />
      <.cascader
        id="goods-small"
        value="pipes"
        options={@goods}
        size="sm"
        searchable={false}
        label="Small, with no search"
      />
      <.cascader
        id="goods-off"
        value="paint"
        options={@goods}
        size="lg"
        disabled
        label="Disabled"
      />
    </div>
    """
  end
end
```

### Thamani iliyowekwa na seva

Seva hii haipeleki Arusha: kata ya huko inakataliwa, na kitufe kinarudi.

```elixir
defmodule MyAppWeb.CascaderServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Cascader

  @places [
    {"Dar es Salaam", "dar",
     [
       {"Ilala", "ilala",
        [{"Kariakoo", "kariakoo"}, {"Upanga", "upanga"}, {"Gerezani", "gerezani"}]},
       {"Kinondoni", "kinondoni", [{"Mikocheni", "mikocheni"}, {"Msasani", "msasani"}]},
       {"Temeke", "temeke", [{"Chang'ombe", "changombe"}, {"Mbagala", "mbagala"}]}
     ]},
    {"Arusha", "arusha",
     [
       {"Arusha Mjini", "arusha-mjini", [{"Kaloleni", "kaloleni"}, {"Sekei", "sekei"}]},
       {"Karatu", "karatu", [{"Rhotia", "rhotia"}, {"Mang'ola", "mangola"}]}
     ]},
    {"Mwanza", "mwanza",
     [
       {"Ilemela", "ilemela", [{"Kirumba", "kirumba"}, {"Buswelu", "buswelu"}]},
       {"Nyamagana", "nyamagana", [{"Pamba", "pamba"}, {"Igoma", "igoma"}]}
     ]}
  ]

  @impl true
  def mount(socket), do: {:ok, assign(socket, value: "upanga", places: @places)}

  @impl true
  def handle_event("change", %{"to" => value}, socket) do
    case path(@places, value) do
      [{"Arusha", _region} | _rest] -> {:noreply, socket}
      _way -> {:noreply, assign(socket, value: value)}
    end
  end

  def handle_event("set", _params, socket), do: {:noreply, assign(socket, value: "igoma")}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-3">
      <form id={"#{@id}-form"} phx-change="change" phx-target={@myself}>
        <.cascader
          id="to"
          name="to"
          value={@value}
          options={@places}
          data-moja-controlled
          label="Deliver to"
        />
      </form>
      <.button variant="outline" size="sm" class="w-fit" phx-click="set" phx-target={@myself}>
        Set Igoma
      </.button>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Mishale inageuka: wa kushoto unaingia kwenye ngazi, wa kulia unarudi.

```elixir
defmodule MyAppWeb.CascaderRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Cascader

  @places [
    {"القاهرة", "cairo", [{"المعادي", "maadi"}, {"الزمالك", "zamalek"}]},
    {"الإسكندرية", "alexandria", [{"سموحة", "smouha"}, {"المنتزه", "montaza"}]}
  ]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, places: @places)

    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-xs">
      <.cascader
        id="rtl-place"
        options={@places}
        levels={["المنطقة", "الحي"]}
        placeholder="اختر الحي"
        label="الحي"
      />
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya `popover` (`import "moja_ui/popover"`), na hook ndogo ya ndani kwa ngazi.

```heex
<.cascader
  id="place"
  name="place"
  levels={["Mkoa", "Wilaya", "Kata"]}
  options={[
    {"Dar es Salaam", "dar", [{"Ilala", "ilala", [{"Upanga", "upanga"}, {"Kariakoo", "kariakoo"}]}]},
    {"Zanzibar", "znz"}
  ]}
/>
```

Chaguo ni `{label, value}` au `{label, value, children}`, au map yenye `:label`, `:value`, `:children` na `:disabled`. Matawi si lazima yawe na kina sawa. Kubonyeza chaguo lenye watoto kunafungua ngazi inayofuata, na kitufe cha juu kinarudisha nyuma. Kubonyeza lisilo na watoto kunalichagua.

Utafutaji unaangalia ngazi zote kwa pamoja na unaonyesha kila tokeo ni la wapi.

`view="columns"` inaonyesha ngazi kando kwa kando, pale penye nafasi; kwenye simu zinabaki moja baada ya nyingine.

### Thamani

Fomu inapata `value` ya chaguo lililochaguliwa, na si ya ngazi za juu. Kwa hiyo kila thamani lazima iwe ya pekee katika mti mzima; mbili zinazofanana zinaleta `ArgumentError`. `path/2` inatoa chaguo zilizo njiani kuelekea thamani, kwa sentensi au ukaguzi:

```elixir
path(options, "upanga")
#=> [{"Dar es Salaam", "dar"}, {"Ilala", "ilala"}, {"Upanga", "upanga"}]
```

Thamani isiyo kwenye mti si thamani. Kwa `any_level` mkoa au wilaya nzima inaweza kuchaguliwa pia.

Mti unatumwa kwenye kivinjari mara moja, kwa hiyo unafaa kwa chaguo elfu kadhaa. Kwa zaidi, tafuta kwenye seva kwa `combobox`.

### Seva ndiyo inamiliki thamani

Thamani mpya kutoka kwenye seva inaonyeshwa bila tukio. Ngazi iliyofunguliwa na utafutaji ulioandikwa vinabaki wakati wa mabadiliko ya ukurasa. Kama seva inaweza kukataa chaguo, ongeza `data-moja-controlled`: kitufe kinarudi kwenye thamani ya seva ikiwa haikubadilika.

## Marejeo ya API

### `<.cascader>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | inahitajika isipokuwa `field` ipo. Id za sehemu zinatokana nayo. |
| `name` | `string` | `—` | jina ambalo thamani inatumwa kwalo. Kwa `field`, linatoka kwake. |
| `value` | `any` | `—` | thamani ya chaguo lililochaguliwa. Kwa `field`, inatoka kwake. |
| `field` | `Phoenix.HTML.FormField` | `—` | sehemu ya fomu, kama `@form[:ward]`. Inatoa id, jina, thamani na `aria-invalid`. |
| `options` (Inahitajika) | `list` | `—` | `{label, value}`, `{label, value, children}`, au map. Tazama maandishi ya juu. |
| `levels` | `list` | `[]` | majina ya ngazi, kuanzia juu. |
| `view` | `"steps" \| "columns"` | `"steps"` | ngazi moja baada ya nyingine, au kando kwa kando. |
| `any_level` | `boolean` | `false` | huruhusu chaguo lenye watoto lichaguliwe lenyewe. |
| `searchable` | `boolean` | `true` | huongeza utafutaji katika ngazi zote. |
| `clearable` | `boolean` | `false` | huongeza kitufe kinachoondoa uchaguzi. |
| `show` | `"path" \| "last"` | `"path"` | kwenye kitufe: njia nzima hadi chaguo, au chaguo tu. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | urefu wa kitufe. |
| `placeholder` | `string` | `nil` | wakati hakuna kilichochaguliwa. Kawaida ni "Chagua chaguo". |
| `label` | `string` | `nil` | jina la kisoma skrini. Ndani ya `<.field>`, lebo yake inataja kitufe. |
| `disabled` | `boolean` | `false` | imezimwa. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` nje ya fomu: `%{"id" => id, "value" => value, "path" => values}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `class` | `any` | `nil` | huunganishwa kwenye kitufe. |
| `rest` | `global` | `—` | huwekwa kwenye mzizi: `aria-*`, `data-*`. |

## Kibodi

Mtindo: Dialog (non-modal)

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Kwenye kitufe: hufungua ngazi. Kwenye chaguo: hufungua ngazi yake, au hulichagua |
| `ArrowDown`, `ArrowUp` | Hupita kwenye chaguo, hata kutoka sehemu ya kutafuta |
| `ArrowRight` | Hufungua ngazi ya chaguo (`ArrowLeft` kwenye maandishi ya kulia kwenda kushoto) |
| `ArrowLeft`, `Backspace` | Kwenye chaguo: ngazi moja nyuma (`ArrowRight` kwenye maandishi ya kulia kwenda kushoto) |
| `Home`, `End` | Huenda kwenye chaguo la kwanza au la mwisho |
| `Escape` | Hufunga, bila badiliko |
