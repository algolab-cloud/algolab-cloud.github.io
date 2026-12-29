# Animated Number

Nambari ambayo tarakimu zake zinazunguka hadi thamani mpya seva inapoibadilisha.

```elixir
defmodule MyAppWeb.AnimatedNumberBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AnimatedNumber
  import MyAppWeb.Components.UI.Button

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:orders, fn -> 962 end)}

  @impl true
  def handle_event("add", %{"by" => by}, socket),
    do: {:noreply, update(socket, :orders, &(&1 + String.to_integer(by)))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid justify-items-start gap-4">
      <p class="grid gap-1">
        <span class="text-sm text-muted-foreground">Orders today</span>
        <.animated_number
          id={"#{@id}-orders"}
          value={@orders}
          class="text-4xl font-semibold tracking-tight"
        />
      </p>
      <div class="flex gap-2">
        <.button variant="outline" size="sm" phx-click="add" phx-value-by="1" phx-target={@myself}>
          Add one
        </.button>
        <.button variant="outline" size="sm" phx-click="add" phx-value-by="137" phx-target={@myself}>
          Add 137
        </.button>
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add animated_number
```

## Kuhusu

HTML na CSS tu, hakuna JavaScript. Seva inachora thamani mpya, na tarakimu zilizobadilika zinazunguka; zisizobadilika zinabaki mahali pake.

```heex
<.animated_number id="orders" value={@orders} />
<.animated_number id="total" value={@total} class="text-3xl font-semibold" />
<.animated_number id="rate" value="98.4%" />
```

`value` ni nambari au maandishi ya kuonyesha. Nambari kamili inapata koma kati ya maelfu. Nambari yenye desimali itoe kama maandishi, kama unavyotaka isomwe. Tarakimu 0 hadi 9 pekee ndizo zinazozunguka; sarafu, koma au alama inabaki tuli.

Kisoma skrini kinasikia nambari nzima, si tarakimu moja moja. Badiliko halitangazwi: weka nambari ndani ya eneo la `role="status"` pale inapohitajika.

Tarakimu zinahesabiwa kutoka kulia, kwa hiyo `id` inahitajika. Mwendo unachukua `--motion-slow` na unasimama chini ya `prefers-reduced-motion`; hapo nambari inabadilika tu.

## Marejeo ya API

### `<.animated_number>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | inahitajika. Vitambulisho vya tarakimu vinatokana nayo. |
| `value` (Inahitajika) | `any` | `—` | nambari kamili, au maandishi ya kuonyesha kama `98.4%`. `nil` inaonyesha kistari. |
| `class` | `any` | `nil` | ukubwa na uzito wa maandishi. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `span`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
