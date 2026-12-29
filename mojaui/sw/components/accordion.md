# Accordion

Safu ya vichwa vinavyofungua na kufunga sehemu za maudhui, moja baada ya nyingine au kadhaa, juu ya vipengele vya details vya kawaida.

```elixir
defmodule MyAppWeb.AccordionBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.accordion :let={a} id="accordion-basic" type="single" value="delivery" class="w-full max-w-lg">
        <.accordion_item {a} value="delivery">
          <.accordion_trigger>
            How long does delivery take?
          </.accordion_trigger>
          <.accordion_content>
            Orders arrive within 3 to 5 working days. You get a tracking link by SMS the day your order ships.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="returns">
          <.accordion_trigger>Can I return an item?</.accordion_trigger>
          <.accordion_content>
            Yes. You can return anything you have not used within 30 days, and we refund the full price.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="support">
          <.accordion_trigger>How do I reach support?</.accordion_trigger>
          <.accordion_content>
            Write to the support team from your account, or call us on weekdays between 8:00 and 17:00.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add accordion
```

## Matumizi

```heex
<.accordion :let={a} id="help" type="single" value="delivery">
  <.accordion_item {a} value="delivery">
    <.accordion_trigger>Uwasilishaji huchukua muda gani?</.accordion_trigger>
    <.accordion_content>Siku tatu hadi tano za kazi.</.accordion_content>
  </.accordion_item>
</.accordion>
```

`value` ni sehemu ambayo seva inaifungua. Kwa `type="multiple"` ni orodha.

## Muundo

```text
accordion
└─ accordion_item
   ├─ accordion_trigger
   └─ accordion_content
```

Pitisha `{a}` kutoka `:let` kwa kila kipengee, ili kundi moja lifungue kimoja kwa wakati.

## Ufikikaji

Kila kipengee ni `<details>` ya kawaida: `Enter` na `Space` kwenye kichwa hufungua na kufunga. Fanya kichwa kiwe kifupi na kieleze kilicho ndani.

## Accordion au collapsible

Tumia `accordion` kwa vichwa kadhaa vinavyohusiana. Kwa sehemu moja inayofunguka yenyewe, tumia `collapsible`.

## Mifano

### Ndani ya kadi

Accordion ikiwa mwili wa kadi, chini ya kichwa chake.

```elixir
defmodule MyAppWeb.AccordionCard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.card>
        <.card_header>
          <.card_title>Subscription and billing</.card_title>
          <.card_description>Answers about your plan.</.card_description>
        </.card_header>
        <.card_content>
          <.accordion :let={a} id="accordion-card" value="plans">
            <.accordion_item {a} value="plans">
              <.accordion_trigger>
                What plans do you offer?
              </.accordion_trigger>
              <.accordion_content>
                Starter for one branch, Team for up to ten and Business for more.
              </.accordion_content>
            </.accordion_item>
            <.accordion_item {a} value="change">
              <.accordion_trigger>Can I change my plan?</.accordion_trigger>
              <.accordion_content>
                At any time. The difference is added to your next bill.
              </.accordion_content>
            </.accordion_item>
            <.accordion_item {a} value="cancel">
              <.accordion_trigger>How do I cancel?</.accordion_trigger>
              <.accordion_content>
                From billing settings. You keep access until the period ends.
              </.accordion_content>
            </.accordion_item>
          </.accordion>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

### Na mipaka

Mpaka kuzunguka kundi zima na nafasi ndani ya kila mstari, kwa paneli ya mipangilio.

```elixir
defmodule MyAppWeb.AccordionBorders do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg p-6">
      <.accordion :let={a} id="accordion-borders" value="billing" class="rounded-lg border">
        <.accordion_item {a} value="billing" class="px-4">
          <.accordion_trigger>How does billing work?</.accordion_trigger>
          <.accordion_content>
            You are billed on the first of each month for the seats you used.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="security" class="px-4">
          <.accordion_trigger>Is my data safe?</.accordion_trigger>
          <.accordion_content>
            Data is encrypted on the way and at rest, and backed up every night.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="tools" class="px-4">
          <.accordion_trigger>
            Which tools does it connect to?
          </.accordion_trigger>
          <.accordion_content>
            Calendars, email and mobile money, each switched on from the settings.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Kadhaa zimefunguliwa kwa wakati mmoja

Kwa type="multiple", sehemu kadhaa hubaki wazi pamoja.

```elixir
defmodule MyAppWeb.AccordionMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.accordion
        :let={a}
        id="accordion-multiple"
        type="multiple"
        value={["notifications", "privacy"]}
        class="w-full max-w-lg"
      >
        <.accordion_item {a} value="notifications">
          <.accordion_trigger>Notifications</.accordion_trigger>
          <.accordion_content>
            Choose which events send you an email or an SMS.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="privacy">
          <.accordion_trigger>Privacy</.accordion_trigger>
          <.accordion_content>
            Decide who can see your name and your activity.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="language">
          <.accordion_trigger>Language</.accordion_trigger>
          <.accordion_content>
            Switch the app between English and Kiswahili.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Kipengee kilichozimwa

Mpango ambao mtu hawezi kuufungua bado: kichwa kimefifishwa na hakibofyeki.

```elixir
defmodule MyAppWeb.AccordionDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg p-6">
      <.accordion :let={a} id="accordion-disabled">
        <.accordion_item {a} value="history">
          <.accordion_trigger>Can I see my past orders?</.accordion_trigger>
          <.accordion_content>
            Yes. Every order from the last two years is in your account.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="premium" inert>
          <.accordion_trigger aria-disabled="true" class="pointer-events-none opacity-50">
            Premium reports (not in your plan)
          </.accordion_trigger>
          <.accordion_content>Upgrade to read them.</.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="email">
          <.accordion_trigger>
            How do I change my email address?
          </.accordion_trigger>
          <.accordion_content>
            Open your profile, type the new address and confirm the message we send there.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Limefunguliwa na seva

Seva ndiyo inaamua sehemu iliyo wazi: kila kitufe huipa thamani mpya.

```elixir
defmodule MyAppWeb.AccordionServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, open: "delivery")}

  def handle_event("open", %{"item" => item}, socket), do: {:noreply, assign(socket, :open, item)}
  def handle_event("close-all", _params, socket), do: {:noreply, assign(socket, :open, nil)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <div class="flex flex-wrap gap-2">
        <.button
          id="accordion-open-returns"
          variant="outline"
          size="sm"
          phx-click="open"
          phx-value-item="returns"
          phx-target={@myself}
        >
          Open returns
        </.button>
        <.button
          id="accordion-open-support"
          variant="outline"
          size="sm"
          phx-click="open"
          phx-value-item="support"
          phx-target={@myself}
        >
          Open support
        </.button>
        <.button
          id="accordion-close-all"
          variant="ghost"
          size="sm"
          phx-click="close-all"
          phx-target={@myself}
        >
          Close all
        </.button>
      </div>
      <p id="accordion-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: gettext("The server opens: %{item}", item: @open),
          else: "The server opens nothing."}
      </p>
      <.accordion :let={a} id="accordion-server" type="single" value={@open} class="w-full max-w-lg">
        <.accordion_item {a} value="delivery">
          <.accordion_trigger>
            How long does delivery take?
          </.accordion_trigger>
          <.accordion_content>
            Orders arrive within 3 to 5 working days. You get a tracking link by SMS the day your order ships.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="returns">
          <.accordion_trigger>Can I return an item?</.accordion_trigger>
          <.accordion_content>
            Yes. You can return anything you have not used within 30 days, and we refund the full price.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="support">
          <.accordion_trigger>How do I reach support?</.accordion_trigger>
          <.accordion_content>
            Write to the support team from your account, or call us on weekdays between 8:00 and 17:00.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Kwa dir="rtl" vichwa vinaanzia kulia na mishale inahamia kushoto.

```elixir
defmodule MyAppWeb.AccordionRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-lg p-6">
      <.accordion :let={a} id="accordion-rtl" value="reset">
        <.accordion_item {a} value="reset">
          <.accordion_trigger>
            How do I reset my password?
          </.accordion_trigger>
          <.accordion_content>
            {"Press \"Forgot password\" and follow the link we email you."}
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="pay">
          <.accordion_trigger>How can I pay?</.accordion_trigger>
          <.accordion_content>
            By mobile money, bank card or bank transfer.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Hubaki wazi seva ikisasisha

Seva husasisha ukurasa kila sekunde na sehemu iliyo wazi inabaki wazi.

```elixir
defmodule MyAppWeb.AccordionTick do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6" data-tick={@tick}>
      <.accordion :let={a} id="accordion-tick" type="single" class="w-full max-w-lg">
        <.accordion_item {a} value="counter">
          <.accordion_trigger>
            A counter the server updates
          </.accordion_trigger>
          <.accordion_content>
            <p id="accordion-tick-count">
              {gettext("Server updates: %{count}", count: @tick)}
            </p>
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="static">
          <.accordion_trigger>
            A section that never changes
          </.accordion_trigger>
          <.accordion_content>
            Open this one: the first closes by itself.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

### Visanduku tofauti

Kila kipengele ni kisanduku chake, na alama ya jumlisha inageuka kuwa msalaba.

```elixir
defmodule MyAppWeb.AccordionSeparate do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Accordion

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg p-6">
      <.accordion :let={a} id="accordion-separate" value="billing" variant="separate">
        <.accordion_item {a} value="billing">
          <.accordion_trigger icon="plus">
            How does billing work?
          </.accordion_trigger>
          <.accordion_content>
            You are billed on the first of each month for the seats you used.
          </.accordion_content>
        </.accordion_item>
        <.accordion_item {a} value="security">
          <.accordion_trigger icon="plus">
            Is my data safe?
          </.accordion_trigger>
          <.accordion_content>
            Data is encrypted on the way and at rest, and backed up every night.
          </.accordion_content>
        </.accordion_item>
      </.accordion>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Kila kipengee ni `<details>` ya kawaida, kwa hiyo kivinjari chenyewe hufungua, hufunga na (katika hali ya `single`) huacha kipengee kimoja tu wazi kupitia sifa ya `name` inayoshirikiwa na kikundi.

```heex
<.accordion :let={a} id="faq" value="shipping">
  <.accordion_item {a} value="shipping">
    <.accordion_trigger>Usafirishaji ni bure?</.accordion_trigger>
    <.accordion_content>Oda za zaidi ya USD 50 husafirishwa bure.</.accordion_content>
  </.accordion_item>
  <.accordion_item {a} value="returns">
    <.accordion_trigger>Naweza kurudisha bidhaa?</.accordion_trigger>
    <.accordion_content>Ndani ya siku 30.</.accordion_content>
  </.accordion_item>
</.accordion>
```

`type="multiple"` huondoa `name` inayoshirikiwa, kwa hiyo vipengee vyovyote vinaweza kuwa wazi. `value` ni kipengee (au orodha ya vipengee kwa `multiple`) ambacho seva inakifungua. Vijenzi vya kazi havishiriki muktadha, kwa hiyo `accordion/1` hupitisha jina la kikundi na thamani zilizo wazi kwa vipengee vyake kupitia `:let`: zieneze kwa `{a}` kwenye kila kipengee.

### Hali ya wazi inabaki seva ikisasisha

Hali ya wazi ya `<details>` ni ya kivinjari, na usasishaji wa DOM wa LiveView ungefunga kipengee ambacho seva haikukionyesha kikiwa wazi. Kwa hiyo kila kipengee kina `phx-mounted={JS.ignore_attributes("open")}`, ambayo huifanya LiveView iruke sifa ya `open` ya kipengele hicho katika masasisho yanayofuata. Kihesabu kinachosasishwa ndani ya kipengee kilicho wazi (mfano wa `tick`) hakikifungi kipengee.

Seva bado huamua vipengee vilivyo wazi. Vitambulisho vya DOM vya vipengee na `name` ya kikundi hubeba tokeni fupi inayotokana na `value` (`faq-shipping-1x2y`, name `faq-1x2y`), kwa hiyo `value` inapobadilika, LiveView hubadilisha vipengee, navyo hupachikwa wazi au vimefungwa kama seva inavyosema. Vipengee vipya vina jina jipya la kikundi kwa sababu kivinjari hufunga `<details>` wazi inayoingizwa karibu na nyingine wazi ya kikundi kilekile. `value` isipobadilika, hakuna kinachobadilishwa na vipengee huhifadhi kile ambacho mtu alivifanyia.

Kivinjari kisicho na `<details name>` (Firefox kabla ya 130) hufungua vipengee kwa kujitegemea katika hali ya `single`.

## Marejeo ya API

### `<.accordion>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Hutangulia vitambulisho vya vipengee na, pamoja na tokeni, hutaja kikundi (`name` ya kila `<details>`). |
| `type` | `"single" \| "multiple"` | `"single"` | `single` huacha kipengee kimoja wazi kwa wakati mmoja; `multiple` huruhusu vingi. |
| `value` | `any` | `nil` | Kipengee ambacho seva inakifungua (maandishi au atomi), au orodha yake kwa `multiple`. Mabadiliko hubadilisha vipengee ambavyo hali yake ilibadilika. |
| `variant` | `"line" \| "separate"` | `"line"` | `line` (mstari kati ya vipengele) au `separate` (kila kimoja kisanduku chake). |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengele cha mzizi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Vipengee. `:let` hutoa `%{name:, group:, open_values:}`: viweke kwa `{a}` kwenye kila kipengee. |

### `<.accordion_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `string` | `—` | Ufunguo wa kipengee, unaolinganishwa na `value` ya accordion. |
| `open` | `boolean` | `nil` | Hupita hali ya wazi inayotoka kwenye `open_values`. Iache `nil` ndani ya accordion. |
| `name` | `string` | `nil` | Kikundi cha `<details name>`, kutoka `:let` ya accordion. |
| `group` | `string` | `nil` | Kitambulisho cha accordion na tokeni, kutoka `:let` ya accordion. |
| `open_values` | `list` | `[]` | Thamani ambazo seva inazifungua, kutoka `:let` ya accordion. |
| `variant` | `"line" \| "separate"` | `"line"` | From the accordion's `:let`. |
| `id` | `string` | `nil` | Kwa kawaida ni kitambulisho cha accordion, tokeni na `value`. Weka yako nje ya accordion tu. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `<details>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `accordion_trigger` na `accordion_content`. |

### `<.accordion_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `<summary>`. |
| `icon` | `"chevron" \| "plus" \| "none"` | `"chevron"` | The mark at the end: a `chevron` that turns over, a `plus` that turns to a cross, or none. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maandishi ya kichwa. `chevron-down` ya Lucide inafuata. |

### `<.accordion_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa kwenye kipengele cha ndani chenye nafasi. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maudhui ya sehemu. |

## Kibodi

Mtindo: Accordion

| Kitufe | Kitendo |
| --- | --- |
| `Tab`, `Shift+Tab` | Huhamisha kitovu hadi kichwa kinachofuata au kilichotangulia |
| `Enter`, `Space` | Hufungua au hufunga kipengee chenye kitovu (katika hali ya `single`, hufunga kilicho wazi) |
