# Meter

Kipimo cha kiwango ndani ya wigo unaojulikana, kama laini zinazotumika au hifadhi iliyotumika, chenye hali za tahadhari na kikomo.

```elixir
defmodule MyAppWeb.MeterWithText do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Meter

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-5 p-6">
      <div class="flex flex-col gap-1.5">
        <span class="text-sm font-medium" aria-hidden="true">
          Channels in use
        </span>
        <.meter
          id={"#{@id}-channels"}
          value={10}
          max={16}
          show_text
          label="Channels in use"
        />
      </div>
      <div class="flex flex-col gap-1.5">
        <span class="text-sm font-medium" aria-hidden="true">
          Storage used
        </span>
        <.meter
          id={"#{@id}-storage"}
          value={12.5}
          max={15}
          show_text
          label="Storage used"
        />
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add meter
```

## Matumizi

`meter/1` inaonyesha thamani iliyopimwa ndani ya upeo: hifadhi iliyotumika, dakika zilizotumika. Ipe `value`, `max` na `label`.

```heex
<.meter value={420} max={600} label="Dakika za simu" />
```

## Meter au progress

Meter ni kiwango kinachoweza kupanda au kushuka. `progress/1` ni kazi inayoelekea kukamilika.

## Mifano

### Viwango

Kipimo kinaonyesha kiasi cha kikomo kilichotumika, kwa rangi inayoonyesha ukaribu.

```elixir
defmodule MyAppWeb.MeterLevels do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Meter

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-5 p-6">
      <.meter id={"#{@id}-ok"} value={6} max={16} label="Lines in use" />
      <.meter
        id={"#{@id}-primary"}
        value={9}
        max={16}
        tone="primary"
        label="Seats taken"
      />
      <.meter id={"#{@id}-warn"} value={14} max={16} label="Storage used" />
      <.meter id={"#{@id}-bad"} value={16} max={16} label="Call minutes used" />
    </div>
    """
  end
end
```

### Matumizi ndani ya kadi

Vikomo kadhaa vya kifurushi, kila kimoja na maneno yake.

```elixir
defmodule MyAppWeb.MeterUsage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Meter

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.card>
        <.card_header>
          <.card_title>This month</.card_title>
          <.card_description>
            Your plan resets on the first.
          </.card_description>
        </.card_header>
        <.card_content class="grid gap-5">
          <div
            :for={
              {key, name, value, max, text} <- [
                {"calls", "Call minutes", 420, 600, "420 / 600"},
                {"sms", "SMS", 180, 1000, "180 / 1000"},
                {"seats", "Seats", 5, 5, "5 / 5"}
              ]
            }
            class="grid gap-1.5"
          >
            <div class="flex justify-between text-sm">
              <span>{name}</span><span class="tabular-nums text-muted-foreground">{text}</span>
            </div>
            <.meter
              id={"#{@id}-#{key}"}
              value={value}
              max={max}
              label={name}
              valuetext={text}
              tone={if value >= max, do: "primary", else: "neutral"}
            />
          </div>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Upau unajaa kutoka kulia.

```elixir
defmodule MyAppWeb.MeterRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Meter

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
      <p class="text-sm">{"مساحة التخزين"}</p>
      <.meter id={"#{@id}-meter"} value={6} max={10} label="مساحة التخزين" />
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Ni `role="meter"` yenye `aria-valuemin`, `aria-valuemax` na `aria-valuenow`. Tofauti na `progress`, meter huonyesha kiwango (laini zinazotumika, hifadhi iliyotumika), si maendeleo ya kazi.

```heex
<.meter value={10} max={16} label="Njia zinazotumika" show_text />
<.meter value={3} max={3} tone="primary" label="Viti" />
```

`label` inahitajika: meter haina maandishi yake, kwa hiyo inakuwa `aria-label`. Kuchora bila hiyo kunatoa `ArgumentError`.

Kujaza hubadilika kuanzia asilimia 80 ya kikomo (`data-state="warn"`) na kuwa `destructive` kwa asilimia 100 (`data-state="bad"`), bila kujali `tone`. Hali iko pia kwenye kipengele, na `show_text` huandika nambari kando ya njia, kwa hiyo rangi si ishara pekee. Njia na kujaza ni `rounded-full`, nambari ni za upana sawa, na kujaza huanza ukingo wa mwanzo.

## Marejeo ya API

### `<.meter>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `value` (Inahitajika) | `any` | `—` | A number, normally from 0 to `max`. |
| `max` (Inahitajika) | `any` | `—` | The limit. Above 0. |
| `tone` | `"neutral" \| "primary"` | `"neutral"` | The fill colour while the level is below 80%. |
| `label` | `string` | `nil` | The accessible name (`aria-label`). Required: a meter has no text of its own. |
| `valuetext` | `string` | `nil` | The level in words for a screen reader (`aria-valuetext`), such as "80%". Defaults to `value / max`. |
| `show_text` | `boolean` | `false` | Write `value / max` beside the track. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | kimo: `sm`, `default` au `lg`. |
| `animate` | `boolean` | `false` | upau unajaa kutoka mwanzo unapoonekana mara ya kwanza. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the root element. |

## Kibodi

Mtindo: Meter

Haina vitufe vyake yenyewe. Haipati kitovu.
