# Toolbar

Fomu ya safu moja ya kuchuja, yenye utafutaji, vitufe vya kipindi, vitendo na dirisha la vichujio vingine.

```elixir
defmodule MyAppWeb.ToolbarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Select
  import MyAppWeb.Components.UI.Toolbar
  import MyAppWeb.Components.UI.Segmented

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, q: "", status: nil, range: "7")}

  @impl true
  def handle_event("filter", params, socket) do
    {:noreply,
     assign(socket,
       q: get_in(params, ["filters", "q"]) || "",
       status: blank(get_in(params, ["filters", "status"]))
     )}
  end

  def handle_event("clear", _params, socket), do: {:noreply, assign(socket, q: "", status: nil)}
  def handle_event("range", %{"value" => v}, socket), do: {:noreply, assign(socket, :range, v)}

  defp blank(""), do: nil
  defp blank(v), do: v

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        form: to_form(%{}, as: :filters),
        statuses: [
          {"Paid", "paid"},
          {"Overdue", "overdue"}
        ],
        ranges: [
          %{value: "7", label: "7D"},
          %{value: "30", label: "30D"}
        ]
      )

    ~H"""
    <div id={@id} class="p-6">
      <.toolbar
        for={@form}
        id="basic-toolbar"
        phx-change="filter"
        phx-target={@myself}
        active={@q != "" or @status != nil}
        on_clear="clear"
        target={@myself}
      >
        <.toolbar_search
          id="basic-q"
          name="filters[q]"
          value={@q}
          label="Search invoices"
          placeholder="Search invoices"
          on_clear="clear"
          target={@myself}
          phx-debounce="100"
        />
        <div class="w-44">
          <.select
            id="basic-status"
            name="filters[status]"
            value={@status}
            label="Status"
            placeholder="All statuses"
            options={@statuses}
          />
        </div>
        <:range>
          <.range_buttons
            label="Range"
            items={@ranges}
            value={@range}
            on_change="range"
            target={@myself}
          />
        </:range>
        <:actions>
          <.button variant="outline" type="button">Export</.button>
        </:actions>
      </.toolbar>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add toolbar
```

## Matumizi

```heex
<.toolbar for={@form} id="invoices" phx-change="filter">
  <.toolbar_search id="q" name="filters[q]" label="Tafuta ankara" />
</.toolbar>
```

## Muundo

```text
toolbar
├── toolbar_search
├── (vichujio vyako)
├── range
├── more
└── actions
```

## Vichujio vilivyowashwa

Weka `active` kichujio chochote kikiwashwa, na toa `on_clear`, ili kuwe na njia moja ya kurudi kwenye orodha kamili.

## Mifano

### Utafutaji tu

Kisanduku cha utafutaji kinachochuja orodha inayochorwa na seva.

```elixir
defmodule MyAppWeb.ToolbarSearch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toolbar

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:q, fn -> "" end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3">
      <.toolbar
        for={to_form(%{}, as: :f)}
        id={"#{@id}-bar"}
        phx-change="filter"
        phx-target={@myself}
        active={@q != ""}
        on_clear="clear"
        target={@myself}
      >
        <.toolbar_search
          id={"#{@id}-q"}
          name="f[q]"
          value={@q}
          label="Search towns"
          placeholder="Search towns"
          on_clear="clear"
          target={@myself}
        />
      </.toolbar>
      <div role="status">
        <ul class="grid gap-1 text-sm">
          <li :for={
            town <-
              Enum.filter(
                ["Arusha", "Dodoma", "Mbeya", "Morogoro", "Mwanza", "Tanga"],
                &String.contains?(String.downcase(&1), String.downcase(@q))
              )
          }>
            {town}
          </li>
        </ul>
      </div>
    </div>
    """
  end

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, :q, get_in(params, ["f", "q"]) || "")}

  def handle_event("clear", _params, socket), do: {:noreply, assign(socket, :q, "")}
end
```

### Vichujio zaidi kwenye dirisha

Vichujio vya ziada vilivyokunjwa ndani ya kitufe cha Zaidi chenye hesabu yake.

```elixir
defmodule MyAppWeb.ToolbarMore do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Segmented, only: [range_buttons: 1]
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Toolbar

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, q: "", owner: "", city: "")}

  @impl true
  def handle_event("filter", %{"filters" => f}, socket) do
    {:noreply, assign(socket, q: f["q"] || "", owner: f["owner"] || "", city: f["city"] || "")}
  end

  def handle_event("clear", _params, socket),
    do: {:noreply, assign(socket, q: "", owner: "", city: "")}

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        form: to_form(%{}, as: :filters),
        more_count: Enum.count([assigns.owner, assigns.city], &(&1 != ""))
      )

    ~H"""
    <div id={@id} class="p-6">
      <.toolbar
        for={@form}
        id="more-toolbar"
        phx-change="filter"
        phx-target={@myself}
        more_count={@more_count}
        active={@more_count > 0 or @q != ""}
        on_clear="clear"
        target={@myself}
      >
        <.toolbar_search
          id="more-q"
          name="filters[q]"
          value={@q}
          label="Search accounts"
          placeholder="Search accounts"
        />
        <:range>
          <.range_buttons
            label="Range"
            items={[
              %{value: "7", label: "7D"},
              %{value: "30", label: "30D"}
            ]}
            value="7"
          />
        </:range>
        <:actions>
          <.button variant="outline" type="button">Export</.button>
        </:actions>
        <:more>
          <div class="grid gap-2">
            <.label for="more-owner">Owner</.label>
            <.input id="more-owner" name="filters[owner]" value={@owner} />
          </div>
          <div class="grid gap-2">
            <.label for="more-city">City</.label>
            <.input id="more-city" name="filters[city]" value={@city} />
          </div>
        </:more>
      </.toolbar>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu. Dirisha la "vichujio zaidi" ni `dialog`, kwa hiyo ukurasa unaolitumia unahitaji `import "moja_ui/dialog"`.

```heex
<.toolbar for={@filter_form} id="account-filters" phx-change="filter" active={@filtered?}>
  <.toolbar_search name="filters[q]" value={@q} label="Tafuta akaunti" />
  <:actions><.button variant="outline">Hamisha</.button></:actions>
</.toolbar>
```

Safu haionyeshi majina ya sehemu; kila kidhibiti kina jina kwa teknolojia saidizi. `:range` ni kikundi cha vitufe baada ya vichujio, `active` huonyesha kitufe cha "Futa vichujio" kinachotuma `on_clear`, na `:actions` ni vitufe mwishoni mwa safu. `:more` ni vichujio visivyotosha kwenye safu: vinafunguka kwenye `dialog` kutoka kitufe cha "Vichujio", ndani ya fomu ileile, na `more_count` huonyeshwa kwenye kitufe.

`toolbar_search/1` ni sehemu ya utafutaji: kioo cha kukuza, sehemu ya maandishi na, ikiwa na maandishi, kitufe cha kufuta kinachotuma `on_clear`.

## Marejeo ya API

### `<.toolbar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `any` | `—` | data ya fomu, kama kwa `Phoenix.Component.form/1`. |
| `id` (Inahitajika) | `string` | `—` | kitambulisho cha fomu. Sehemu zake huchukua vitambulisho kutoka hapa. |
| `active` | `boolean` | `false` | kama kichujio chochote kimewekwa. Kitufe cha kufuta kinaonekana hapo tu. |
| `more_count` | `integer` | `0` | vichujio vingapi vya `:more` vimewekwa, huonyeshwa kwenye kitufe cha Vichujio. |
| `on_clear` | `any` | `nil` | jina la tukio au `%JS{}` linalotumwa na kitufe cha kufuta. |
| `clear_label` | `string` | `nil` | jina la kitufe cha kufuta. Kawaida ni "Futa vichujio". |
| `target` | `any` | `nil` | `phx-target` ya `on_clear`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye fomu: `phx-change`, na `phx-submit`, ambayo kawaida ni tukio lilelile. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vichujio. |
| `range` |  | kikundi cha vitufe vya kipindi baada ya vichujio. |
| `actions` |  | vitufe mwishoni mwa safu. |
| `more` |  | vichujio visivyotosha kwenye safu, vinafunguka kwenye dirisha. |

### `<.toolbar_search>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | kitambulisho cha sehemu. |
| `name` (Inahitajika) | `string` | `—` | jina la sehemu. |
| `value` | `string` | `""` | maandishi ya sasa. |
| `label` (Inahitajika) | `string` | `—` | jina kwa teknolojia saidizi. Linahitajika. |
| `placeholder` | `string` | `nil` | maandishi ya kielekezi. |
| `on_clear` | `any` | `nil` | jina la tukio au `%JS{}` la kitufe cha kufuta. |
| `clear_label` | `string` | `nil` | jina la kitufe cha kufuta. Kawaida ni "Futa utafutaji". |
| `target` | `any` | `nil` | `phx-target` ya `on_clear`. |
| `class` | `any` | `nil` | madarasa ya ziada, kwenye kifungashio. |
| `rest` | `global` | `—` | sifa nyingine: `phx-debounce`, `phx-throttle`, `autocomplete`. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. `Tab` huhama kati ya vidhibiti; dirisha la "Vichujio" hufuata vitufe vya `dialog`.
