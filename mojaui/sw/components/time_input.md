# Time Input

Saa inayoandikwa sehemu kwa sehemu, kwa mfumo wa saa 24 au 12, yenye hatua ya dakika na saa ya mapema na ya mwisho kabisa.

```elixir
defmodule MyAppWeb.TimeInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TimeInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-6">
      <div class="grid gap-2">
        <.label id={"#{@id}-start-label"} for={"#{@id}-start"}>
          Start time
        </.label>
        <.time_input id={"#{@id}-start"} name="start" value="09:30" />
      </div>
      <div class="grid gap-2">
        <.label id={"#{@id}-end-label"} for={"#{@id}-end"}>
          End time
        </.label>
        <.time_input id={"#{@id}-end"} name="end" />
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add time_input
```

## Matumizi

```heex
<.time_input id="opens" name="opens" value="08:00" label="Saa ya kufungua" />
```

Fomu inapokea saa kama `HH:MM` kwa saa 24, hata `hour_cycle="12"` inapoonyesha AM na PM.

## Mifano

### Saa za mfumo wa saa 12

Pamoja na AM na PM.

```elixir
defmodule MyAppWeb.TimeInputTwelveHour do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TimeInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label id={"#{@id}-call-label"} for={"#{@id}-call"}>
        Call me at
      </.label>
      <.time_input id={"#{@id}-call"} name="call_at" value="16:45" hour_cycle="12" />
      <p class="text-sm text-muted-foreground">
        Type the digits, then A or P.
      </p>
    </div>
    """
  end
end
```

### Saa za kazi na hatua za dakika

Saa zilizo ndani ya muda wa kufungua tu ndizo zinakubaliwa.

```elixir
defmodule MyAppWeb.TimeInputBounds do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TimeInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label id={"#{@id}-visit-label"} for={"#{@id}-visit"}>
        Visit time
      </.label>
      <.time_input id={"#{@id}-visit"} name="visit" min="08:00" max="17:00" minute_step={15} />
      <p class="text-sm text-muted-foreground">
        From 08:00 to 17:00, every 15 minutes.
      </p>
    </div>
    """
  end
end
```

### Ndani ya fomu

Ndani ya fomu inayokaguliwa na seva.

```elixir
defmodule MyAppWeb.TimeInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.TimeInput

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"at" => ""}, as: "booking") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  @impl true
  def handle_event("validate", %{"booking" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "booking", errors: errors(params)))}
  end

  def handle_event("save", %{"booking" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, saved: params["at"], form: to_form(params, as: "booking"))}

      errors ->
        {:noreply,
         assign(socket, saved: nil, form: to_form(params, as: "booking", errors: errors))}
    end
  end

  defp errors(%{"at" => ""}), do: [at: {"can't be blank", []}]
  defp errors(_params), do: []

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:at]}
          label="Pick-up time"
          description="When we should collect the parcel."
        >
          <.time_input {c} />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Saved: <span dir="ltr">{@saved}</span>
        </p>
      </.form>
    </div>
    """
  end
end
```

### Thamani iliyowekwa na seva

Seva inaweka saa.

```elixir
defmodule MyAppWeb.TimeInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TimeInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("set", %{"to" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # phx-change on the form: the person's typing.
  def handle_event("changed", %{"time" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label id={"#{@id}-time-label"} for={"#{@id}-time"}>
          Meeting time
        </.label>
        <.time_input id={"#{@id}-time"} name="time" value={@value} />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-to="14:30"
          phx-target={@myself}
        >
          Set to 14:30
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-to=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} dir="ltr" class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

## Kuhusu

HTML pamoja na hook yetu (`.Segments`) iliyo ndani ya faili ya kijenzi, bila UI SDK. Kila sehemu ni kisanduku kidogo cha maandishi chenye mtindo wa APG wa Spin Button, na sehemu zote ziko ndani ya kisanduku kimoja chenye umbo la `input`.

```heex
<.field :let={c} field={@form[:opens_at]} label="Tunafungua saa">
  <.time_input {c} min="08:00" max="18:00" minute_step={15} />
</.field>
```

`hour_cycle="24"` (chaguo-msingi) au `"12"` huchagua mfumo wa saa. Thamani huwa `"HH:MM"` ya saa 24 kila wakati.

Seva hupokea thamani kupitia `<input hidden>` yenye jina la uga, kwa hiyo `phx-change` na kutuma fomu huipokea. Saa isiyokamilika, au iliyo mapema kuliko `min` au baada ya `max`, hutumwa kama `""`; kijenzi hueleza tatizo chini ya kisanduku na fomu haitumwi nayo.

Kisanduku ni kundi linalopewa jina na `"<id>-label"` (lebo ya `<.field>` au sifa ya `label`). Sehemu ya kwanza ina `id` unayotoa. `value` hufika kupitia `data-moja-value` bila tukio, na alichoandika mtu hubaki seva inaposasisha ukurasa.

## Marejeo ya API

### `<.time_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu ya kwanza. Inahitajika kama hakuna `field`. |
| `field` | `Phoenix.HTML.FormField` | `nil` | uga wa fomu, unatoa id, jina, thamani na makosa. |
| `name` | `string` | `nil` | jina ambalo thamani hutumwa nalo. |
| `value` | `any` | `nil` | saa, `"14:30"` au `Time`; `nil` kama hakuna. |
| `hour_cycle` | `"24" \| "12"` | `"24"` | mfumo wa saa ambao sehemu zinaonyesha. |
| `minute_step` | `integer` | `1` | dakika ambazo mshale mmoja husogeza, 1 hadi 30. Dakika iliyoandikwa husogezwa hadi hatua iliyo karibu. |
| `min` | `any` | `nil` | saa ya mapema kabisa. |
| `max` | `any` | `nil` | saa ya mwisho kabisa. |
| `size` | `"default" \| "sm"` | `"default"` | `default` au `sm`. |
| `disabled` | `boolean` | `false` | huzima sehemu zote. |
| `required` | `boolean` | `false` | sehemu lazima zijazwe. |
| `label` | `string` | `nil` | jina la kundi pale ambapo hakuna lebo inayoonekana. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya kisanduku. |
| `rest` | `global` | `—` | sifa nyingine za kipengele cha nje. |

### `<.segments>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` |  |
| `kind` (Inahitajika) | `string` | `—` |  |
| `name` | `string` | `nil` |  |
| `value` | `string` | `nil` |  |
| `parts` (Inahitajika) | `list` | `—` |  |
| `min` | `string` | `nil` |  |
| `max` | `string` | `nil` |  |
| `step` | `integer` | `1` |  |
| `cycle` | `string` | `nil` |  |
| `periods` | `list` | `[]` |  |
| `messages` (Inahitajika) | `map` | `—` |  |
| `size` | `string` | `"default"` |  |
| `disabled` | `boolean` | `false` |  |
| `required` | `boolean` | `false` |  |
| `label` | `string` | `nil` |  |
| `class` | `any` | `nil` |  |
| `rest` | `map` | `%{}` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `addon` |  |  |

## Kibodi

Mtindo: Spin Button

| Kitufe | Kitendo |
| --- | --- |
| `ArrowUp`, `ArrowDown` | Huongeza au hupunguza sehemu kwa hatua moja, ikizunguka mwishoni |
| `ArrowLeft`, `ArrowRight` | Huhamia sehemu iliyotangulia au inayofuata |
| `Home`, `End` | Huweka thamani ya chini au ya juu ya sehemu |
| `0` to `9` | Huandika sehemu, kisha huendelea ikikamilika |
| `A`, `P` | Kwa mfumo wa saa 12: AM au PM |
| `:` | Huhamia sehemu inayofuata |
| `Backspace` | Hufuta tarakimu ya mwisho; kwenye sehemu tupu, hurudi nyuma |
| `Delete` | Hufuta sehemu |
| `Tab` | Huhamia sehemu inayofuata, kisha kwingine |
