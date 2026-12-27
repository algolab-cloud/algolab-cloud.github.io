# Combobox

Orodha ya chaguo inayotafutika, inayofunguliwa kwa kitufe au kwa kuandika moja kwa moja, inayochujwa kwenye kivinjari au kutafutwa kwenye seva.

```elixir
defmodule MyAppWeb.ComboboxStatic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Passion fruit", "passion"},
        {"Pineapple", "pineapple"}
      ])

    ~H"""
    <div id={@id} class="p-6">
      <.combobox
        id="static-fruit"
        name="fruit"
        label="Fruit"
        placeholder="Select a fruit"
        search_placeholder="Search fruits…"
        empty_text="No fruit found."
        options={@fruits}
        class="w-[200px]"
      />
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add combobox
```

## Matumizi

```heex
<.combobox id="fruit" name="fruit" label="Tunda" options={[{"Embe", "mango"}]} />
```

Kwa `on_search` seva inatafuta; `multiple` inachukua orodha. `clearable` huongeza kitufe cha kuondoa chaguo.

## Maumbo mawili

Chaguo-msingi ni kitufe kinachofungua utafutaji. `variant="input"` huweka sehemu ya maandishi kwenye ukurasa; ukiwa na `multiple`, chaguo huwa vibandiko ndani yake.

```heex
<.combobox
  id="towns"
  name="towns"
  variant="input"
  multiple
  label="Miji"
  options={[{"Arusha", "arusha"}, {"Mwanza", "mwanza"}]}
/>
```

## Muundo

```text
combobox
├─ :leading
└─ :item
```

Slot ya `:item` huchora chaguo na hupewa ulichotoa kwa chaguo hilo, kwa hiyo chaguo linaweza kuwa ramani yenye picha au mstari wa pili. Matokeo ya utafutaji wa seva huonyesha jina lake tu.

## Ufikikaji

Ipe `label`. Mishale inapita kwenye chaguo na `Enter` inachagua.

## Combobox au select

Tumia `select` kwa orodha fupi na `combobox` watu wanapohitaji kutafuta.

## Mifano

### Ya kuandikia moja kwa moja

Sehemu ya maandishi iko kwenye ukurasa, na alama kabla yake.

```elixir
defmodule MyAppWeb.ComboboxTyped do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Combobox
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "arusha")}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def handle_event("home", _params, socket), do: {:noreply, assign(socket, :value, "mwanza")}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col items-start gap-4 p-6" data-tick={@tick}>
      <.field :let={c} id="typed-town" name="town" label="Town">
        <.combobox
          {c}
          variant="input"
          clearable
          value={@value}
          on_change="changed"
          target={@myself}
          placeholder="Choose a town"
          options={[
            {"Arusha", "arusha"},
            {"Dar es Salaam", "dar"},
            {"Dodoma", "dodoma"},
            {"Mbeya", "mbeya"},
            {"Morogoro", "morogoro"},
            {"Mwanza", "mwanza"},
            {"Tanga", "tanga"}
          ]}
        >
          <:leading><.icon name="search" class="size-4 text-muted-foreground" /></:leading>
        </.combobox>
      </.field>
      <.button id="typed-town-home" variant="outline" size="sm" phx-click="home" phx-target={@myself}>
        Choose Mwanza
      </.button>
      <span id="typed-town-value" class="sr-only">{@value || "-"}</span>
    </div>
    """
  end
end
```

### Chaguo kama vibandiko

Kila chaguo ni kibandiko ndani ya sehemu. Backspace kwenye sehemu tupu huondoa cha mwisho.

```elixir
defmodule MyAppWeb.ComboboxChips do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox
  import MyAppWeb.Components.UI.Field

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: ["swahili", "english"])}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value || [])}

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="chips-languages"
        name="languages"
        label="Languages you speak"
      >
        <.combobox
          {c}
          variant="input"
          multiple
          value={@value}
          on_change="changed"
          target={@myself}
          placeholder="Add a language"
          options={[
            {"Kiswahili", "swahili"},
            {"English", "english"},
            {"French", "french"},
            {"Arabic", "arabic"},
            {"Portuguese", "portuguese"},
            {"Hindi", "hindi"}
          ]}
        />
      </.field>
      <span id="chips-value" class="sr-only">{Enum.join(@value, ",")}</span>
    </div>
    """
  end
end
```

### Thamani kadhaa

Chaguo kadhaa; orodha inabaki wazi.

```elixir
defmodule MyAppWeb.ComboboxMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: ["mango"])}

  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, :value, value || [])}
  end

  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Passion fruit", "passion"},
        {"Pineapple", "pineapple"}
      ])

    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.combobox
        id="multiple-fruit"
        name="fruits"
        multiple
        value={@value}
        on_change="changed"
        target={@myself}
        label="Fruits"
        placeholder="Select fruits"
        search_placeholder="Search fruits…"
        options={@fruits}
        class="w-[280px]"
      />
      <p class="text-sm text-muted-foreground">
        Chosen on the server:
        <span id="multiple-value" class="font-medium text-foreground">{Enum.join(@value, ", ")}</span>
      </p>
    </div>
    """
  end
end
```

### Kitufe cha kufuta

Alama ya msalaba huondoa chaguo, na kitovu hubaki kwenye kitufe.

```elixir
defmodule MyAppWeb.ComboboxClear do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "monthly")}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.combobox
        id="clear-interval"
        name="interval"
        clearable
        value={@value}
        on_change="changed"
        target={@myself}
        label="Repeat"
        placeholder="Does not repeat"
        options={[
          {"Every day", "daily"},
          {"Every week", "weekly"},
          {"Every month", "monthly"},
          {"Every year", "yearly"}
        ]}
        class="w-[240px]"
      />
      <span id="clear-value" class="sr-only">{@value || "-"}</span>
    </div>
    """
  end
end
```

### Makundi

Chaguo chini ya vichwa, kwa mtindo uleule wa options_for_select.

```elixir
defmodule MyAppWeb.ComboboxGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.combobox
        id="combobox-groups"
        separators
        name="city"
        label="City"
        placeholder="Choose a city"
        class="w-full"
        options={[
          {"Tanzania",
           [{"Dar es Salaam", "dar"}, {"Arusha", "arusha"}, {"Dodoma", "dodoma"}]},
          {"Kenya", [{"Nairobi", "nairobi"}, {"Mombasa", "mombasa"}]}
        ]}
      />
    </div>
    """
  end
end
```

### Chaguo zenye zaidi ya maandishi

Slot huchora kila chaguo. Kuandika pia hulinganisha maneno yake muhimu, hapa jina la mtumiaji.

```elixir
defmodule MyAppWeb.ComboboxPeople do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Combobox

  def render(assigns) do
    assigns =
      assign(assigns, :people, [
        person("Amina Juma", "amina", "Owner"),
        person("Baraka Mushi", "baraka", "Editor"),
        person("Neema Kileo", "neema.k", "Editor"),
        person("Juma Salim", "jsalim", "Viewer")
      ])

    ~H"""
    <div id={@id} class="p-6">
      <.combobox
        id="people-assignee"
        name="assignee"
        label="Assignee"
        placeholder="Choose a person"
        options={@people}
        class="w-[280px]"
      >
        <:item :let={person}>
          <.avatar class="size-7">
            <.avatar_fallback class="text-xs">{person.initials}</.avatar_fallback>
          </.avatar>
          <span class="flex min-w-0 flex-col">
            <span class="truncate">{person.label}</span>
            <span class="truncate text-xs text-muted-foreground">@{person.value}</span>
          </span>
          <span class="ms-auto text-xs text-muted-foreground">{person.role}</span>
        </:item>
      </.combobox>
    </div>
    """
  end

  defp person(name, user, role) do
    initials = name |> String.split() |> Enum.map_join(&String.first/1)
    %{label: name, value: user, role: role, initials: initials, keywords: [user]}
  end
end
```

### Hutafutwa kwenye seva

Seva inatafuta mtu anapoandika.

```elixir
defmodule MyAppWeb.ComboboxServerSearch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox
  import MyAppWeb.Components.UI.Button

  @towns [
    "Arusha",
    "Babati",
    "Bagamoyo",
    "Bariadi",
    "Bukoba",
    "Chake",
    "Chato",
    "Dar es Salaam",
    "Dodoma",
    "Geita",
    "Handeni",
    "Ifakara",
    "Iringa",
    "Kahama",
    "Kasulu",
    "Katavi",
    "Kibaha",
    "Kibondo",
    "Kigoma",
    "Kilosa",
    "Kilwa",
    "Kondoa",
    "Korogwe",
    "Lindi",
    "Mafinga",
    "Makambako",
    "Masasi",
    "Mbeya",
    "Mbinga",
    "Morogoro",
    "Moshi",
    "Mpanda",
    "Mtwara",
    "Musoma",
    "Mwanza",
    "Nachingwea",
    "Newala",
    "Njombe",
    "Nzega",
    "Pangani",
    "Same",
    "Shinyanga",
    "Singida",
    "Songea",
    "Sumbawanga",
    "Tabora",
    "Tanga",
    "Tarime",
    "Tunduma",
    "Tunduru",
    "Ujiji",
    "Unguja",
    "Urambo",
    "Usa River",
    "Wete"
  ]

  @doc false
  # Towns whose name contains the query, as combobox items.
  def search(query) do
    q = query |> String.trim() |> String.downcase()

    for town <- @towns, String.contains?(String.downcase(town), q) do
      %{value: town |> String.downcase() |> String.replace(" ", "-"), label: town}
    end
  end

  # A shorter query matches more towns, so this pretend server answers it
  # more slowly: 600 ms for every letter short of five. Typed letter by
  # letter, the replies come back newest first, and the combobox drops the
  # older ones that land after it.
  defp delay(query), do: max(0, 5 - String.length(query)) * 600

  def mount(socket) do
    {:ok,
     assign(socket,
       tick: 0,
       value: nil,
       value_label: nil,
       results: %{seq: 0, items: search("")},
       searches: 0,
       replies: 0,
       changes: 0
     )}
  end

  def update(%{reply: {seq, query}}, socket) do
    {:ok,
     assign(socket,
       results: %{seq: seq, items: search(query)},
       replies: socket.assigns.replies + 1
     )}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  def handle_event("search", %{"q" => query, "seq" => seq}, socket) do
    send_update_after(__MODULE__, [id: socket.assigns.id, reply: {seq, query}], delay(query))
    {:noreply, assign(socket, :searches, socket.assigns.searches + 1)}
  end

  # on_change: the user's choice.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply,
     assign(socket, value: value, value_label: label(value), changes: socket.assigns.changes + 1)}
  end

  def handle_event("set", %{"town" => value}, socket) do
    value = if value == "", do: nil, else: value
    {:noreply, assign(socket, value: value, value_label: label(value))}
  end

  defp label(nil), do: nil
  defp label(value), do: Enum.find_value(search(""), &(&1.value == value && &1.label))

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.combobox
        id="search-town"
        name="town"
        value={@value}
        value_label={@value_label}
        items={@results}
        on_search="search"
        on_change="changed"
        target={@myself}
        label="Town"
        placeholder="Select a town"
        search_placeholder="Search towns…"
        class="w-[240px]"
      />
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id="search-set-wete"
          phx-click="set"
          phx-value-town="wete"
          phx-target={@myself}
        >
          Choose Wete
        </.button>
        <.button
          variant="outline"
          size="sm"
          id="search-clear"
          phx-click="set"
          phx-value-town=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="search-value" class="font-medium text-foreground">{@value}</span>
        <span id="search-changes" class="sr-only">{@changes}</span>
        <span id="search-searches" class="sr-only">{@searches}</span>
        <span id="search-replies" class="sr-only">{@replies}</span>
        <span id="search-tick" class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Linalolingana kwanza

Sehemu ya kwanza huweka alama kwenye linalolingana kwanza, kwa hiyo Enter hulichukua. Ya pili husubiri vitufe vya mishale.

```elixir
defmodule MyAppWeb.ComboboxAutoHighlight do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col gap-4 p-6">
      <.combobox
        :for={{id, auto} <- [{"highlight-on", true}, {"highlight-off", false}]}
        id={id}
        name={id}
        variant="input"
        auto_highlight={auto}
        label={
          if auto,
            do: "Marks the first match",
            else: "Marks nothing by itself"
        }
        placeholder={
          if auto,
            do: "Marks the first match",
            else: "Marks nothing by itself"
        }
        options={[
          {"Coffee", "coffee"},
          {"Tea", "tea"},
          {"Water", "water"},
          {"Juice", "juice"}
        ]}
      />
    </div>
    """
  end
end
```

### Kichujio chenye chaguo la Yote

Combobox inayochuja kinachoonyeshwa na ukurasa.

```elixir
defmodule MyAppWeb.ComboboxFilter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Combobox

  @towns ~w(Arusha Dodoma Iringa Kigoma Mbeya Morogoro Moshi Mwanza Tabora Tanga)

  def mount(socket), do: {:ok, assign(socket, tick: 0, town: "")}

  def handle_event("change", %{"town" => town}, socket),
    do: {:noreply, assign(socket, town: town)}

  def handle_event("change", _params, socket), do: {:noreply, socket}
  def handle_event("reset", _params, socket), do: {:noreply, assign(socket, town: "")}

  def render(assigns) do
    assigns = assign(assigns, :towns, Enum.map(@towns, &{&1, String.downcase(&1)}))

    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <form
        id="town-form"
        phx-change="change"
        phx-auto-recover="ignore"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.combobox
          id="filter-town"
          name="town"
          value={@town}
          label="Town"
          options={[{"All towns", ""} | @towns]}
        />
        <p class="text-sm text-muted-foreground">
          Chosen on the server:
          <span id="filter-chosen" class="font-medium text-foreground">{inspect(@town)}</span>
        </p>
        <.button id="filter-reset" phx-click="reset" phx-target={@myself} variant="outline">
          Show all
        </.button>
      </form>
    </div>
    """
  end
end
```

### Ndani ya fomu

Ndani ya fomu, yenye ukaguzi.

```elixir
defmodule MyAppWeb.ComboboxForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Combobox
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "order") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  def handle_event("validate", %{"order" => params}, socket) do
    {:noreply,
     assign(socket, form: to_form(params, as: "order", errors: errors(params)), saved: nil)}
  end

  def handle_event("save", %{"order" => params}, socket) do
    # A submit counts every field as used, so every error shows. A combobox
    # with nothing chosen submits nothing, so its key is added.
    params =
      params
      |> Map.reject(fn {key, _} -> String.starts_with?(key, "_unused_") end)
      |> Map.put_new("fruit", "")

    case errors(params) do
      [] ->
        {:noreply, assign(socket, form: to_form(params, as: "order"), saved: params["fruit"])}

      errors ->
        {:noreply, assign(socket, form: to_form(params, as: "order", errors: errors), saved: nil)}
    end
  end

  defp errors(params) do
    if params["fruit"] in [nil, ""], do: [fruit: {"can't be blank", []}], else: []
  end

  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Passion fruit", "passion"},
        {"Pineapple", "pineapple"}
      ])

    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id="order-form"
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field :let={c} field={@form[:name]} label="Name">
          <.input {c} placeholder="Your name" />
        </.field>
        <.field
          :let={c}
          field={@form[:fruit]}
          label="Favourite fruit"
          description="We deliver it every week."
        >
          <.combobox
            {c}
            placeholder="Select a fruit"
            search_placeholder="Search fruits…"
            options={@fruits}
          />
        </.field>
        <.button type="submit">Save</.button>
        <p class="text-sm text-muted-foreground">
          Chosen on the server:
          <span id="order-chosen" class="font-medium text-foreground">{@form[:fruit].value}</span>
          <span id="order-saved" class="sr-only">{@saved}</span>
          <span id="order-tick" class="sr-only">{@tick}</span>
        </p>
      </.form>
    </div>
    """
  end
end
```

### Si sahihi

Kosa la sehemu linaonekana chini ya kitufe na kukiwekea alama.

```elixir
defmodule MyAppWeb.ComboboxInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox
  import MyAppWeb.Components.UI.Field

  defp people do
    [
      {"Amina Juma", "amina"},
      {"Baraka Mushi", "baraka"},
      {"Neema Kileo", "neema"},
      {"Juma Salim", "juma"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.field
        :let={c}
        id="combobox-invalid"
        name="owner"
        label="Owner"
        errors={["Choose who owns this."]}
      >
        <.combobox
          {c}
          placeholder="Choose a person"
          options={people()}
          class="w-full"
        />
      </.field>
    </div>
    """
  end
end
```

### Imezimwa

Combobox isiyoweza kufunguliwa.

```elixir
defmodule MyAppWeb.ComboboxDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  defp people do
    [
      {"Amina Juma", "amina"},
      {"Baraka Mushi", "baraka"},
      {"Neema Kileo", "neema"},
      {"Juma Salim", "juma"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.combobox
        id="combobox-disabled"
        name="owner"
        label="Owner"
        value="amina"
        options={people()}
        disabled
        class="w-full"
      />
    </div>
    """
  end
end
```

### Ndogo

size="sm" kwa zana na mistari.

```elixir
defmodule MyAppWeb.ComboboxSmall do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  defp people do
    [
      {"Amina Juma", "amina"},
      {"Baraka Mushi", "baraka"},
      {"Neema Kileo", "neema"},
      {"Juma Salim", "juma"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.combobox
        id="combobox-small"
        name="owner"
        size="sm"
        label="Owner"
        placeholder="Assign to"
        options={people()}
        class="w-full"
      />
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Orodha na mshale vinafuata mwelekeo.

```elixir
defmodule MyAppWeb.ComboboxRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Combobox

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xs p-6">
      <.combobox
        id="combobox-rtl"
        name="fruit"
        label="Fruit"
        placeholder="Select a fruit"
        class="w-full"
        options={[
          {"Mango", "mango"},
          {"Banana", "banana"},
          {"Orange", "orange"}
        ]}
      />
    </div>
    """
  end
end
```

## Kuhusu

Tabia yake (kufungua, kibodi, sehemu ya kutafuta, kukaa juu ya ukurasa, thamani inayotumwa na fomu) inatoka kwa `ui-combobox` ya UI SDK, ambayo sehemu yake ya kuandika iko ndani ya dirisha dogo; umbo ni la combobox ya shadcn/ui: `popover` inayofunguliwa na kitufe, ikiwa na `command` ndani (sehemu ya kutafuta juu ya orodha).

Machaguo yasiyobadilika huchujwa kwenye kivinjari:

```heex
<.combobox id="fruit" name="fruit" label="Tunda"
  options={[{"Tufaha", "apple"}, {"Ndizi", "banana"}]} />
```

Ukiweka `on_search`, seva ndiyo inayotafuta. Kila swali hutumwa baada ya `debounce` ms bila kuandika, kama `%{"id" => id, "q" => swali, "seq" => n}`. Seva hujibu kwa kuweka `items` yenye `seq` ileile; jibu lililo la zamani kuliko lile lililokwisha onyeshwa hutupwa, kwa hiyo orodha huishia kwenye matokeo ya swali la mwisho lililoandikwa:

```heex
<.combobox id="person" field={@form[:person]} on_search="search"
  items={@results} value_label={@person_label} />
```

```elixir
def handle_event("search", %{"q" => q, "seq" => seq}, socket) do
  {:noreply, assign(socket, :results, %{seq: seq, items: People.search(q)})}
end
```

`items` ni `%{seq: n, items: [...]}`, au orodha ya kawaida kwa matokeo ya kwanza. Kila kipengee ni `{label, value}` au ramani yenye `:label` na `:value`. Thamani ambayo kipengee chake hakimo kwenye matokeo ya sasa huonyesha `value_label`.

`options` hupokea kile ambacho `Phoenix.HTML.Form.options_for_select/2` hupokea, pamoja na makundi. Thamani hulinganishwa kama maandishi. Chaguo lenye thamani `""` (`{"Zote", ""}`) ni chaguo kama mengine, kama kwenye `select`. Ukiweka `multiple`, thamani ni orodha, kuchagua chaguo hukiwasha au kukizima na orodha hubaki wazi, na fomu hupokea `name[]`.

Ndani ya fomu, tumia `field={@form[:fruit]}`, au weka combobox ndani ya `<.field>` na usambaze sifa zake. Combobox ni kipengele kinachoshiriki katika fomu, kwa hiyo `phx-change` na kutuma fomu hupokea thamani yake bila hook; maandishi yanayoandikwa kwenye sehemu ya kutafuta hayafiki `phx-change`. Ukiweka `on_change`, seva pia hupokea `%{"id" => id, "value" => value}`.

Seva ndiyo inayomiliki thamani. `value` mpya hufika kwenye ukurasa ulio wazi kupitia `data-moja-value` na hairudishwi kwa seva. Sehemu ya ndani huchorwa mara moja kisha huachiwa UI SDK (`phx-update="ignore"`), kwa hiyo swali lililoandikwa, orodha iliyo wazi na kitovu hubaki baada ya kila sasisho. Makosa na maelezo hufika kwenye kitufe kupitia `data-moja-invalid` na `data-moja-describedby`, bila kuchorwa upya. `options`, maandishi, `name`, `multiple` au `disabled` yakibadilika, kitambulisho cha kifuniko hubadilika na combobox huchorwa upya.

`form/3` ya `Phoenix.LiveViewTest` haioni combobox, kwa sababu ni kipengele maalum (custom element). Tuma thamani yake kwa `MojaUI.Test.change_value/4`.

### Kuandikia moja kwa moja

`variant="input"` huweka sehemu ya maandishi kwenye ukurasa, kama `ComboboxInput` ya shadcn/ui; orodha hufunguka chini yake mtu anapoandika. Ukiwa na `multiple`, kila chaguo ni kibandiko ndani ya sehemu: mishale hufikia vibandiko, na `Backspace` kwenye sehemu tupu huondoa cha mwisho. Slot ya `:leading` hushika alama kabla ya maandishi.

`clearable` huongeza kitufe cha kuondoa chaguo kwa maumbo yote mawili. La kwanza linalolingana huangazwa mtu anapoandika, kwa hiyo `Enter` hulichukua; `auto_highlight={false}` huachia vitufe vya mishale.

### Chaguo zenye zaidi ya maandishi

Slot ya `:item` huchora kila chaguo, na hupewa ulichotoa kwa chaguo hilo, kwa hiyo ramani inaweza kubeba zaidi ya jina na thamani. Jina bado ndilo linaloonyeshwa na kulinganishwa na maandishi; `keywords` kwenye ramani huongeza maneno mengine yanayolingana. Matokeo ya utafutaji wa seva huonyesha jina lake tu.

## Marejeo ya API

### `<.combobox>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kipengele cha combobox. `<label for>` yenye kitambulisho hiki huipa jina. Kitambulisho cha kifuniko hutokana nacho; kitufe ni `<id>-trigger`. |
| `field` | `Phoenix.HTML.FormField` | `nil` | Sehemu ya fomu (`@form[:person]`): hutoa jina, thamani na makosa. |
| `name` | `string` | `nil` | Jina ambalo thamani hutumwa nalo. |
| `value` | `any` | `nil` | Thamani iliyochaguliwa: maandishi au atomu, `nil` kama hakuna; orodha ukiweka `multiple`. |
| `value_label` | `string` | `nil` | Jina la `value` pale kipengee chake hakimo kwenye `options` wala `items`. |
| `options` | `list` | `[]` | Machaguo yanayochujwa kwenye kivinjari, kama `Phoenix.HTML.Form.options_for_select/2` inavyoyapokea. |
| `items` | `any` | `nil` | Matokeo ya seva: `%{seq: n, items: [...]}` yenye `seq` ya utafutaji inaoujibu, au orodha kwa matokeo ya kwanza. Vipengee ni `{label, value}` au ramani. |
| `on_search` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "q" => swali, "seq" => n}`. Ukiiweka, seva huchuja na kivinjari hakichuji. |
| `debounce` | `integer` | `250` | Milisekunde bila kuandika kabla ya kutafuta. Chaguo-msingi ni 250. |
| `placeholder` | `string` | `nil` | Huonyeshwa kwenye kitufe wakati hakuna kilichochaguliwa. Chaguo-msingi ni "Chagua chaguo" kwa lugha ya ukurasa. |
| `search_placeholder` | `string` | `nil` | Huonyeshwa kwenye sehemu tupu ya kutafuta. Chaguo-msingi ni "Tafuta…" kwa lugha ya ukurasa. |
| `empty_text` | `string` | `nil` | Huonyeshwa pale hakuna kinacholingana. Chaguo-msingi ni "Hakuna matokeo" kwa lugha ya ukurasa. |
| `label` | `string` | `nil` | Jina linalosomwa na visoma skrini, halionyeshwi. Liache ikiwa `<label for>` inayoonekana tayari inaipa jina. |
| `variant` | `"button" \| "input"` | `"button"` | `button` hufungua utafutaji, `input` ni sehemu inayoandikiwa kwenye ukurasa. |
| `size` | `"default" \| "sm"` | `"default"` | `default` (urefu wa 36 px) au `sm` (32 px). |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | ukingo ambapo orodha hufunguka: `top`, `right`, `bottom` (kawaida) au `left`. Hugeuka upande wa pili nafasi ikikosekana. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | jinsi inavyojipanga kwenye ukingo huo: `start` (kawaida), `center` au `end`. |
| `clearable` | `boolean` | `false` | Huongeza kitufe cha kuondoa chaguo. |
| `auto_highlight` | `boolean` | `true` | Huangaza la kwanza linalolingana mtu anapoandika, ili `Enter` ilichukue. |
| `separators` | `boolean` | `false` | Mstari kati ya makundi. |
| `multiple` | `boolean` | `false` | Thamani kadhaa; thamani ni orodha. |
| `disabled` | `boolean` | `false` | Huzima kidhibiti: hakipati kitovu wala hakibadiliki, na thamani yake haitumwi. |
| `required` | `boolean` | `false` | Fomu haitumwi mpaka kitu kichaguliwe. |
| `aria-describedby` | `string` | `nil` | Vitambulisho vya maandishi yanayoeleza combobox (`<.field>` huvitoa). |
| `aria-invalid` | `any` | `nil` | `"true"` wakati kosa linaonyeshwa (`<.field>` huitoa). |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change` na `on_search`. |
| `class` | `any` | `nil` | Huunganishwa na madarasa ya kitufe au sehemu ya maandishi. |
| `content_class` | `any` | `nil` | Huunganishwa na madarasa ya dirisha dogo. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `item` |  | Huchora chaguo, unalopewa kwa `:let` kama ulivyolitoa. Si kwa utafutaji wa seva. |
| `leading` |  | Kabla ya maandishi ya `variant="input"`, kama vile alama. |

## Kibodi

Mtindo: Combobox

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space`, `ArrowDown` | Kwenye kitufe: hufungua orodha na kupeleka kitovu kwenye sehemu ya kutafuta |
| Herufi | Kwenye sehemu ya kutafuta: huchuja orodha, au hutafuta kwenye seva |
| `ArrowDown`, `ArrowUp` | Kwenye sehemu ya kutafuta: huangaza chaguo linalofuata au lililotangulia; kitovu hubaki kwenye sehemu hiyo |
| `Home`, `End` | Kwenye sehemu ya kutafuta: huangaza chaguo la kwanza au la mwisho |
| `Enter` | Kwenye sehemu ya kutafuta: huchagua chaguo lililoangazwa, hufunga orodha na kurudisha kitovu kwenye kitufe |
| `Escape` | Hufunga orodha bila kuchagua na kurudisha kitovu kwenye kitufe |
| `Tab` | Hufunga orodha bila kuchagua na kupeleka kitovu mbele |
| `Backspace` | Kwenye sehemu tupu ya `variant="input"` yenye `multiple`: huondoa chaguo la mwisho |
| `ArrowLeft`, `ArrowRight` | Kwenye sehemu hiyo: huhama kati ya maandishi na vibandiko |
