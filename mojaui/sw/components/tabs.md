# Tabs

Paneli za maudhui mahali pamoja, zinazoonyeshwa moja baada ya nyingine kwa safu ya vichupo, ambazo seva huendelea kuzisasisha; na viungo vya umbo hilohilo kwa vichupo vinavyobadilisha URL.

```elixir
defmodule MyAppWeb.TabsBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  # No on_change: the selection lives in the browser.
  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-6">
      <.tabs id="tabs-basic" value="account">
        <.tabs_list for="tabs-basic" label="Account settings">
          <.tabs_trigger for="tabs-basic" value="account">
            Account
          </.tabs_trigger>
          <.tabs_trigger for="tabs-basic" value="password">
            Password
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for="tabs-basic" value="account" selected>
          <div class="flex flex-col gap-6 rounded-xl border bg-card py-6 text-card-foreground shadow-sm">
            <div class="grid gap-1.5 px-6">
              <h3 class="leading-none font-semibold">Account</h3>
              <p class="text-sm text-muted-foreground">
                Make changes to your account here. Click save when you're done.
              </p>
            </div>
            <div class="grid gap-6 px-6">
              <div class="grid gap-3">
                <.label for="tabs-basic-name">Name</.label>
                <.input id="tabs-basic-name" name="name" />
              </div>
              <div class="grid gap-3">
                <.label for="tabs-basic-username">Username</.label>
                <.input id="tabs-basic-username" name="username" />
              </div>
            </div>
            <div class="flex items-center px-6">
              <.button>Save changes</.button>
            </div>
          </div>
        </.tabs_content>
        <.tabs_content for="tabs-basic" value="password">
          <div class="flex flex-col gap-6 rounded-xl border bg-card py-6 text-card-foreground shadow-sm">
            <div class="grid gap-1.5 px-6">
              <h3 class="leading-none font-semibold">Password</h3>
              <p class="text-sm text-muted-foreground">
                Change your password here. After saving, you'll be logged out.
              </p>
            </div>
            <div class="grid gap-6 px-6">
              <div class="grid gap-3">
                <.label for="tabs-basic-current">Current password</.label>
                <.input id="tabs-basic-current" name="current" type="password" />
              </div>
              <div class="grid gap-3">
                <.label for="tabs-basic-new">New password</.label>
                <.input id="tabs-basic-new" name="new" type="password" />
              </div>
            </div>
            <div class="flex items-center px-6">
              <.button>Save password</.button>
            </div>
          </div>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add tabs
```

## Matumizi

Orodha na kila paneli zinapokea `for` yenye id ya tabs. Weka `selected` kwenye paneli ya kwanza iliyo wazi.

```heex
<.tabs id="settings" value="account">
  <.tabs_list for="settings" label="Mipangilio">
    <.tabs_trigger for="settings" value="account">Akaunti</.tabs_trigger>
  </.tabs_list>
  <.tabs_content for="settings" value="account" selected>Akaunti yako.</.tabs_content>
</.tabs>
```

## Muundo

```text
tabs
├── tabs_list
│   └── tabs_trigger
└── tabs_content
```

## Tabs au urambazaji

Tumia `nav_tabs/1` kila kichupo kinapokuwa ukurasa wake wenye anwani.

## Mifano

### Mstari

Mstari chini ya kichupo kilicho wazi badala ya kisanduku chenye rangi.

```elixir
defmodule MyAppWeb.TabsLine do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.tabs id={"#{@id}-tabs"} value="all">
        <.tabs_list for={"#{@id}-tabs"} variant="line" label="Orders">
          <.tabs_trigger for={"#{@id}-tabs"} value="all">All</.tabs_trigger>
          <.tabs_trigger for={"#{@id}-tabs"} value="open">
            Open
          </.tabs_trigger>
          <.tabs_trigger for={"#{@id}-tabs"} value="done">
            Done
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for={"#{@id}-tabs"} value="all" selected>
          <p class="py-4 text-sm">12 orders.</p>
        </.tabs_content>
        <.tabs_content for={"#{@id}-tabs"} value="open">
          <p class="py-4 text-sm">3 orders to pack.</p>
        </.tabs_content>
        <.tabs_content for={"#{@id}-tabs"} value="done">
          <p class="py-4 text-sm">9 orders delivered.</p>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

### Wima, uchaguzi wa mkono

Vichupo vilivyopangwa pembeni.

```elixir
defmodule MyAppWeb.TabsVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs

  # Up and Down move focus; Enter or Space selects. Integrations is disabled.
  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.tabs id="tabs-vertical" value="general" orientation="vertical" activation="manual">
        <.tabs_list for="tabs-vertical" label="Preferences">
          <.tabs_trigger for="tabs-vertical" value="general">
            General
          </.tabs_trigger>
          <.tabs_trigger for="tabs-vertical" value="security">
            Security
          </.tabs_trigger>
          <.tabs_trigger for="tabs-vertical" value="integrations" disabled>
            Integrations
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for="tabs-vertical" value="general" class="text-sm" selected>
          Choose your language, time zone and the page you start on.
        </.tabs_content>
        <.tabs_content for="tabs-vertical" value="security" class="text-sm">
          Manage passkeys, signed-in sessions and recovery codes.
        </.tabs_content>
        <.tabs_content for="tabs-vertical" value="integrations" class="text-sm">
          Connect your calendar and chat apps.
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

### Aikoni

Aikoni kabla ya jina la kila kichupo.

```elixir
defmodule MyAppWeb.TabsIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Tabs

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.tabs id={"#{@id}-tabs"} value="calls">
        <.tabs_list for={"#{@id}-tabs"} label="Inbox">
          <.tabs_trigger for={"#{@id}-tabs"} value="calls">
            <.icon name="phone" />Calls
          </.tabs_trigger>
          <.tabs_trigger for={"#{@id}-tabs"} value="messages">
            <.icon name="mail" />Messages
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for={"#{@id}-tabs"} value="calls" selected>
          <p class="py-4 text-sm">Two missed calls.</p>
        </.tabs_content>
        <.tabs_content for={"#{@id}-tabs"} value="messages">
          <p class="py-4 text-sm">No new messages.</p>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

### Imezimwa

Kichupo kisichoweza kufunguliwa bado.

```elixir
defmodule MyAppWeb.TabsDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.tabs id={"#{@id}-tabs"} value="details">
        <.tabs_list for={"#{@id}-tabs"} label="Order steps">
          <.tabs_trigger for={"#{@id}-tabs"} value="details">
            Details
          </.tabs_trigger>
          <.tabs_trigger for={"#{@id}-tabs"} value="receipt" disabled>
            Receipt
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for={"#{@id}-tabs"} value="details" selected>
          <p class="py-4 text-sm">The receipt opens after payment.</p>
        </.tabs_content>
        <.tabs_content for={"#{@id}-tabs"} value="receipt">
          <p class="py-4 text-sm">Receipt</p>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

### Kichupo kilichochaguliwa na seva

Seva inajua kichupo kipi kiko wazi.

```elixir
defmodule MyAppWeb.TabsServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "overview", changes: 0)}

  @impl true
  def handle_event("set", %{"tab" => tab}, socket), do: {:noreply, assign(socket, :value, tab)}

  # on_change: the person's choice.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-4">
      <.tabs id="tabs-server" value={@value} on_change="changed" target={@myself}>
        <.tabs_list for="tabs-server" label="Report">
          <.tabs_trigger for="tabs-server" value="overview">
            Overview
          </.tabs_trigger>
          <.tabs_trigger for="tabs-server" value="analytics">
            Analytics
          </.tabs_trigger>
          <.tabs_trigger for="tabs-server" value="reports">
            Reports
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content
          :for={{value, text} <- panels()}
          for="tabs-server"
          value={value}
          selected={value == @value}
          class="rounded-xl border p-4 text-sm"
        >
          <p>{text}</p>
          <p id={"tabs-server-#{value}-tick"} class="text-muted-foreground">
            {gettext("Server updates: %{count}", count: @tick)}
          </p>
        </.tabs_content>
      </.tabs>
      <div class="flex flex-wrap gap-2">
        <.button
          id="tabs-server-set-reports"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-tab="reports"
          phx-target={@myself}
        >
          Show reports
        </.button>
        <.button
          id="tabs-server-set-overview"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-tab="overview"
          phx-target={@myself}
        >
          Show overview
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="tabs-server-value" class="font-medium text-foreground">{@value}</span>
        <span id="tabs-server-changes" class="sr-only">{@changes}</span>
      </p>
    </div>
    """
  end

  defp panels do
    [
      {"overview", "Calls, visitors and sign-ups for the last 30 days."},
      {"analytics", "Where your visitors come from and what they read."},
      {"reports", "Monthly reports, ready to download."}
    ]
  end
end
```

### Paneli ambazo seva inasasisha

Paneli inayoendelea kusasishwa na seva.

```elixir
defmodule MyAppWeb.TabsLivePanel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, params: %{"note" => ""}, errors: %{})}

  @impl true
  def handle_event("validate", %{"note" => params}, socket) do
    {:noreply, assign(socket, params: params, errors: validate(params))}
  end

  defp validate(%{"note" => note}) do
    if String.length(String.trim(note)) in 1..2,
      do: %{"note" => "A note needs at least 3 characters."},
      else: %{}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.tabs id="tabs-live" value="notes">
        <.tabs_list for="tabs-live" variant="line" label="Call">
          <.tabs_trigger for="tabs-live" value="notes">Notes</.tabs_trigger>
          <.tabs_trigger for="tabs-live" value="activity">
            Activity
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for="tabs-live" value="notes" class="pt-2" selected>
          <p id="tabs-live-elapsed" class="mb-4 text-sm text-muted-foreground">
            {gettext("Call time: %{s} s", s: @tick)}
          </p>
          <form id="tabs-live-form" phx-change="validate" phx-target={@myself}>
            <.field
              :let={c}
              id="tabs-live-note"
              name="note[note]"
              value={@params["note"]}
              label="Note"
              errors={List.wrap(@errors["note"])}
            >
              <.input {c} autocomplete="off" />
            </.field>
          </form>
        </.tabs_content>
        <.tabs_content for="tabs-live" value="activity" class="pt-2">
          <ul id="tabs-live-rows" class="grid gap-1 text-sm">
            <li :for={n <- rows(@tick)} id={"tabs-live-row-#{n}"}>
              {gettext("Update %{n}", n: n)}
            </li>
          </ul>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end

  defp rows(tick), do: Enum.to_list(tick..max(tick - 2, 0)//-1)
end
```

### Viungo vinavyobadilisha URL

Viungo vyenye umbo la vichupo kwa kurasa zenye anwani zake.

```elixir
defmodule MyAppWeb.TabsNav do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs

  # Each link patches the URL (`?section=…`). The example route passes the
  # query to the example as `params`; the current link gets aria-current.
  @impl true
  def render(assigns) do
    assigns = assign(assigns, :section, section(assigns[:params]))

    ~H"""
    <div id={@id} class="flex flex-col gap-4">
      <.nav_tabs id="tabs-nav" label="Settings" value={@section}>
        <:item value="profile" patch="?section=profile">Profile</:item>
        <:item value="billing" patch="?section=billing">Billing</:item>
        <:item value="team" patch="?section=team">Team</:item>
      </.nav_tabs>
      <p id="tabs-nav-section" class="text-sm text-muted-foreground">
        {gettext("Section: %{name}", name: @section)}
      </p>
    </div>
    """
  end

  defp section(%{"section" => s}) when s in ~w(profile billing team), do: s
  defp section(_params), do: "profile"
end
```

### Kulia kwenda kushoto

Kichupo cha kwanza kiko kulia na vitufe vya mishale vinafuata.

```elixir
defmodule MyAppWeb.TabsRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm">
      <.tabs id={"#{@id}-tabs"} value="one">
        <.tabs_list for={"#{@id}-tabs"} label="الطلبات">
          <.tabs_trigger for={"#{@id}-tabs"} value="one">{"الكل"}</.tabs_trigger>
          <.tabs_trigger for={"#{@id}-tabs"} value="two">{"مفتوحة"}</.tabs_trigger>
        </.tabs_list>
        <.tabs_content for={"#{@id}-tabs"} value="one" selected>
          <p class="py-4 text-sm">{"كل الطلبات."}</p>
        </.tabs_content>
        <.tabs_content for={"#{@id}-tabs"} value="two">
          <p class="py-4 text-sm">{"الطلبات المفتوحة."}</p>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya vichupo vya UI SDK (`import "moja_ui/tabs"`). Paneli zinabaki hai, kwa hiyo fomu, safu zinazoingia na masasisho ya seva ndani yake zinaendelea kufanya kazi.

```heex
<.tabs id="account-tabs" value={@tab} on_change="tab">
  <.tabs_list for="account-tabs" label="Mipangilio ya akaunti">
    <.tabs_trigger for="account-tabs" value="account">Akaunti</.tabs_trigger>
    <.tabs_trigger for="account-tabs" value="password">Nenosiri</.tabs_trigger>
  </.tabs_list>
  <.tabs_content for="account-tabs" value="account">…</.tabs_content>
  <.tabs_content for="account-tabs" value="password">…</.tabs_content>
</.tabs>
```

Kila sehemu inapokea `for`, yaani `id` ya `tabs` yake. Vijenzi vya kazi havishirikiani muktadha, na UI SDK inahitaji `id` thabiti kutoka kwa seva kwenye kila sehemu, kwa hiyo kila sehemu inatengeneza `id` yake kutoka kwake: `account-tabs-list`, `account-tabs-trigger-account`, `account-tabs-trigger-account-button`, `account-tabs-content-account`. Kichupo na paneli yake hushiriki `value` moja, ambayo pia inaingia kwenye `id` hizo, kwa hiyo tumia herufi, tarakimu, `-` na `_` tu (kingine chochote kinakuwa `-`).

### Kichupo kilichochaguliwa

- Seva ndiyo inayomiliki `value`. Ikibadilisha, kichupo hicho huchaguliwa bila tukio lolote kurudi kwa seva (`pushCount` haibadiliki).
- Mtumiaji akichagua kichupo (kwa kubofya, au kwa kitufe cha mshale uchaguzi ukiwa wa moja kwa moja), `on_change` inapokea `%{"id" => "account-tabs", "value" => "password"}`, ili hali ya seva ifuate. Bila `on_change` seva haiambiwi, na uchaguzi unabaki kwenye kivinjari.
- `activation="manual"` husogeza kitovu kwa vitufe vya mishale na huchagua kwa `Enter` au `Space`, kwa paneli zinazochelewa kuonekana.
- Kabla LiveView haijaunganishwa, vipengele vya UI SDK bado havijafafanuliwa: vichupo havionyeshi uchaguzi na kila paneli imefichwa, isipokuwa yenye `selected`: iweke kwenye paneli ya `value`, ili isichelewe kuonekana.

### Viungo vyenye umbo la vichupo

Safu ya viungo vinavyobadilisha URL (`patch` au `navigate`) ni urambazaji, si orodha ya vichupo: kila kiungo hufungua ukurasa wake. Tumia `nav_tabs/1` kwa hilo. Inatoa `<nav>` yenye viungo vya kawaida kwa umbo lilelile, huweka alama `aria-current="page"` kwenye kiungo cha sasa, na hufikiwa kwa `Tab` kama kiungo kingine chochote.

## Marejeo ya API

### `<.tabs>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya vichupo. Kila sehemu inaipokea kama `for` na kutengeneza `id` yake kutoka kwake. |
| `value` | `any` | `nil` | `value` ya kichupo kilichochaguliwa (neno au atomu). Seva ndiyo inayoimiliki; ikibadilisha, kichupo hicho huchaguliwa na hakuna tukio linalorudi. `nil` huchagua kichupo cha kwanza kinachoruhusiwa. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akichagua kichupo: `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | vitufe vipi vya mishale vinasogeza kati ya vichupo, na mpangilio: safu juu ya paneli, au safu wima kando yake. |
| `activation` | `"automatic" \| "manual"` | `"automatic"` | `automatic` huchagua kichupo mara vitufe vya mishale vinapokifikia. `manual` husubiri `Enter` au `Space`. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kipengele cha vichupo, kinachopanga orodha na paneli. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko, ambacho ni `display: contents`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `tabs_list` moja na paneli za `tabs_content`. |

### `<.tabs_list>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `tabs` ambayo sehemu hii ni yake. |
| `label` | `string` | `nil` | jina la orodha ya vichupo kwa teknolojia saidizi (`aria-label`). Liweke ukurasa usipokuwa na kichwa kinachotaja vichupo. |
| `variant` | `"default" \| "line"` | `"default"` | `default`: kichupo kilichochaguliwa kinakaa juu ya njia yenye rangi hafifu. `line`: mstari chini yake ndio alama. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za `tabs_trigger`. |

### `<.tabs_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `tabs` ambayo sehemu hii ni yake. |
| `value` (Inahitajika) | `any` | `—` | huunganisha kichupo na `tabs_content` yenye thamani ileile (neno au atomu). |
| `disabled` | `boolean` | `false` | kichupo hakiwezi kuchaguliwa. Kinabaki kufikiwa kwa vitufe vya mishale, kama APG inavyotaka. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kitufe cha kichupo. |
| `rest` | `global` | `—` | sifa nyingine kwenye kitufe cha kichupo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi ya kichupo, na aikoni ukipenda. |

### `<.tabs_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `tabs` ambayo sehemu hii ni yake. |
| `value` (Inahitajika) | `any` | `—` | `value` ya `tabs_trigger` ambayo paneli hii ni yake. |
| `selected` | `boolean` | `false` | huonyesha paneli kabla hati (script) haijafika. Iweke kwenye paneli ya `value` ya vichupo; ukurasa ukishaunganishwa, `value` pekee ndiyo inayoamua. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya paneli. |

### `<.nav_tabs>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | `id` ya `<nav>`, si lazima. |
| `label` (Inahitajika) | `string` | `—` | jina la urambazaji kwa teknolojia saidizi (`aria-label` kwenye `<nav>`). |
| `value` | `any` | `nil` | `value` ya kiungo cha sasa, kinachopata `aria-current="page"`. |
| `variant` | `"default" \| "line"` | `"default"` | kama kwenye `tabs_list`. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye safu ya viungo. |
| `rest` | `global` | `—` | sifa nyingine kwenye `<nav>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `item` (Inahitajika) | `value`, `navigate`, `patch`, `href`, `class` | kiungo kimoja, chenye `value` na `navigate`, `patch` au `href`. |

## Kibodi

Mtindo: Tabs

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huingiza kitovu kwenye orodha ya vichupo, kwenye kichupo kilichochaguliwa; kutoka hapo, kwenye paneli iliyochaguliwa |
| `ArrowRight`, `ArrowLeft` | Huhamishia kitovu kwenye kichupo kinachofuata au kilichotangulia na kukichagua (vichupo vya mlalo). Kitovu huzunguka pande zote mbili |
| `ArrowDown`, `ArrowUp` | Huhamishia kitovu kwenye kichupo kinachofuata au kilichotangulia na kukichagua (vichupo vya wima) |
| `Home`, `End` | Huhamishia kitovu kwenye kichupo cha kwanza au cha mwisho na kukichagua |
| `Enter`, `Space` | Huchagua kichupo chenye kitovu (kwa `activation="manual"`) |

`nav_tabs` ni viungo vya kawaida: `Tab` husogeza kati yake, na `Enter` hufuata kiungo.
