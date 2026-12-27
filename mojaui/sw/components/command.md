# Command

Sehemu ya kutafuta juu ya orodha ya amri, inayochujwa unapoandika; moja kwa moja au ndani ya dirisha kama palet ya amri.

```elixir
defmodule MyAppWeb.CommandInline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command

  def mount(socket), do: {:ok, assign(socket, tick: 0, last: nil, runs: 0)}

  def handle_event("run", %{"value" => value}, socket) do
    {:noreply, assign(socket, last: value, runs: socket.assigns.runs + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.command
        id="inline"
        on_select="run"
        target={@myself}
        class="max-w-[450px] rounded-lg border shadow-md"
      >
        <.command_input for="inline" />
        <.command_empty for="inline" />
        <.command_list for="inline">
          <.command_group
            for="inline"
            key="suggestions"
            heading="Suggestions"
          >
            <.command_item for="inline" value="calendar" icon="calendar">
              Calendar
            </.command_item>
            <.command_item for="inline" value="search-emoji" icon="smile">
              Search Emoji
            </.command_item>
            <.command_item for="inline" value="calculator" icon="calculator">
              Calculator
            </.command_item>
          </.command_group>
          <.command_separator for="inline" />
          <.command_group for="inline" key="settings" heading="Settings">
            <.command_item for="inline" value="profile" icon="user" shortcut="mod+p">
              Profile
            </.command_item>
            <.command_item for="inline" value="billing" icon="credit-card" hint="mod+b">
              Billing
            </.command_item>
            <.command_item for="inline" value="settings" icon="settings" hint="mod+s">
              Settings
            </.command_item>
          </.command_group>
        </.command_list>
      </.command>
      <p class="text-sm text-muted-foreground">
        Last command:
        <span id="inline-last" class="font-medium text-foreground">{@last}</span>
        <span id="inline-runs" class="sr-only">{@runs}</span>
      </p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add command
```

## Matumizi

```heex
<.command id="palette">
  <.command_input for="palette" />
  <.command_empty for="palette" />
  <.command_list for="palette">
    <.command_group for="palette" key="pages" heading="Kurasa">
      <.command_item for="palette" value="home">Mwanzo</.command_item>
    </.command_group>
  </.command_list>
</.command>
```

`on_select` inapokea thamani ya kipengee kilichochaguliwa.

## Muundo

```text
command | command_dialog
├─ command_input
├─ command_empty
└─ command_list
   ├─ command_group
   │  └─ command_item
   └─ command_separator
```

Kila sehemu inachukua `for`, kitambulisho cha `command`.

## Ufikikaji

Kitovu kinabaki kwenye sehemu ya kutafuta huku mishale ikisogeza mwangaza.

## Mifano

### Dirisha linalofunguliwa na njia ya mkato

Dirisha la amri linalofunguliwa na kitufe au njia ya mkato.

```elixir
defmodule MyAppWeb.CommandDialog do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command
  import MyAppWeb.Components.UI.Input

  def mount(socket) do
    {:ok, assign(socket, tick: 0, open: false, last: nil, runs: 0, open_events: 0)}
  end

  def handle_event("palette-open", %{"open" => open}, socket) do
    {:noreply, assign(socket, open: open, open_events: socket.assigns.open_events + 1)}
  end

  def handle_event("run", %{"value" => value}, socket) do
    {:noreply,
     assign(socket,
       last: value,
       runs: socket.assigns.runs + 1,
       open: false
     )}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.input
        id="palette-other-field"
        type="text"
        class="w-full max-w-80"
        placeholder="Focus me, then press the shortcut"
      />
      <.command_dialog
        id="palette"
        shortcut="mod+k"
        open={@open}
        on_open_change="palette-open"
        on_select="run"
        target={@myself}
        content_class="sm:max-w-[425px]"
      >
        <:trigger>Search commands…</:trigger>
        <.command_input for="palette" autofocus />
        <.command_empty for="palette" />
        <.command_list for="palette">
          <.command_group
            for="palette"
            key="suggestions"
            heading="Suggestions"
          >
            <.command_item for="palette" value="calendar" icon="calendar">
              Calendar
            </.command_item>
            <.command_item for="palette" value="search-emoji" icon="smile">
              Search Emoji
            </.command_item>
            <.command_item for="palette" value="calculator" icon="calculator">
              Calculator
            </.command_item>
          </.command_group>
          <.command_separator for="palette" />
          <.command_group for="palette" key="settings" heading="Settings">
            <.command_item for="palette" value="profile" icon="user" hint="mod+p">
              Profile
            </.command_item>
            <.command_item for="palette" value="billing" icon="credit-card" hint="mod+b">
              Billing
            </.command_item>
            <.command_item for="palette" value="settings" icon="settings" hint="mod+s">
              Settings
            </.command_item>
            <.command_item for="palette" value="tick" icon="bell">
              {gettext("Server updates: %{count}", count: @tick)}
            </.command_item>
          </.command_group>
        </.command_list>
      </.command_dialog>
      <p class="text-sm text-muted-foreground">
        Last command:
        <span id="palette-last" class="font-medium text-foreground">{@last}</span>
        <span id="palette-runs" class="sr-only">{@runs}</span>
      </p>
      <p id="palette-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the dialog open.",
          else: "The server sees the dialog closed."}
      </p>
      <span id="palette-open-events" class="sr-only">{@open_events}</span>
    </div>
    """
  end
end
```

### Makundi

Vichwa vinapanga amri na mstari unatenganisha makundi.

```elixir
defmodule MyAppWeb.CommandGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.command id="command-groups" class="rounded-lg border shadow-md">
        <.command_input for="command-groups" />
        <.command_empty for="command-groups" />
        <.command_list for="command-groups">
          <.command_group for="command-groups" key="pages" heading="Pages">
            <.command_item for="command-groups" value="home" icon="layout-dashboard">
              Home
            </.command_item>
            <.command_item for="command-groups" value="calls" icon="phone">
              Calls
            </.command_item>
          </.command_group>
          <.command_separator for="command-groups" />
          <.command_group for="command-groups" key="people" heading="People">
            <.command_item for="command-groups" value="contacts" icon="contact">
              Contacts
            </.command_item>
            <.command_item for="command-groups" value="team" icon="users">
              Team
            </.command_item>
          </.command_group>
        </.command_list>
      </.command>
    </div>
    """
  end
end
```

### Njia za mkato

Njia ya mkato mwishoni mwa kipengee huiendesha kutoka kibodi.

```elixir
defmodule MyAppWeb.CommandShortcuts do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.command id="command-shortcuts" class="rounded-lg border shadow-md">
        <.command_input for="command-shortcuts" />
        <.command_empty for="command-shortcuts" />
        <.command_list for="command-shortcuts">
          <.command_group
            for="command-shortcuts"
            key="actions"
            heading="Actions"
          >
            <.command_item for="command-shortcuts" value="new" icon="plus" hint="mod+n">
              New contact
            </.command_item>
            <.command_item for="command-shortcuts" value="search" icon="search" hint="mod+f">
              Search calls
            </.command_item>
            <.command_item for="command-shortcuts" value="settings" icon="settings" hint="mod+s">
              Open settings
            </.command_item>
          </.command_group>
        </.command_list>
      </.command>
    </div>
    """
  end
end
```

### Inayosogea

Orodha ndefu inasogea ndani ya kisanduku.

```elixir
defmodule MyAppWeb.CommandScrollable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.command id="command-scrollable" class="rounded-lg border shadow-md">
        <.command_input for="command-scrollable" />
        <.command_empty for="command-scrollable" />
        <.command_list for="command-scrollable">
          <.command_group
            for="command-scrollable"
            key="branches"
            heading="Branches"
          >
            <.command_item :for={n <- 1..20} for="command-scrollable" value={"branch-#{n}"}>
              {gettext("Branch %{n}", n: n)}
            </.command_item>
          </.command_group>
        </.command_list>
      </.command>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Ikoni zinaanzia kulia.

```elixir
defmodule MyAppWeb.CommandRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-md p-6">
      <.command id="command-rtl" class="rounded-lg border shadow-md">
        <.command_input for="command-rtl" />
        <.command_empty for="command-rtl" />
        <.command_list for="command-rtl">
          <.command_group
            for="command-rtl"
            key="suggestions"
            heading="Suggestions"
          >
            <.command_item for="command-rtl" value="calendar" icon="calendar">
              Calendar
            </.command_item>
            <.command_item for="command-rtl" value="billing" icon="credit-card">
              Billing
            </.command_item>
          </.command_group>
        </.command_list>
      </.command>
    </div>
    """
  end
end
```

## Kuhusu

Tabia yake (uchujaji, kibodi, unagazaji wa orodha, mkato wa kufungua) inatoka kwa `ui-command` ya UI SDK; umbo ni la command ya shadcn/ui. Command haina `value` wala `open` ya seva — unagazaji na maandishi ya kutafuta ni ya mtumiaji — kwa hiyo kifuniko chake hubeba `on_select` pekee, na vipengee vilivyo ndani hubaki havijasasishwa: seva inaweza kubadilisha vipengee, vichwa na maandishi orodha ikitumika.

```heex
<.command id="palette" on_select="run">
  <.command_input for="palette" />
  <.command_list for="palette">
    <.command_empty for="palette" />
    <.command_group for="palette" key="suggestions" heading="Mapendekezo">
      <.command_item for="palette" value="calendar" icon="calendar">Kalenda</.command_item>
    </.command_group>
  </.command_list>
</.command>
```

Kuandika huchuja orodha kwa mechi changarawe isiyojali herufi kikuu wala matone. `on_select` (jina la tukio au `%JS{}`) hupokea `%{"id" => id, "value" => value}` kwa kila njia ya kuendesha amri: kubofya, `Enter` kwenye kilichoangazwa, au `shortcut` ya kipengee chenyewe (kubonyezwa popote orodha iko kwenye ukurasa). Amri ni kitendo, si sehemu ya fomu: hakuna kinachotumwa wala hakirudishwi. Kipengee chenye `navigate`, `patch` au `href` ni kiungo.

`command_dialog` huweka orodha ileile kwenye `dialog` ya modal, ikifunguliwa na kitufe chake au `shortcut` — `"mod+k"` ni Command-K kwenye Apple na Control-K mahali pengine. Mkato hupiga hata ukiwa unaandika kwenye sehemu nyingine, lakini kwa kishikizo chake tu, kwa hiyo kuandika kawaida hakufungui. Kitovu hurudi kwenye kilichokuwa nacho kabla dirisha halijafunguka:

```heex
<.command_dialog id="palette" shortcut="mod+k" open={@palette}
  on_open_change="palette" on_select="run">
  <:trigger>Tafuta amri…</:trigger>
  <.command_input for="palette" autofocus />
  <.command_list for="palette">…</.command_list>
</.command_dialog>
```

Kila sehemu huchukua `for`, `id` ya `command` au `command_dialog` yake, na hutengeneza kitambulisho chake kutoka nacho, kama sehemu za `dialog`.

## Marejeo ya API

### `<.command>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha command. `<ui-command>` ni `"<id>-command"`; vipengee hupata vitambulisho kutoka nacho. |
| `on_select` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_select`. |
| `class` | `any` | `nil` | Huunganishwa na `<ui-command>`. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | The parts: `command_input`, `command_list`… |

### `<.command_dialog>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha dirisha; kila sehemu huchukua kama `for`. |
| `open` | `boolean` | `false` | Dirisha liko wazi. Seva ndiyo inayolimiliki; kubadilisha hakutumi tukio. |
| `on_open_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "open" => boolean}`. |
| `on_select` | `any` | `nil` | Kama kwenye `command`. |
| `target` | `any` | `nil` | `phx-target` kwa matukio yote. |
| `shortcut` | `string` | `nil` | Muunganiko wa vitufe unaufungua dirisha, kama `"mod+k"`. |
| `label` | `string` | `nil` | Jina la dirisha kwa visoma skrini; chaguo-msingi "Palet ya amri". |
| `description` | `string` | `nil` | Maelezo ya dirisha; chaguo-msingi "Tafuta amri ya kuendesha". |
| `trigger_class` | `any` | `nil` | Huunganishwa na kitufe cha kufungua. |
| `content_class` | `any` | `nil` | Huunganishwa na dirisha. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the wrapper. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `trigger` |  | The trigger button's content. Defaults to a search icon and "Search…". |
| `inner_block` (Inahitajika) |  | The command's parts (`for` is the dialog's `id`). |

### `<.command_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya command. |
| `placeholder` | `string` | `nil` | Huonyeshwa kwenye sehemu tupu; chaguo-msingi "Andika amri au tafuta…". |
| `label` | `string` | `nil` | Jina la sehemu kwa visoma skrini; chaguo-msingi `placeholder`. |
| `autofocus` | `boolean` | `false` | Kitovu cha kwanza cha dirisha kinaangukia hapa. |
| `disabled` | `boolean` | `false` | Huzima sehemu. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `<input>`. |

### `<.command_list>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.command_empty>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | The message; defaults to the translated "No results". |

### `<.command_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `key` (Inahitajika) | `string` | `—` | Kitambulisho cha kundi; cha kipekee ndani ya command. |
| `heading` | `string` | `nil` | Kichwa cha kundi na jina lake kwa visoma skrini; acha kwa kundi lisilo na jina. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | The group's `command_item`s. |

### `<.command_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `value` (Inahitajika) | `string` | `—` | Thamani ya amri; ndiyo inatumwa na `on_select` na kutengeneza kitambulisho. |
| `label` | `string` | `nil` | Maandishi yanayochujwa; chaguo-msingi ni maandishi ya kipengee. |
| `icon` | `string` | `nil` | Aikoni ya ndani, hutolewa kabla ya maandishi. |
| `keywords` | `string` | `nil` | Maneno ya ziada yanayochujwa, kutenganishwa na nafasi au mkato. |
| `shortcut` | `string` | `nil` | Muunganiko wa vitufe unaouendesha; huonyeshwa mwishoni na kusomwa kama `aria-keyshortcuts`. |
| `hint` | `string` | `nil` | Muunganiko unaonyeshwa tu — hauhudumii kitufe chochote. |
| `disabled` | `boolean` | `false` | Huzima kipengee. |
| `navigate` | `string` | `nil` | Makes the item a `navigate` link. |
| `patch` | `string` | `nil` | Makes the item a `patch` link. |
| `href` | `any` | `nil` | Makes the item an `href` link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | The item's text. |

### `<.command_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `id` | `string` | `nil` | Defaults to `"<for>-command-separator"`. Give each further separator in one command its own. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Kibodi

Mtindo: Combobox

| Kitufe | Kitendo |
| --- | --- |
| Herufi | Huchuja orodha |
| `ArrowDown`, `ArrowUp` | Huangaza amri inayofuata au iliyotangulia, ukiruka mwishoni; kitovu hubaki kwenye sehemu |
| `Enter` | Huendesha amri iliyoangazwa |
| `Escape` | Hufuta maandishi ya kutafuta, kisha hurudi ukurasa mmoja; bila hayo, dirisha linafungwa |
| `Backspace` sehemu ikiwa tupu | Hurudi ukurasa mmoja |
| `shortcut` ya amri | Huendesha orodha iko kwenye ukurasa |
| `shortcut` ya `command_dialog` | Hufungua dirisha, kutoka popote kwenye ukurasa |
