# Progress

Upau unaoonyesha kazi imefika wapi, au kwamba inaendelea pale ambapo urefu wake haujulikani.

```elixir
defmodule MyAppWeb.ProgressWithLabel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-2 p-6">
      <div class="flex items-center justify-between text-sm">
        <span class="font-medium" aria-hidden="true">Uploading photos</span>
        <span class="text-muted-foreground" aria-hidden="true">64%</span>
      </div>
      <.progress id={"#{@id}-bar"} value={64} label="Uploading photos" />
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add progress
```

## Matumizi

```heex
<.progress value={60} label="Inapakia picha" />
```

Usiweke `value` usipojua kazi imefika wapi.

## Ufikivu

`label` inaupa upau jina. Asilimia iliyoandikwa kando ni kwa macho; ifiche kwa visoma skrini isisomwe mara mbili.

## Mifano

### Thamani

Upau katika hatua kadhaa.

```elixir
defmodule MyAppWeb.ProgressValues do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-6 p-6">
      <.progress id={"#{@id}-empty"} value={0} label="Not started" />
      <.progress id={"#{@id}-third"} value={33} label="A third done" />
      <.progress id={"#{@id}-most"} value={72} label="Nearly there" />
      <.progress id={"#{@id}-full"} value={100} label="Finished" />
      <.progress
        id={"#{@id}-max"}
        value={3}
        max={12}
        label="Three of twelve steps"
      />
    </div>
    """
  end
end
```

### Inayoendeshwa na seva

Vitufe vinabadilisha thamani kwenye seva na upau unafuata.

```elixir
defmodule MyAppWeb.ProgressControlled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Progress

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:value, fn -> 40 end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.progress id={"#{@id}-bar"} value={@value} label="Packing the order" />
      <div class="flex items-center justify-between gap-2">
        <.button variant="outline" size="sm" phx-click="step" phx-value-by="-20" phx-target={@myself}>Back</.button>
        <span class="text-sm tabular-nums text-muted-foreground" role="status">{@value}%</span>
        <.button size="sm" phx-click="step" phx-value-by="20" phx-target={@myself}>Next</.button>
      </div>
    </div>
    """
  end

  @impl true
  def handle_event("step", %{"by" => by}, socket) do
    value = (socket.assigns.value + String.to_integer(by)) |> max(0) |> min(100)
    {:noreply, assign(socket, :value, value)}
  end
end
```

### Hali ya kati

Bila thamani upau unasogea kuonyesha kazi inaendelea.

```elixir
defmodule MyAppWeb.ProgressIndeterminate do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.progress id={"#{@id}-bar"} value={nil} label="Preparing your report" />
    </div>
    """
  end
end
```

### Ukubwa na rangi

Vimo vitatu, rangi nne, na upau unaojaa unapoonekana mara ya kwanza.

```elixir
defmodule MyAppWeb.ProgressTones do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-5">
      <.progress
        value={82}
        size="sm"
        animate
        label="Storage used"
        tone="neutral"
      />
      <.progress value={64} animate label="Uploading photos" />
      <.progress value={100} animate tone="success" label="Finished" />
      <.progress
        value={38}
        size="lg"
        animate
        tone="destructive"
        label="Upload stopped"
      />
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Upau unajaa kutoka kulia.

```elixir
defmodule MyAppWeb.ProgressRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
      <p class="text-sm">{"جارٍ الرفع"}</p>
      <.progress id={"#{@id}-bar"} value={66} label="جارٍ الرفع" />
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Ni `role="progressbar"` yenye `aria-valuemin`, `aria-valuemax` na `aria-valuenow`, kwenye njia (`h-2 rounded-full bg-primary/20`) na kiashiria (`bg-primary`) vya shadcn/ui new-york v4.

```heex
<.progress value={@percent} label="Inapakia picha" />
<.progress value={30} max={50} label="Hatua zilizokamilika" />
<.progress value={nil} label="Inaandaa ripoti" />
```

`label` inahitajika, kwa sababu upau hauna maandishi yake: inakuwa `aria-label`. Kuchora bila hiyo kunatoa `ArgumentError`. Maneno yale yale yakionekana karibu na upau, yarudie kwenye `label`.

`value` ni nambari kutoka `0` hadi `max` (thamani kubwa zaidi inaonyesha upau mzima, ndogo zaidi inaonyesha upau mtupu, na `aria-valuenow` inabanwa vivyo hivyo). Ukiweka `value={nil}` kazi imeanza lakini urefu wake haujulikani: upau ni *usiojulikana muda*, `aria-valuenow` inaachwa, kama ARIA inavyotaka, na kiashiria kinasafiri kwenye njia. Mwendo unasimama chini ya `prefers-reduced-motion`, na kiashiria kinabaki kama kipande tuli.

Kiashiria kina upana wa thamani, kuanzia ukingo wa mwanzo, kwa hiyo kinajaa kutoka kulia katika `dir="rtl"`. shadcn husogeza kiashiria cha upana kamili kwa `translateX`; upana unaleta mwonekano ule ule bila kanuni ya `rtl:`.

## Marejeo ya API

### `<.progress>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` | `any` | `0` | nambari kutoka 0 hadi `max`, au `nil` kwa upau usiojulikana muda. |
| `max` | `any` | `100` | thamani ambayo upau unakuwa mzima. Juu ya 0. |
| `label` | `string` | `nil` | jina la upau kwa teknolojia saidizi (`aria-label`). Inahitajika: upau hauna maandishi yake. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | kimo: `sm`, `default` au `lg`. |
| `tone` | `"primary" \| "neutral" \| "success" \| "destructive"` | `"primary"` | rangi: `primary`, `neutral`, `success` au `destructive`. |
| `animate` | `boolean` | `false` | upau unajaa kutoka mwanzo unapoonekana mara ya kwanza. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye njia: `id`, `aria-describedby`, `aria-valuetext`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi. Kisoma-skrini kinasoma jina na asilimia mtumiaji anapofika kwenye upau.
