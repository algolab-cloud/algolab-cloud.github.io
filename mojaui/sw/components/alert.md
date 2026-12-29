# Alert

Ujumbe mfupi unaojitokeza kwenye ukurasa, wenye kichwa, maelezo na aikoni ya hiari, katika aina tano.

```elixir
defmodule MyAppWeb.AlertBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl items-start gap-4 p-6">
      <.alert>
        <:icon><.icon name="circle-check" /></:icon>
        <.alert_title>Payment received</.alert_title>
        <.alert_description>
          The invoice was marked as paid and a receipt was sent.
        </.alert_description>
      </.alert>
      <.alert>
        <:icon><.icon name="info" /></:icon>
        <.alert_title>Heads up</.alert_title>
        <.alert_description>
          You can change the currency of an account in its settings.
        </.alert_description>
      </.alert>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add alert
```

## Matumizi

```heex
<.alert>
  <:icon><.icon name="info" /></:icon>
  <.alert_title>Angalizo</.alert_title>
  <.alert_description>Mabadiliko yako yamehifadhiwa.</.alert_description>
</.alert>
```

## Muundo

```text
alert
├─ :icon
├─ alert_title
└─ alert_description
```

Hakuna sehemu ya kitendo: weka kitufe kwa `class="absolute end-3 top-3"` na uipe tahadhari `relative pe-28`.

## Ufikikaji

Tahadhari ya kawaida ina `role="status"` na ya kuharibu ina `role="alert"`, ambayo kisoma skrini huisoma mara moja. Usitegemee rangi peke yake: sema maana kwenye kichwa.

## Alert au toast

`alert` hubaki kwenye ukurasa karibu na inachohusu. Toast (`sonner`) huripoti jambo lililotokea sasa hivi kisha hutoweka.

## Mifano

### Ya hatari

Kwa jambo lililoshindikana na linalohitaji mtu kuchukua hatua.

```elixir
defmodule MyAppWeb.AlertDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl items-start gap-4 p-6">
      <.alert variant="destructive">
        <:icon><.icon name="circle-alert" /></:icon>
        <.alert_title>Payment failed</.alert_title>
        <.alert_description>
          <p>Check the card details and try again.</p>
          <ul class="list-inside list-disc text-sm">
            <li>The card number is correct</li>
            <li>The card has not expired</li>
          </ul>
        </.alert_description>
      </.alert>
    </div>
    """
  end
end
```

### Na kitendo

Kitufe mwishoni mwa tahadhari, kimewekwa kwa madarasa ya CSS.

```elixir
defmodule MyAppWeb.AlertAction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl gap-4 p-6">
      <.alert class="relative pe-28">
        <:icon><.icon name="info" /></:icon>
        <.alert_title class="line-clamp-none">
          A new version is ready
        </.alert_title>
        <.alert_description>
          Reload to get the latest changes.
        </.alert_description>
        <div class="absolute end-3 top-3">
          <.button size="sm" variant="outline">Reload</.button>
        </div>
      </.alert>
    </div>
    """
  end
end
```

### Rangi za mafanikio na onyo

Rangi hafifu yenye ikoni ya rangi; maandishi hubaki na rangi ya ukurasa.

```elixir
defmodule MyAppWeb.AlertCustomColors do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl gap-4 p-6">
      <.alert variant="success">
        <:icon><.icon name="circle-check" /></:icon>
        <.alert_title class="line-clamp-none">
          Payment received
        </.alert_title>
        <.alert_description>
          TZS 45,000 is now on your account.
        </.alert_description>
      </.alert>
      <.alert variant="warning">
        <:icon><.icon name="triangle-alert" /></:icon>
        <.alert_title class="line-clamp-none">
          Your trial ends in three days
        </.alert_title>
        <.alert_description>
          Add a way to pay to keep your numbers.
        </.alert_description>
      </.alert>
      <.alert variant="info">
        <:icon><.icon name="info" /></:icon>
        <.alert_title class="line-clamp-none">
          Scheduled maintenance on Sunday
        </.alert_title>
      </.alert>
    </div>
    """
  end
end
```

### Taarifa

Kichwa peke yake, maelezo peke yake, na kichwa cha tahadhari.

```elixir
defmodule MyAppWeb.AlertNotice do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl items-start gap-4 p-6">
      <.alert>
        <.alert_title>Profile saved.</.alert_title>
      </.alert>
      <.alert>
        <:icon><.icon name="triangle-alert" /></:icon>
        <.alert_description>
          Your changes are kept on this device until you are online.
        </.alert_description>
      </.alert>
      <.alert variant="destructive">
        <.alert_title>The file could not be uploaded.</.alert_title>
      </.alert>
    </div>
    """
  end
end
```

### Inaweza kufungwa

Alama ya msalaba inafifisha tangazo.

```elixir
defmodule MyAppWeb.AlertDismissible do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.alert id={"#{@id}-alert"} variant="info" dismissible animate>
        <:icon><.icon name="info" /></:icon>
        <.alert_title>Prices change on Monday</.alert_title>
        <.alert_description>
          Orders you place today keep the old price.
        </.alert_description>
      </.alert>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Ikoni inahamia kulia na maandishi yanaifuata.

```elixir
defmodule MyAppWeb.AlertRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Alert
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <.alert>
        <:icon><.icon name="circle-check" /></:icon>
        <.alert_title>Changes saved</.alert_title>
        <.alert_description>Your profile is up to date.</.alert_description>
      </.alert>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Sehemu tatu, kama shadcn/ui new-york v4: `alert/1`, `alert_title/1` na `alert_description/1`, pamoja na aikoni ya hiari.

```heex
<.alert>
  <:icon><.icon name="info" /></:icon>
  <.alert_title>Tahadhari</.alert_title>
  <.alert_description>Unaweza kuongeza vijenzi kwenye programu yako.</.alert_description>
</.alert>

<.alert variant="destructive">
  <:icon><.icon name="circle-alert" /></:icon>
  <.alert_title>Malipo hayakufanikiwa</.alert_title>
  <.alert_description>Angalia taarifa za kadi kisha ujaribu tena.</.alert_description>
</.alert>
```

`success`, `warning` na `info` ni rangi hafifu yenye ikoni ya rangi; maandishi hubaki na rangi ya ukurasa.

Slot ya `icon` ni ya hiari. Ikiwepo, aikoni ina safu yake (`size-4`, rangi ileile ya maandishi); isipokuwepo, maandishi yanatumia upana wote.

Jukumu linaonyesha ujumbe una sauti gani. Kila alert isipokuwa `destructive` ni `role="status"`: eneo la tangazo la upole, linasomwa linapotokea bila kukatiza. Alert ya `destructive` ni `role="alert"`: linasomwa mara moja. Weka `role` kuchagua jingine. Alert iliyopo ukurasa unapopakiwa haitangazwi kwa vyovyote; eneo la tangazo hutangaza kinachoongezwa, kwa hiyo onyesha matokeo kwa `:if={@saved}`.

Kijenzi hiki kimoja pia ni taarifa fupi ya ndani chini ya kichwa cha ukurasa (imehifadhiwa, imeshindikana, tahadhari): kichwa peke yake au maelezo peke yake yanatosha.

## Marejeo ya API

### `<.alert>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"default" \| "destructive" \| "success" \| "warning" \| "info"` | `"default"` | mwonekano: `default`, `destructive`, `success`, `warning` au `info`. |
| `role` | `string` | `nil` | `alert` kwa `destructive`, `status` kwa nyingine, isipokuwa uweke jingine. |
| `id` | `string` | `nil` | Required with `dismissible`. |
| `dismissible` | `boolean` | `false` | kitufe cha kufunga. Kinahitaji `id`. |
| `on_dismiss` | `any` | `nil` | Event name or `%JS{}`, sent when it is dismissed. Remove the alert on the server then. |
| `target` | `any` | `nil` | `phx-target` for `on_dismiss`. |
| `animate` | `boolean` | `false` | linafifia na kupanda mahali pake linapoonekana mara ya kwanza. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha nje. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `icon` |  | aikoni ya hiari, kwa kawaida `<.icon name="info" />`. Ni pambo tu. |
| `inner_block` (Inahitajika) |  | kichwa na maelezo. |

### `<.alert_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi ya kichwa. |

### `<.alert_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi ya maelezo. |

## Kibodi

Mtindo: Alert

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi na haina kitendo.
