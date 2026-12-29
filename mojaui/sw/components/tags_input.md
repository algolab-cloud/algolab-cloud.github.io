# Tags Input

Sehemu ya orodha ya lebo: ongeza kwa Enter, koma au orodha iliyobandikwa, ondoa kwa kitufe au Backspace, kwa kikomo na mapendekezo ya seva.

```elixir
defmodule MyAppWeb.TagsInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-topics"}>Topics</.label>
        <.tags_input
          id={"#{@id}-topics"}
          name="topics"
          value={["Water", "Roads"]}
          placeholder="Add a topic"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-off"}>Disabled</.label>
        <.tags_input id={"#{@id}-off"} name="off" value={["Schools"]} disabled />
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add tags_input
```

## Matumizi

```heex
<.tags_input id="labels" name="labels" value={["haraka"]} aria-label="Lebo" />
```

## Thamani

Fomu inapokea orodha. Weka `max` kusimama baada ya idadi fulani ya lebo, na ukague orodha tena kwenye seva.

## Mifano

### Zisizozidi tatu

Idadi ya juu ya lebo.

```elixir
defmodule MyAppWeb.TagsInputLimit do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-days"}>Market days</.label>
      <.tags_input
        id={"#{@id}-days"}
        name="days"
        max={3}
        placeholder="Such as Monday"
      />
      <p class="text-sm text-muted-foreground">Up to three.</p>
    </div>
    """
  end
end
```

### Mapendekezo kutoka kwa seva

Seva inapendekeza unapoandika.

```elixir
defmodule MyAppWeb.TagsInputSuggestions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, typed: "")}

  @impl true
  def handle_event("search", %{"q" => query}, socket) do
    {:noreply, assign(socket, :typed, query)}
  end

  defp suggestions(query) do
    [
      "Maize",
      "Rice",
      "Beans",
      "Cassava",
      "Bananas"
    ]
    |> Enum.filter(&String.contains?(String.downcase(&1), String.downcase(query)))
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-crops"}>Crops</.label>
      <.tags_input
        id={"#{@id}-crops"}
        name="crops"
        suggestions={suggestions(@typed)}
        on_search="search"
        target={@myself}
      />
    </div>
    """
  end
end
```

### Ndani ya fomu

Lebo zinatumwa na fomu na kukaguliwa na seva.

```elixir
defmodule MyAppWeb.TagsInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, saved: nil, form: to_form(%{"tags" => []}, as: "post"))}
  end

  @impl true
  def handle_event("validate", %{"post" => params}, socket) do
    {:noreply, assign(socket, saved: nil, form: changed_form(params))}
  end

  def handle_event("save", %{"post" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    saved = if errors(params) == [], do: tags(params)

    {:noreply, assign(socket, saved: saved, form: changed_form(params))}
  end

  defp changed_form(params),
    do: to_form(%{"tags" => tags(params)}, as: "post", errors: shown_errors(params))

  # The list arrives with one empty string when there is no tag.
  defp tags(params), do: params |> Map.get("tags", []) |> Enum.reject(&(&1 == ""))

  defp errors(params) do
    if tags(params) == [], do: [tags: {"can't be blank", []}], else: []
  end

  # An error shows only once the field has been used.
  defp shown_errors(%{"_unused_tags" => _}), do: []
  defp shown_errors(params), do: errors(params)

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.field
          :let={c}
          field={@form[:tags]}
          label="Topics"
          description="Enter or a comma adds one."
        >
          <.tags_input {c} max={5} />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Saved: {Enum.join(@saved, ", ")}
        </p>
      </.form>
    </div>
    """
  end
end
```

### Thamani iliyowekwa na seva

Seva inaweka lebo.

```elixir
defmodule MyAppWeb.TagsInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: [], changes: 0)}

  @impl true
  def handle_event("set", %{"tags" => tags}, socket) do
    {:noreply, assign(socket, :value, String.split(tags, ",", trim: true))}
  end

  # phx-change on the form: the person's adding and removing.
  def handle_event("changed", %{"topics" => tags}, socket) do
    {:noreply,
     assign(socket,
       value: Enum.reject(tags, &(&1 == "")),
       changes: socket.assigns.changes + 1
     )}
  end

  def handle_event("changed", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label for={"#{@id}-topics"}>Topics</.label>
        <.tags_input id={"#{@id}-topics"} name="topics" value={@value} />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-tags="A,B"
          phx-target={@myself}
        >
          Set to A and B
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-tags=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} class="font-medium text-foreground">{Enum.join(@value, ", ")}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Mionekano

Mionekano ya sehemu ya kuandika, na lebo zinazosogea mahali pake.

```elixir
defmodule MyAppWeb.TagsInputLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TagsInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.tags_input
          id={"#{@id}-filled"}
          name="filled"
          variant="filled"
          animate
          value={[
            "Water",
            "Roads",
            "Schools"
          ]}
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.tags_input
          id={"#{@id}-underline"}
          name="underline"
          variant="underline"
          animate
          value={["Water"]}
        />
      </div>
    </div>
    """
  end
end
```

## Kuhusu

HTML pamoja na hook yetu (`.TagsInput`) iliyo ndani ya faili ya kijenzi, bila UI SDK. Hakuna mtindo wa APG kwa hiki. Umbo ni la `input`, na hukua lebo zinapojaa mstari.

```heex
<.field :let={c} field={@form[:tags]} label="Mada">
  <.tags_input {c} max={5} />
</.field>
```

`variant` (`outline`, `filled`, `underline`) na `size` (`sm`, `default`, `lg`) ni zile za `input`. Ukiweka `animate` lebo mpya inapanda mahali pake, na moja ikiondolewa nyingine zinasogea kuziba pengo.

### Kuongeza na kuondoa

`Enter` au koma huongeza neno lililoandikwa. Maandishi yaliyobandikwa yenye koma, nukta-mkato, tabo au mistari mipya hugawanywa kuwa lebo kadhaa. Kilichoandikwa bado wakati wa kutoka kwenye sehemu nacho huongezwa. Neno ambalo tayari lipo (kwa herufi zozote) hukataliwa, na pia lililozidi `max`; sehemu husema kwa nini.

Lebo huondolewa kwa kitufe chake, au ya mwisho kwa `Backspace` kwenye sehemu tupu.

### Fomu inatuma nini

Orodha ya kawaida chini ya `name[]`, kwa hiyo uga `post[tags]` hufika kama `%{"post" => %{"tags" => ["a", "b"]}}`. Bila lebo hutuma `[""]`, kama vikundi vya visanduku vya Phoenix; `Ecto.Changeset.cast/4` hufanya hiyo kuwa orodha tupu.

### Mapendekezo

`suggestions` huchora safu ya vitufe chini ya sehemu; lililokwisha chaguliwa hufichwa. Ili seva itafute mtu anapoandika, weka `on_search`: hupokea `%{"id" => id, "q" => text}` na seva hujibu kwa kuweka `suggestions` nyingine.

### Seva ndiyo inayomiliki thamani

`value` (au thamani ya uga wa fomu) hufika kupitia `data-moja-value`. Lebo zilizoongezwa kwenye kivinjari hubaki baada ya viraka; hubadilishwa tu orodha ya seva inapobadilika. Kuandika orodha ya seva hakutumi tukio.

## Marejeo ya API

### `<.tags_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu ya kuandika, ili `<label for>` iipe jina. Kipengele cha hook ni `"#{id}-root"`. |
| `name` | `string` | `—` | orodha hutumwa chini ya jina hili pamoja na `[]`. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | lebo ambazo seva inazo: orodha ya maandishi. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:tags]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `max` | `integer` | `nil` | idadi kubwa ya lebo inayoruhusiwa, au `nil` bila kikomo. |
| `suggestions` | `list` | `[]` | maneno yanayotolewa kama vitufe chini ya sehemu. |
| `on_search` | `any` | `nil` | jina la tukio au `%JS{}`, hutumwa mtu anapoandika. |
| `target` | `any` | `nil` | `phx-target` ya `on_search`. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | urefu wa chini kabisa wa umbo: px 36 (`default`), px 32 (`sm`) au px 40 (`lg`). |
| `animate` | `boolean` | `false` | lebo mpya inapanda mahali pake, na nyingine zinasogea moja ikiondolewa. |
| `disabled` | `boolean` | `false` | huzima sehemu, vitufe na thamani inayotumwa. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya kisanduku, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa zinazopelekwa kwenye sehemu ya kuandika: `placeholder`, `maxlength` (ya lebo moja), `aria-*`. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `,` | Huongeza neno lililoandikwa kuwa lebo; `Enter` kwenye sehemu tupu hutuma fomu |
| `Backspace` | Kwenye sehemu tupu, huondoa lebo ya mwisho |
| `Tab`, `Shift+Tab` | Huhama kati ya sehemu, vitufe vya kuondoa na mapendekezo |
| `Enter`, `Space`, `Backspace`, `Delete` | Kwenye kitufe cha kuondoa, huondoa lebo hiyo |
