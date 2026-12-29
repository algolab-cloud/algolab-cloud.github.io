# Checkbox

Kisanduku cha kuteua asilia katika umbo la shadcn, chenye id, jina, hali na hali ya kosa kutoka kwa uga wa fomu.

```elixir
defmodule MyAppWeb.CheckboxBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="flex items-center gap-3">
        <.checkbox id={"#{@id}-terms"} name="terms" />
        <.label for={"#{@id}-terms"}>Accept terms and conditions</.label>
      </div>
      <div class="flex items-center gap-3">
        <.checkbox id={"#{@id}-news"} name="news" checked />
        <.label for={"#{@id}-news"}>Send me the newsletter</.label>
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add checkbox
```

## Matumizi

```heex
<.field :let={c} id="news" name="news" orientation="horizontal" label="Nitumie habari">
  <.checkbox {c} />
</.field>
```

Kikiwa hakina alama, kisanduku kimoja hutuma `"false"`, kwa hiyo sehemu ipo kila wakati.

## Ufikikaji

Kila kisanduku kiwe na lebo, au `aria-label` kwenye jedwali. `Space` huweka alama.

## Checkbox au switch

`checkbox` huchaguliwa kisha hutumwa. `switch` hufanya kazi mara moja.

## Mifano

### Alama kwenye seva

Seva inashikilia hali na kusoma kila badiliko.

```elixir
defmodule MyAppWeb.CheckboxCheckedState do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def mount(socket), do: {:ok, assign(socket, tick: 0, on: true)}

  def handle_event("toggle", params, socket),
    do: {:noreply, assign(socket, :on, params["on"] == "true")}

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-3 p-6">
      <form
        id="checkbox-checked-form"
        phx-change="toggle"
        phx-target={@myself}
        class="flex items-center gap-3"
      >
        <.checkbox id="checkbox-checked" name="on" checked={@on} />
        <.label for="checkbox-checked">
          Accept calls outside working hours
        </.label>
      </form>
      <p role="status" class="text-sm text-muted-foreground">
        {if @on,
          do: "The server sees it ticked.",
          else: "The server sees it empty."}
      </p>
    </div>
    """
  end
end
```

### Na maelezo

Mstari chini ya lebo unaeleza kinachotokea ukiweka alama.

```elixir
defmodule MyAppWeb.CheckboxDescription do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="checkbox-description"
        orientation="horizontal"
        label="Weekly summary"
        description="We email you the week's calls every Monday."
      >
        <.checkbox {c} name="checkbox-description" checked />
      </.field>
    </div>
    """
  end
end
```

### Si sahihi

Kisanduku na ujumbe vinaonyesha kinachohitaji kurekebishwa.

```elixir
defmodule MyAppWeb.CheckboxInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="checkbox-invalid"
        orientation="horizontal"
        label="Confirm the address is correct"
        errors={["Tick this box to continue."]}
      >
        <.checkbox {c} name="checkbox-invalid" />
      </.field>
    </div>
    """
  end
end
```

### Imezimwa

Visanduku visivyoweza kubadilishwa.

```elixir
defmodule MyAppWeb.CheckboxDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="group flex items-center gap-3" data-disabled="true">
        <.checkbox id={"#{@id}-off"} disabled />
        <.label for={"#{@id}-off"}>Not available</.label>
      </div>
      <div class="group flex items-center gap-3" data-disabled="true">
        <.checkbox id={"#{@id}-on"} disabled checked />
        <.label for={"#{@id}-on"}>Always on</.label>
      </div>
    </div>
    """
  end
end
```

### Hali ya kati

Hali ya tatu kwa "baadhi ya vipengee".

```elixir
defmodule MyAppWeb.CheckboxIndeterminate do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  @rows ~w(mon tue wed)

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:picked, fn -> MapSet.new(["tue"]) end)}
  end

  # The server owns the state: "all" is on when every row is, off when none is,
  # and indeterminate in between.
  def handle_event("toggle_all", _params, socket) do
    picked =
      if MapSet.size(socket.assigns.picked) == length(@rows),
        do: MapSet.new(),
        else: MapSet.new(@rows)

    {:noreply, assign(socket, :picked, picked)}
  end

  def handle_event("toggle", %{"row" => row}, socket) do
    picked = socket.assigns.picked

    picked =
      if MapSet.member?(picked, row),
        do: MapSet.delete(picked, row),
        else: MapSet.put(picked, row)

    {:noreply, assign(socket, :picked, picked)}
  end

  def render(assigns) do
    count = MapSet.size(assigns.picked)

    assigns =
      assigns
      |> assign(:rows, [
        {"mon", "Monday"},
        {"tue", "Tuesday"},
        {"wed", "Wednesday"}
      ])
      |> assign(:all?, count == length(@rows))
      |> assign(:some?, count > 0 and count < length(@rows))

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-3">
      <div class="flex items-center gap-3">
        <.checkbox
          id={"#{@id}-all"}
          checked={@all?}
          indeterminate={@some?}
          phx-click="toggle_all"
          phx-target={@myself}
        />
        <.label for={"#{@id}-all"}>All days</.label>
      </div>
      <div :for={{row, name} <- @rows} class="ms-7 flex items-center gap-3">
        <.checkbox
          id={"#{@id}-#{row}"}
          checked={MapSet.member?(@picked, row)}
          phx-click="toggle"
          phx-value-row={row}
          phx-target={@myself}
        />
        <.label for={"#{@id}-#{row}"}>{name}</.label>
      </div>
    </div>
    """
  end
end
```

### Kikundi

Visanduku kadhaa chini ya kichwa kimoja, vinavyotumwa kama orodha.

```elixir
defmodule MyAppWeb.CheckboxGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <fieldset class="grid gap-3">
        <legend class="mb-3 text-sm font-medium">Tell me about</legend>
        <div
          :for={
            {value, label} <- [
              {"missed", "Missed calls"},
              {"voicemail", "Voice messages"},
              {"billing", "Bills and receipts"}
            ]
          }
          class="flex items-center gap-3"
        >
          <.checkbox
            id={"checkbox-group-" <> value}
            name="about[]"
            value={value}
            checked={value != "billing"}
          />
          <.label for={"checkbox-group-" <> value}>{label}</.label>
        </div>
      </fieldset>
    </div>
    """
  end
end
```

### Ndani ya jedwali

Mistari huchaguliwa kwa kisanduku chake na kimoja cha yote.

```elixir
defmodule MyAppWeb.CheckboxTable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Table

  def mount(socket), do: {:ok, assign(socket, tick: 0, picked: MapSet.new(["1"]))}

  def handle_event("pick", %{"row" => id}, socket) do
    picked = socket.assigns.picked

    picked =
      if MapSet.member?(picked, id), do: MapSet.delete(picked, id), else: MapSet.put(picked, id)

    {:noreply, assign(socket, :picked, picked)}
  end

  def handle_event("all", _params, socket) do
    picked = if MapSet.size(socket.assigns.picked) == 3, do: [], else: ["1", "2", "3"]
    {:noreply, assign(socket, :picked, MapSet.new(picked))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.table>
        <.table_header>
          <.table_row>
            <.table_head class="w-8">
              <.checkbox
                id="checkbox-table-all"
                aria-label="Select all rows"
                checked={MapSet.size(@picked) == 3}
                indeterminate={MapSet.size(@picked) in 1..2}
                phx-click="all"
                phx-target={@myself}
              />
            </.table_head>
            <.table_head>Name</.table_head>
            <.table_head>Branch</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row
            :for={
              {id, name, branch} <- [
                {"1", "Amina Juma", "Central"},
                {"2", "Baraka Mushi", "North"},
                {"3", "Neema Kileo", "South"}
              ]
            }
            data-state={MapSet.member?(@picked, id) && "selected"}
          >
            <.table_cell>
              <.checkbox
                id={"checkbox-table-" <> id}
                aria-label={gettext("Select %{name}", name: name)}
                checked={MapSet.member?(@picked, id)}
                phx-click="pick"
                phx-value-row={id}
                phx-target={@myself}
              />
            </.table_cell>
            <.table_cell class="font-medium">{name}</.table_cell>
            <.table_cell>{branch}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

### Ndani ya uga

Lebo, maelezo na kosa kutoka field.

```elixir
defmodule MyAppWeb.CheckboxWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    assigns = assign(assigns, :errors, ["You must accept the terms."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-news"}
        orientation="horizontal"
        label="Send me the newsletter"
        description="One short email a month. Leave any time."
      >
        <.checkbox {c} name="news" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-terms"}
        orientation="horizontal"
        label="Accept terms and conditions"
        description="You can read them at any time."
        errors={@errors}
      >
        <.checkbox {c} name="terms" />
      </.field>
    </div>
    """
  end
end
```

### Ukubwa, alama na rangi

Ukubwa tatu, tiki au msalaba, na rangi inayosema chaguo linafanya nini.

```elixir
defmodule MyAppWeb.CheckboxSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <div class="flex items-center gap-2">
        <.checkbox id={"#{@id}-small"} name="small" size="sm" checked />
        <.label for={"#{@id}-small"} class="text-xs">Small</.label>
      </div>
      <div class="flex items-center gap-2">
        <.checkbox id={"#{@id}-done"} name="done" tone="success" checked />
        <.label for={"#{@id}-done"}>Order delivered</.label>
      </div>
      <div class="flex items-center gap-2.5">
        <.checkbox
          id={"#{@id}-delete"}
          name="delete"
          size="lg"
          tone="destructive"
          mark="x"
          checked
        />
        <.label for={"#{@id}-delete"} class="text-base">
          Delete the draft
        </.label>
      </div>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Kisanduku kinaanzia upande wa kulia.

```elixir
defmodule MyAppWeb.CheckboxRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.field
        :let={c}
        id="checkbox-rtl"
        orientation="horizontal"
        label="Remember me"
        description="Stay signed in on this device."
      >
        <.checkbox {c} name="checkbox-rtl" />
      </.field>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Kinatoa `<input type="checkbox">` asilia, kwa hiyo `Space` kinakibadilisha, fomu inakituma, na kisoma-skrini kinakitangaza bila msaada wowote. Alama ya tiki ni aikoni ya Lucide `check` ambayo CSS inaionyesha kisanduku kikiwa `:checked` (`peer-checked:`).

Umbo ni la shadcn: `size-4 rounded-xs border border-input shadow-xs`, na `bg-primary` pamoja na tiki kikiwa kimewashwa.

`size` ni `sm` (px 14), `default` (px 16) au `lg` (px 20). `mark` ni alama ya ndani, `check` au `x`; inachorwa kama mstari kisanduku kinapoteuliwa. `tone` ni rangi kikiteuliwa: `primary`, `success` kwa jambo lililokamilika, au `destructive` kwa kitu kitakachofutwa.

Ukiweka `field={@form[:terms]}`, id, jina na hali vinatoka kwenye uga wa fomu. Uga wa kweli/siyo kweli hutuma `"false"` kutoka kwa input iliyofichwa kwanza, kwa hiyo kisanduku ambacho hakijateuliwa bado kinamfikia seva, kama `<.input type="checkbox">` ya Phoenix. Ndani ya `<.field>` lebo, maelezo na maandishi ya kosa vinaunganishwa kwa ajili yako:

```heex
<.field :let={c} field={@form[:terms]} label="Kubali masharti" orientation="horizontal">
  <.checkbox {c} />
</.field>
```

### Hali

`checked` ndiyo hali. Isipowekwa, `value` inasomwa kama thamani ya fomu: `true` na `"true"` vinakiteua kisanduku. `value` yoyote nyingine ni maandishi ambayo kisanduku kinatuma kikiwa kimeteuliwa, kwa kundi la visanduku vyenye jina moja (`name="roles[]" value="admin"`); weka `checked` kwa hivyo, au acha thamani ya orodha ya `field` iamue. Kisanduku cha kundi hakitumi `"false"` iliyofichwa.

### Hali ya kati

`indeterminate` inaonyesha kistari badala ya tiki na inaweka `data-indeterminate="true"`. HTML haina sifa kwa hali hii, ina mali ya skripti tu, na `aria-checked="mixed"` ya ARIA hairuhusiwi kwenye kisanduku asilia ambacho mali yake ya skripti haijawekwa (axe inaripoti). Kwa hiyo kisoma-skrini kinaambiwa kupitia maelezo ya kisanduku: "Imechaguliwa kwa sehemu" (`dgettext`), yaliyounganishwa na `aria-describedby` ya kisanduku chenyewe. `id` inahitajika kwa hilo. Seva ndiyo inayoimiliki hali hii: ichore kutoka kwa data yako (kisanduku cha "chagua vyote" juu ya safu kadhaa zilizochaguliwa) na iisasishe kutoka `phx-click` au `phx-change`. Baada ya kubofya kivinjari tayari kimekibadilisha kisanduku, kwa hiyo kisanduku kinachobaki katika hali ya kati hadi seva ijibu kinaweza kuonyesha kistari cha zamani kwa muda mfupi.

Kisanduku kisicho na maandishi yanayoonekana karibu nacho kinahitaji jina: `<.label for={id}>`, `<.field>`, au `aria-label` kwenye sifa.

## Marejeo ya API

### `<.checkbox>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya kisanduku. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | thamani ya fomu (`true` au `"true"` inakiteua kisanduku), au maandishi ambayo kisanduku cha kundi kinatuma kikiteuliwa. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:terms]`. Unatoa id, jina, hali na `aria-invalid`. |
| `checked` | `any` | `nil` | hali. Ikiwa `nil`, inasomwa kutoka `value`, au kutoka kwenye orodha ya uga kwa kundi. |
| `indeterminate` | `boolean` | `false` | inaonyesha kistari na kinaelezwa kama "Imechaguliwa kwa sehemu". Inahitaji `id`. Seva inamiliki hali hii. |
| `hidden_input` | `boolean` | `nil` | kama kutuma `"false"` kutoka kwa input iliyofichwa kisanduku kikiwa hakijateuliwa. Kwa kawaida inatumwa kwa kisanduku kimoja chenye jina, na haitumwi kwa kundi. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | px 16 (`default`), px 14 (`sm`) au px 20 (`lg`). |
| `mark` | `"check" \| "x"` | `"check"` | alama kwenye kisanduku kilichoteuliwa: `check` au `x`. |
| `tone` | `"primary" \| "success" \| "destructive"` | `"primary"` | rangi ya kisanduku kilichoteuliwa: `primary`, `success` au `destructive`. |
| `disabled` | `boolean` | `false` | kinazima kisanduku. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye `input`. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `aria-*` (kama `aria-label`), `phx-*`. |

## Kibodi

Mtindo: Checkbox

| Kitufe | Kitendo |
| --- | --- |
| `Space` | Hukibadilisha kisanduku |
