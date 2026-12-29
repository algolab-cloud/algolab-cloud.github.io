# Panel

Sehemu ya ukurasa yenye kichwa, mwili na chini, yenye fremu au wazi, pamoja na mstari wa jina, orodha ya ukweli na fremu.

```elixir
defmodule MyAppWeb.PanelBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.panel id="panel-boxed" class="max-w-xl">
        <:header
          title="December estimate"
          description="Up to 2 December"
        >
          <.button size="sm" variant="outline">Details</.button>
        </:header>
        <.facts>
          <:row label="Plan">{"TZS 350,000"}</:row>
          <:row label="Calls">{"TZS 63,142"}</:row>
          <:row label="Total">
            <b>{"TZS 413,142"}</b>
          </:row>
        </.facts>
        <:footer>Prices include VAT.</:footer>
      </.panel>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add panel
```

## Matumizi

```heex
<.panel>
  <:header title="Mwezi huu" description="Hadi leo" />
  <.facts>
    <:row label="Kifurushi">Kawaida</:row>
  </.facts>
  <:footer>Bei zinajumuisha kodi.</:footer>
</.panel>
```

## Muundo

```text
panel (:header, :footer)
├── facts (:row)
└── band

frame
└── frame_panel
    ├── frame_header: frame_title, frame_description
    └── frame_footer
```

## Panel au card

Tumia `framed={false}` ukurasa ukiwa tayari na visanduku vya kutosha. Tumia `card/1` kwa kitu kinachosimama peke yake.

## Mifano

### Wazi, bila fremu

Maudhui yale yale bila kisanduku.

```elixir
defmodule MyAppWeb.PanelOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex max-w-xl flex-col gap-8 p-6">
      <.band
        title="Today"
        note="Updated a minute ago"
      />
      <.panel id="panel-open" framed={false}>
        <:header
          title="December estimate"
          description="Up to 2 December"
        />
        <.facts>
          <:row label="Plan">{"TZS 350,000"}</:row>
          <:row label="Total">
            <b>{"TZS 413,142"}</b>
          </:row>
        </.facts>
        <:footer>Prices include VAT.</:footer>
      </.panel>
    </div>
    """
  end
end
```

### Fremu kuzunguka sehemu

Fremu laini kuzunguka paneli moja au zaidi za ndani.

```elixir
defmodule MyAppWeb.PanelFrame do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.frame id="frame" class="max-w-xl">
        <.frame_header>
          <.frame_title>Create your account</.frame_title>
          <.frame_description>
            We will send you a code.
          </.frame_description>
        </.frame_header>
        <.frame_panel>
          <.panel framed={false}>
            <.facts>
              <:row label="Plan">{"TZS 350,000"}</:row>
            </.facts>
          </.panel>
        </.frame_panel>
        <.frame_footer class="text-sm text-muted-foreground">
          You can change this later.
        </.frame_footer>
      </.frame>
    </div>
    """
  end
end
```

### Taarifa kwa safu wima

Kila jina liko juu ya thamani yake, kwa safu wima zinazotosha.

```elixir
defmodule MyAppWeb.PanelColumns do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Panel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.panel id="panel-columns">
        <:header title="December estimate" />
        <.facts layout="columns">
          <:row label="Plan">{"TZS 350,000"}</:row>
          <:row label="Total">{"TZS 413,142"}</:row>
          <:row label="Today">{"TZS 12,400"}</:row>
          <:row label="Calls">{"128"}</:row>
        </.facts>
      </.panel>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu. `panel/1` ni sehemu; `band/1` ni jina lenye mstari; `facts/1` ni orodha ya majina na thamani; `frame/1` na sehemu zake ni ganda la kijivu linaloshika masanduku.

```heex
<.panel>
  <:header title="Makadirio ya Desemba" description="Hadi 2 Des" />
  <.facts><:row label="Mpango">TZS 350,000</:row></.facts>
  <:footer>Bei zinajumuisha VAT.</:footer>
</.panel>
```

`framed` (kawaida `true`) huchora sanduku: mpaka, rangi ya kadi na pembe za `rounded-xl`. Kwa `framed={false}` sehemu ni wazi: hakuna sanduku, ni mistari tu chini ya kichwa na juu ya sehemu ya chini, ili ukurasa uwe na kadi chache. Inafanya kazi vivyo hivyo ndani ya `frame_panel` au kwenye ukurasa wazi. Kichwa ni `h2`; `heading` huweka kiwango kingine.

`<.facts layout="columns">` huweka kila jina juu ya thamani yake, kwa safu wima zinazotosha: kwa rekodi yenye thamani nyingi fupi.

## Marejeo ya API

### `<.panel>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `framed` | `boolean` | `true` | huchora sanduku. `false` ni mpangilio wazi. |
| `flush` | `boolean` | `false` | hakuna nafasi kuzunguka mwili, kwa jedwali au orodha. |
| `heading` | `"h2" \| "h3" \| "h4" \| "h5" \| "h6"` | `"h2"` | kipengele cha kichwa. Kawaida `h2`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<section>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `header` | `title`, `description` | kichwa. `title` na `description` ni sifa; yaliyomo ni vitendo mwishoni. |
| `inner_block` (Inahitajika) |  | mwili. |
| `footer` |  | sehemu ya chini. |

### `<.band>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `title` (Inahitajika) | `string` | `—` | jina. |
| `note` | `string` | `nil` | maelezo mwishoni. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

### `<.facts>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `layout` | `"rows" \| "columns"` | `"rows"` | `rows` (jina mwanzoni, thamani mwishoni) au `columns` (jina juu ya thamani, kwa safu wima zinazotosha). |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `row` (Inahitajika) | `label` | jina (`label`) na thamani; yaliyomo ni thamani. |

### `<.frame>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za fremu. |

### `<.frame_panel>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo. |

### `<.frame_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo. |

### `<.frame_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo. |

### `<.frame_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo. |

### `<.frame_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. Haipati kitovu.
