# Scroll Spy

Orodha ya viungo vya sehemu za ukurasa inayoweka alama kwenye inayoonekana, kwa alama inayoteleza.

```elixir
defmodule MyAppWeb.ScrollSpyBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollSpy

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, sections: sections(), tick: assigns[:tick] || 0)

    ~H"""
    <div id={@id} data-tick={@tick} class="grid w-full max-w-2xl gap-6 sm:grid-cols-[10rem_1fr]">
      <.scroll_spy
        id="lease-spy"
        title="House rules"
        items={for {id, label, _text} <- @sections, do: {label, id}}
        root="#lease-text"
        offset={24}
      />
      <div
        id="lease-text"
        tabindex="0"
        role="region"
        aria-label="House rules"
        class="h-72 overflow-y-auto rounded-lg border px-5"
      >
        <section :for={{id, label, text} <- @sections} id={id} class="grid gap-2 py-5">
          <h3 class="font-medium">{label}</h3>
          <p class="text-sm text-muted-foreground">{text}</p>
          <div :if={id in ["lease-rent", "lease-deposit"]} class="h-40 rounded-md bg-muted"></div>
        </section>
      </div>
    </div>
    """
  end

  defp sections do
    [
      {"lease-rent", "Rent",
       "The rent is paid before the fifth of the month, by phone or at the office."},
      {"lease-deposit", "Deposit",
       "The deposit is one month's rent. It comes back when the keys do."},
      {"lease-repairs", "Repairs",
       "Tell us what is broken. Water and power come first, the same day."},
      {"lease-guests", "Guests",
       "Guests are welcome. Tell the guard who stays the night."},
      {"lease-leaving", "Leaving",
       "Give notice a month before, and we look at the rooms together."}
    ]
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add scroll_spy
```

## Matumizi

Kila kipengee ni lebo na `id` ya sehemu yake.

```heex
<.scroll_spy id="contents" title="Kwenye ukurasa huu" items={[{"Kodi", "rent"}, {"Matengenezo", "repairs"}]} />

<section id="rent" class="scroll-mt-24">
  <h2>Kodi</h2>
</section>
<section id="repairs" class="scroll-mt-24">
  <h2>Matengenezo</h2>
</section>
```

## Ndani ya kisanduku kinachosogea

Ipe `root` selector ya kisanduku, na `offset` inayokifaa. Bila `root` orodha inafuata ukurasa.

```heex
<.scroll_spy id="rules" root="#rules-text" offset={24} label="Sheria za nyumba" items={[{"Wageni", "guests"}]} />

<div id="rules-text" tabindex="0" role="region" aria-label="Maandishi" class="h-64 overflow-y-auto">
  <section id="guests">
    <h2>Wageni</h2>
  </section>
</div>
```

## Kichwa kinachobaki

Kichwa cha ukurasa kinachobaki juu kinafunika kichwa cha sehemu ambayo kiungo kinaielekea. Zipe sehemu nafasi ya kusogea, kama `scroll-mt-24`, na `offset` iwe angalau kubwa hivyo.

## Mifano

### Kwa mstari

Mstari juu ya maandishi. Kwenye simu unasogea pembeni na kuweka kiungo chenye alama kionekane.

```elixir
defmodule MyAppWeb.ScrollSpyHorizontal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollSpy

  @impl true
  def mount(socket), do: {:ok, assign(socket, value: nil)}

  @impl true
  def handle_event("section", %{"value" => value}, socket),
    do: {:noreply, assign(socket, value: value)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, sections: sections())

    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-3">
      <.scroll_spy
        id="row-spy"
        orientation="horizontal"
        label="House rules"
        items={for {id, label, _text} <- @sections, do: {label, id}}
        root="#row-text"
        offset={24}
        on_change="section"
        target={@myself}
      />
      <div
        id="row-text"
        tabindex="0"
        role="region"
        aria-label="The text"
        class="h-64 overflow-y-auto"
      >
        <section :for={{id, label, text} <- @sections} id={id} class="grid gap-2 py-4">
          <h3 class="font-medium">{label}</h3>
          <p class="text-sm text-muted-foreground">{text}</p>
          <div class="h-32 rounded-md bg-muted"></div>
        </section>
      </div>
      <p class="text-xs text-muted-foreground">
        On the server: <code id={"#{@id}-kept"}>{@value}</code>
      </p>
    </div>
    """
  end

  defp sections do
    [
      {"row-rent", "Rent",
       "The rent is paid before the fifth of the month, by phone or at the office."},
      {"row-deposit", "Deposit",
       "The deposit is one month's rent. It comes back when the keys do."},
      {"row-repairs", "Repairs",
       "Tell us what is broken. Water and power come first, the same day."},
      {"row-guests", "Guests",
       "Guests are welcome. Tell the guard who stays the night."},
      {"row-leaving", "Leaving",
       "Give notice a month before, and we look at the rooms together."}
    ]
  end
end
```

### Alama na ukubwa

Mstari, mstari unaojaa, na kisanduku laini, katika ukubwa mitatu.

```elixir
defmodule MyAppWeb.ScrollSpyLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollSpy

  @impl true
  def render(assigns) do
    assigns = assign(assigns, sections: sections())

    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-6">
      <div class="grid grid-cols-3 gap-6">
        <.scroll_spy
          :for={{variant, size} <- [{"line", "sm"}, {"fill", "default"}, {"soft", "lg"}]}
          id={"look-#{variant}"}
          variant={variant}
          size={size}
          label={"#House rules (#{variant})"}
          items={for {id, label, _text} <- @sections, do: {label, id}}
          root="#look-text"
          offset={24}
        />
      </div>
      <.scroll_spy
        id="look-row"
        variant="soft"
        orientation="horizontal"
        label="House rules"
        items={for {id, label, _text} <- @sections, do: {label, id}}
        root="#look-text"
        offset={24}
      />
      <div
        id="look-text"
        tabindex="0"
        role="region"
        aria-label="The text"
        class="h-56 overflow-y-auto rounded-lg border px-5"
      >
        <section :for={{id, label, text} <- @sections} id={id} class="grid gap-2 py-5">
          <h3 class="font-medium">{label}</h3>
          <p class="text-sm text-muted-foreground">{text}</p>
          <div class="h-32 rounded-md bg-muted"></div>
        </section>
      </div>
    </div>
    """
  end

  defp sections do
    [
      {"look-rent", "Rent",
       "The rent is paid before the fifth of the month, by phone or at the office."},
      {"look-deposit", "Deposit",
       "The deposit is one month's rent. It comes back when the keys do."},
      {"look-repairs", "Repairs",
       "Tell us what is broken. Water and power come first, the same day."},
      {"look-guests", "Guests",
       "Guests are welcome. Tell the guard who stays the night."},
      {"look-leaving", "Leaving",
       "Give notice a month before, and we look at the rooms together."}
    ]
  end
end
```

### Ukurasa mzima, wenye ngazi

Bila `root` inafuata ukurasa. Map yenye ngazi inaingiza sehemu chini ya iliyotangulia.

```elixir
defmodule MyAppWeb.ScrollSpyPage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollSpy

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        items: [
          %{label: "Before you move in", id: "page-before", level: 1},
          %{label: "Keys", id: "page-keys", level: 2},
          %{label: "Meters", id: "page-meters", level: 2},
          %{label: "While you live here", id: "page-while", level: 1},
          %{label: "Repairs", id: "page-repairs", level: 2},
          %{label: "Leaving", id: "page-leaving", level: 1}
        ]
      )

    ~H"""
    <div id={@id} class="grid w-full max-w-3xl grid-cols-[1fr_12rem] gap-8">
      <div class="grid gap-10">
        <section :for={item <- @items} id={item.id} class="grid scroll-mt-6 gap-3">
          <h3 class={["font-medium", item.level == 1 && "text-lg"]}>{item.label}</h3>
          <div class="h-72 rounded-lg bg-muted"></div>
        </section>
      </div>
      <div>
        <.scroll_spy
          id="page-spy"
          title="On this page"
          variant="fill"
          items={@items}
          class="sticky top-6"
        />
      </div>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Mstari unasimama kulia, na safu inaanzia hapo.

```elixir
defmodule MyAppWeb.ScrollSpyRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollSpy

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        sections: [
          {"الإيجار", "rtl-rent"},
          {"التأمين", "rtl-deposit"},
          {"الإصلاحات", "rtl-repairs"},
          {"الضيوف", "rtl-guests"}
        ]
      )

    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-lg gap-4">
      <.scroll_spy
        id="rtl-row"
        orientation="horizontal"
        label="أقسام في صف"
        items={@sections}
        root="#rtl-text"
        offset={24}
      />
      <div class="grid grid-cols-[8rem_1fr] gap-4">
        <.scroll_spy
          id="rtl-list"
          label="الأقسام"
          items={@sections}
          root="#rtl-text"
          offset={24}
        />
        <div
          id="rtl-text"
          tabindex="0"
          role="region"
          aria-label="النص"
          class="h-56 overflow-y-auto rounded-lg border px-4"
        >
          <section :for={{label, id} <- @sections} id={id} class="grid gap-2 py-4">
            <h3 class="font-medium">{label}</h3>
            <div class="h-32 rounded-md bg-muted"></div>
          </section>
        </div>
      </div>
    </div>
    """
  end
end
```

## Kuhusu

Ni markup na hook ndogo ya ndani.

```heex
<.scroll_spy
  id="contents"
  items={[{"Muhtasari", "overview"}, {"Kodi", "rent"}, {"Matengenezo", "repairs"}]}
/>
…
<section id="rent">…</section>
```

Kila kipengee ni kiungo cha `id` ya sehemu, kwa hiyo kinafanya kazi kabla ya script na bila hiyo. Alama inateleza hadi sehemu inayoonekana, na kiungo kinapata `aria-current="location"`.

Kipengee ni `{label, id}`, au map yenye `:label`, `:id` na `:level`; ngazi ya 2 na 3 zinaingizwa ndani chini ya kipengee kilichotangulia.

Sehemu inahesabiwa kuwa inaonekana juu yake inapopita mstari karibu na juu ya ukurasa. `offset` inasogeza mstari huo, kwa ukurasa wenye kichwa kinachobaki. Kuelekea mwisho wa ukurasa mstari unashuka, ili sehemu fupi za mwisho zipate zamu. Kiungo kilichobonyezwa kinabaki na alama hadi mtu asogeze tena.

Pale kisanduku kinaposogea na si ukurasa, ipe `root` selector yake.

Alama ina mionekano mitatu, `variant`: `line`, `fill` (mstari unajaa hadi sehemu inayoonekana) na `soft` (kisanduku chenye rangi). Kwa `orientation="horizontal"` orodha ni mstari mmoja, unaosogea pembeni ukiwa mrefu na kuweka kiungo chenye alama kionekane.

## Marejeo ya API

### `<.scroll_spy>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | inahitajika na hook. |
| `items` (Inahitajika) | `list` | `—` | `{label, id}` kwa kila sehemu, au map yenye `:label`, `:id` na `:level` (1 hadi 3). |
| `value` | `string` | `nil` | id ya sehemu yenye alama mwanzoni. Kawaida ni ya kwanza. |
| `orientation` | `"vertical" \| "horizontal"` | `"vertical"` | wima au mlalo. |
| `variant` | `"line" \| "fill" \| "soft"` | `"line"` | alama: mstari kando ya kiungo, mstari unaojaa, au kisanduku nyuma yake. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | maandishi: pikseli 12, 14 au 16. |
| `root` | `string` | `nil` | selector ya kisanduku kinachosogea. Bila hiyo, ni ukurasa. |
| `offset` | `integer` | `96` | umbali kutoka juu, kwa pikseli, ambao sehemu inahesabiwa kuonekana. |
| `smooth` | `boolean` | `true` | kiungo kilichobonyezwa kinasogeza taratibu, isipokuwa mtu ameomba mwendo mdogo. `false` inaruka. |
| `title` | `string` | `nil` | mstari juu ya orodha, ambao pia ni jina lake. |
| `label` | `string` | `nil` | jina la kisoma skrini pasipo na `title`. Kawaida ni "Kwenye ukurasa huu". |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`, sehemu nyingine ikionekana: `%{"id" => id, "value" => sehemu}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Hupita kwenye viungo |
| `Enter` | Huenda kwenye sehemu |
