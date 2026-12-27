# Collapsible

Sehemu ambayo kichochezi kimoja huonyesha na kuficha, juu ya kipengele cha details cha kawaida.

```elixir
defmodule MyAppWeb.CollapsibleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button, only: [button_variants: 1]
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-2 p-6">
      <h3 class="text-sm font-semibold">Starred repositories</h3>
      <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/ui"}</div>
      <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/docs"}</div>
      <.collapsible id="collapsible-basic" class="group flex flex-col gap-2">
        <.collapsible_trigger
          id="collapsible-basic-trigger"
          class={button_variants(variant: "ghost", size: "sm") <> " self-start"}
        >
          <span class="group-open:hidden">Show 3 more</span>
          <span class="hidden group-open:inline">Show less</span>
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="flex flex-col gap-2">
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/billing"}</div>
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/sms-gateway"}</div>
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/dashboards"}</div>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add collapsible
```

## Matumizi

```heex
<.collapsible id="more">
  <.collapsible_trigger>Onyesha zaidi</.collapsible_trigger>
  <.collapsible_content>Sehemu iliyobaki.</.collapsible_content>
</.collapsible>
```

Kwa `on_open_change` seva inamiliki `open`; eneza `:let` kwenye kitufe.

## Muundo

```text
collapsible
├─ collapsible_trigger
└─ collapsible_content
```

## Ufikikaji

Kitufe kinaripoti kama iko wazi. Andika maandishi yenye maana katika hali zote mbili.

## Collapsible au accordion

Tumia `collapsible` kwa sehemu moja na `accordion` kwa seti ya sehemu zenye vichwa.

## Mifano

### Paneli ya mipangilio

Mipangilio ya kila siku inaonekana; mingine inasubiri nyuma ya kichwa.

```elixir
defmodule MyAppWeb.CollapsibleSettings do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.card>
        <.card_header>
          <.card_title>Call settings</.card_title>
        </.card_header>
        <.card_content class="grid gap-4">
          <.field
            :let={c}
            id="collapsible-settings-ring"
            name="ring"
            label="Ring for (seconds)"
          >
            <.input {c} type="number" value="20" />
          </.field>
          <.collapsible id="collapsible-settings" class="group grid gap-4">
            <.collapsible_trigger class="flex w-full items-center justify-between rounded-md text-sm font-medium">
              Advanced <.icon name="chevrons-up-down" />
            </.collapsible_trigger>
            <.collapsible_content class="grid gap-4">
              <.field
                :let={c}
                id="collapsible-settings-retry"
                name="retry"
                label="Retry after (minutes)"
              >
                <.input {c} type="number" value="5" />
              </.field>
              <.field
                :let={c}
                id="collapsible-settings-limit"
                name="limit"
                label="Calls at once"
              >
                <.input {c} type="number" value="3" />
              </.field>
            </.collapsible_content>
          </.collapsible>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

### Mti wa faili

Folda zinazofunguka moja ndani ya nyingine.

```elixir
defmodule MyAppWeb.CollapsibleFileTree do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.collapsible id="collapsible-tree-lib" open class="group">
        <.collapsible_trigger class="flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent">
          <.icon
            name="chevron-right"
            class="transition-transform group-open:rotate-90 rtl:-scale-x-100"
          />{"lib"}
        </.collapsible_trigger>
        <.collapsible_content class="ms-4 border-s ps-2">
          <.collapsible id="collapsible-tree-web" class="group/web">
            <.collapsible_trigger class="flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent">
              <.icon
                name="chevron-right"
                class="transition-transform group-open/web:rotate-90 rtl:-scale-x-100"
              />{"web"}
            </.collapsible_trigger>
            <.collapsible_content class="ms-4 border-s ps-2">
              <p class="flex items-center gap-2 px-2 py-1 text-sm">
                <.icon name="file-text" />{"router.ex"}
              </p>
            </.collapsible_content>
          </.collapsible>
          <p class="flex items-center gap-2 px-2 py-1 text-sm">
            <.icon name="file-text" />{"app.ex"}
          </p>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

### Inamilikiwa na seva

Seva ndiyo inamiliki hali ya wazi.

```elixir
defmodule MyAppWeb.CollapsibleServerOwned do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, changes: 0)}

  def handle_event("open-change", %{"open" => open}, socket) do
    {:noreply, assign(socket, open: open == "true", changes: socket.assigns.changes + 1)}
  end

  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col items-start gap-3 p-6" data-tick={@tick}>
      <div class="flex flex-wrap gap-2">
        <.button
          id="collapsible-server-open"
          variant="outline"
          size="sm"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="collapsible-server-close"
          variant="ghost"
          size="sm"
          phx-click="server-close"
          phx-target={@myself}
        >
          Close from the server
        </.button>
      </div>
      <p id="collapsible-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the section open.",
          else: "The server sees the section closed."}
      </p>
      <p id="collapsible-server-changes" class="text-sm text-muted-foreground">
        {gettext("Changes by the person: %{count}", count: @changes)}
      </p>
      <.collapsible
        :let={c}
        id="collapsible-server"
        open={@open}
        on_open_change="open-change"
        target={@myself}
        class="flex w-full flex-col gap-2"
      >
        <.collapsible_trigger
          {c}
          id="collapsible-server-trigger"
          label="Toggle details"
          class={button_variants(variant: "outline", size: "icon") <> " self-start"}
        >
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="rounded-md border px-4 py-3 text-sm">
          {gettext("Server updates: %{count}", count: @tick)}
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

### Hubaki wazi seva ikisasisha

Inabaki wazi seva ikisasisha ukurasa.

```elixir
defmodule MyAppWeb.CollapsibleTick do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button, only: [button_variants: 1]
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6" data-tick={@tick}>
      <.collapsible id="collapsible-tick" class="flex w-full max-w-sm flex-col gap-2">
        <.collapsible_trigger
          id="collapsible-tick-trigger"
          label="Toggle details"
          class={button_variants(variant: "outline", size: "icon") <> " self-start"}
        >
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="rounded-md border px-4 py-3 text-sm">
          <p id="collapsible-tick-count">
            {gettext("Server updates: %{count}", count: @tick)}
          </p>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Kichwa kinasomwa kutoka kulia.

```elixir
defmodule MyAppWeb.CollapsibleRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.collapsible id="collapsible-rtl">
        <.collapsible_trigger class="flex w-full items-center justify-between rounded-md border px-3 py-2 text-sm font-medium">
          Order details <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="mt-2 rounded-md border px-3 py-2 text-sm">
          Two items, delivered on Friday.
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Ni `<details>` ya kawaida: kichochezi ni `<summary>` yake, kwa hiyo kivinjari chenyewe hufungua na kufunga, na Enter na Space hufanya kazi bila msimbo wetu.

```heex
<.collapsible id="more">
  <.collapsible_trigger class={button_variants(variant: "ghost", size: "sm")}>
    Onyesha zaidi
  </.collapsible_trigger>
  <.collapsible_content>Sehemu iliyobaki ya orodha</.collapsible_content>
</.collapsible>
```

`<summary>` lazima iwe mtoto wa kwanza wa `<details>`, kwa hiyo kichochezi ni `<summary>` unayoipamba (`button_variants/1` hutoa madarasa ya kitufe), si kitufe ndani ya `<summary>`. Kikiwa na aikoni tu, kipe `label`.

### Nani anamiliki hali ya wazi

Bila `on_open_change`, kivinjari ndicho kinachomiliki. `open` ni hali ya kuanzia tu, na LiveView huiacha sifa ya `open` ya kipengele katika masasisho yanayofuata (`phx-mounted={JS.ignore_attributes("open")}`), kwa hiyo sehemu aliyoifungua mtu hubaki wazi seva inaposasisha kilicho ndani yake.

Kwa `on_open_change`, seva ndiyo inayomiliki. Mbofyo kwenye kichochezi hutuma tukio lenye `%{"id" => id, "open" => "true" | "false"}` (hali mpya, kama maandishi), na kidhibiti chako huweka `open`, ambayo uonyeshaji unaofuata huionyesha. Kichochezi kinahitaji tukio hilo hilo, kwa hiyo eneza ramani ya `:let` ya mzizi kwake:

```heex
<.collapsible :let={c} id="more" open={@open} on_open_change="toggle_more">
  <.collapsible_trigger {c}>Onyesha zaidi</.collapsible_trigger>
  <.collapsible_content>…</.collapsible_content>
</.collapsible>
```

Sehemu inayomilikiwa na seva, ikipokea usasishaji katika kipindi kifupi kati ya mbofyo na jibu la kidhibiti chako, inaweza kumulika mara moja.

## Marejeo ya API

### `<.collapsible>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Inahitajika kwa `on_open_change`, ambayo huirudisha kama `id`. |
| `open` | `boolean` | `false` | Hali ya wazi: hali ya kuanzia, au hali ya seva kwa `on_open_change`. |
| `on_open_change` | `any` | `nil` | Jina la tukio au `%JS{}`; seva ndiyo humiliki `open`. Hupokea `%{"id" => id, "open" => "true" \| "false"}`, hali ambayo mbofyo unaomba. |
| `target` | `any` | `nil` | `phx-target` kwa `on_open_change`. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `<details>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `collapsible_trigger` na `collapsible_content`. `:let` hutoa `%{for:, open:, on_open_change:, target:}`: ieneze kwenye kichochezi. |

### `<.collapsible_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Jina kwa teknolojia saidizi (`aria-label`). Linahitajika kichochezi kikiwa na aikoni tu. |
| `for` | `string` | `nil` | Kitambulisho cha mzizi, kutoka `:let` ya mzizi. |
| `open` | `boolean` | `false` | Hali ya wazi ya seva, kutoka `:let` ya mzizi. |
| `on_open_change` | `any` | `nil` | Kutoka `:let` ya mzizi. |
| `target` | `any` | `nil` | Kutoka `:let` ya mzizi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `<summary>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maudhui ya kichochezi. |

### `<.collapsible_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maudhui ya sehemu. |

## Kibodi

Mtindo: Disclosure (Show/Hide)

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Hufungua au hufunga sehemu inayodhibitiwa na kichochezi chenye kitovu |
| `Tab`, `Shift+Tab` | Huhamisha kitovu hadi kipengele kinachofuata au kilichotangulia kinachoweza kupewa kitovu |
