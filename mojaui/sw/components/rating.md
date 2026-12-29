# Rating

Safu ya nyota za kutoa alama kwa vitufe vya redio na kitufe cha kufuta, au za kuionyesha kwa nusu nyota.

```elixir
defmodule MyAppWeb.RatingBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Rating

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <div class="grid gap-1">
        <span class="text-sm font-medium">The room</span>
        <.rating id={"#{@id}-room"} name="room" label="The room" />
      </div>
      <div class="grid gap-1">
        <span class="text-sm font-medium">The food</span>
        <.rating
          id={"#{@id}-food"}
          name="food"
          value={3}
          clearable
          label="The food"
        />
      </div>
      <div class="grid gap-1">
        <span class="text-sm font-medium">Ease, 1 to 10</span>
        <.rating
          id={"#{@id}-ease"}
          name="ease"
          value={7}
          max={10}
          size="sm"
          label="Ease, 1 to 10"
        />
      </div>
      <div class="grid gap-1">
        <span class="text-sm font-medium">Disabled</span>
        <.rating
          id={"#{@id}-off"}
          name="off"
          value={2}
          disabled
          label="Disabled"
        />
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add rating
```

## Matumizi

```heex
<.rating name="score" value={4} label="Pima usafirishaji" />
<.rating value={4} readonly label="Alama za usafirishaji" />
```

## Ufikivu

Alama unazoweza kuweka ni kundi la vitufe vya radio, kwa hiyo vitufe vya mishale vinafanya kazi. Ipe `label` inayosema kinachopimwa.

## Mifano

### Onyesha alama

Alama zinazoonyeshwa tu.

```elixir
defmodule MyAppWeb.RatingReadonly do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Rating

  @impl true
  def render(assigns) do
    ~H"""
    <dl
      id={@id}
      class="grid w-full max-w-sm grid-cols-[1fr_auto] items-center gap-x-4 gap-y-2 text-sm"
    >
      <dt>The room</dt>
      <dd class="flex items-center gap-2">
        <.rating value={4.5} readonly label="The room" />
        <span class="w-6 tabular-nums text-muted-foreground">4.5</span>
      </dd>
      <dt>The food</dt>
      <dd class="flex items-center gap-2">
        <.rating value={3.3} readonly label="The food" />
        <span class="w-6 tabular-nums text-muted-foreground">3.3</span>
      </dd>
      <dt>Parking</dt>
      <dd class="flex items-center gap-2">
        <.rating value={nil} readonly label="Parking" />
        <span class="w-6 text-muted-foreground">–</span>
      </dd>
    </dl>
    """
  end
end
```

### Ndani ya fomu

Ndani ya fomu inayokaguliwa na seva.

```elixir
defmodule MyAppWeb.RatingForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Rating

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, sent: nil, form: to_form(%{"score" => ""}, as: "visit"))}
  end

  @impl true
  def handle_event("validate", %{"visit" => params}, socket) do
    {:noreply, assign(socket, sent: nil, form: changed_form(params))}
  end

  def handle_event("save", %{"visit" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    sent = if errors(params) == [], do: params["score"]

    {:noreply, assign(socket, sent: sent, form: changed_form(params))}
  end

  defp changed_form(params), do: to_form(params, as: "visit", errors: errors(params))

  defp errors(%{"score" => ""}), do: [score: {"can't be blank", []}]
  defp errors(_params), do: []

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
        <.field :let={c} field={@form[:score]} label="Your visit">
          <.rating {c} clearable aria-labelledby={"#{c.id}-label"} />
        </.field>
        <.button type="submit" class="w-fit">Send</.button>
        <p :if={@sent} id={"#{@id}-sent"} role="status" class="text-sm font-medium">
          Sent: {@sent}
        </p>
      </.form>
    </div>
    """
  end
end
```

### Inatumwa kwa kitufe tu

Thamani inatumwa fomu inapotumwa.

```elixir
defmodule MyAppWeb.RatingSubmit do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Rating

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, sent: nil)}

  @impl true
  def handle_event("send", %{"score" => score}, socket) do
    {:noreply, assign(socket, :sent, score)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <form
        id={"#{@id}-form"}
        phx-submit="send"
        phx-target={@myself}
        class="flex flex-col items-start gap-4"
      >
        <.rating
          id={"#{@id}-score"}
          name="score"
          value={nil}
          clearable
          label="Your rating"
        />
        <.button type="submit" size="sm" class="max-sm:h-10">Send</.button>
        <p :if={@sent} id={"#{@id}-sent"} role="status" class="text-sm text-muted-foreground">
          Sent: {@sent}
        </p>
        <span class="sr-only" id={"#{@id}-tick"}>{@tick}</span>
      </form>
    </div>
    """
  end
end
```

### Thamani iliyowekwa na seva

Seva inaweka na kufuta alama.

```elixir
defmodule MyAppWeb.RatingServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Rating

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("set", %{"score" => score}, socket) do
    {:noreply, assign(socket, :value, if(score == "", do: nil, else: score))}
  end

  def handle_event("changed", %{"score" => score}, socket) do
    {:noreply,
     assign(socket,
       value: if(score == "", do: nil, else: score),
       changes: socket.assigns.changes + 1
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself}>
        <.rating
          id={"#{@id}-score"}
          name="score"
          value={@value}
          clearable
          label="Your visit"
        />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-score="4"
          phx-target={@myself}
        >
          Set to 4
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-score=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Mioyo

Aikoni nyingine badala ya nyota.

```elixir
defmodule MyAppWeb.RatingShapes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Rating

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-1">
      <span class="text-sm font-medium">How much did you like it?</span>
      <.rating
        id={"#{@id}-heart"}
        name="heart"
        icon="heart"
        value={3}
        clearable
        label="How much did you like it?"
      />
    </div>
    """
  end
end
```

## Kuhusu

HTML pamoja na hook (`.Rating`), bila UI SDK. Nyota ni vitufe vya redio vya kivinjari, kwa hiyo kivinjari hushughulikia kibodi, fomu na mpangilio wa kulia kwenda kushoto; hook hutunza tu nyota iliyochaguliwa seva inapobadilisha ukurasa.

```heex
<.field :let={c} field={@form[:score]} label="Alama yako">
  <.rating {c} clearable aria-labelledby={"#{c.id}-label"} />
</.field>

<.rating value={4.5} readonly label="Wastani" />
```

### Kutoa alama

Nyota huanzia 1 hadi `max` (chaguo-msingi `5`), na nyota iliyochaguliwa pamoja na zilizoitangulia hujazwa. Kwa `clearable`, kitufe chenye msalaba hufuata nyota mara moja inapochaguliwa; hurudisha thamani kuwa tupu. Fomu hupokea jina kila wakati, likiwa na `""` kama hakuna kilichochaguliwa.

Nyota iliyochaguliwa hubaki baada ya mabadiliko kutoka kwa seva, hata kwenye fomu inayotumwa kwa kitufe tu. Hubadilishwa thamani ya seva ikiwa imebadilika tangu mara ya mwisho, na hilo halitumi tukio.

### Kuonyesha alama

Kwa `readonly` ni picha yenye jina, kama "Wastani: 4.5 kati ya 5". Thamani hukadiriwa kwa nusu nyota iliyo karibu. Ikiwa na `name`, thamani bado hutumwa na fomu.

Kikundi cha kutoa alama kinahitaji jina: `label`, au `aria-labelledby`.

## Marejeo ya API

### `<.rating>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | inahitajika kutoa alama, isipokuwa `field` imetolewa. Id za nyota hutokana nayo. |
| `name` | `string` | `—` | jina ambalo namba hutumwa nalo. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | alama: namba, `Decimal`, maandishi, au `nil`. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:score]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `max` | `integer` | `5` | idadi ya nyota. |
| `readonly` | `boolean` | `false` | huonyesha alama, kwa nusu nyota. |
| `clearable` | `boolean` | `false` | huongeza kitufe cha kufuta alama. |
| `disabled` | `boolean` | `false` | huzima nyota zote. |
| `size` | `"default" \| "sm"` | `"default"` | ukubwa wa nyota: `default` ni px 20, `sm` ni px 16. |
| `icon` | `string` | `"star"` | umbo: `star`, au aikoni nyingine kama `heart`. |
| `label` | `string` | `nil` | jina linalosomwa. Wakati wa kutoa alama linaweza kuwa `aria-labelledby`. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya msingi. |
| `rest` | `global` | `—` | sifa zinazopelekwa kwenye mzizi: `aria-*`, `phx-*`. |

## Kibodi

Mtindo: Radio Group

| Kitufe | Kitendo |
| --- | --- |
| `Tab`, `Shift+Tab` | Huhamisha mkazo kwenye nyota iliyochaguliwa (au ya kwanza), na kutoka |
| `ArrowRight`, `ArrowDown` | Huhamia nyota inayofuata na kuichagua |
| `ArrowLeft`, `ArrowUp` | Huhamia nyota iliyotangulia na kuichagua |
| `Space` | Huchagua nyota yenye mkazo ikiwa hakuna iliyochaguliwa |
