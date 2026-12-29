# Button

Kitufe, au kiungo kinachofanana na kitufe, chenye aina sita, ukubwa nane, hali ya kupakia na maneno yanayotoa taarifa.

```elixir
defmodule MyAppWeb.ButtonDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button>Send quote</.button>
      <.button variant="outline">Save draft</.button>
      <.button variant="ghost">Discard</.button>
      <.button variant="outline" size="icon" label="More options"><.icon name="ellipsis" /></.button>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add button
```

## Matumizi

```heex
<.button variant="outline">Hifadhi</.button>
```

`variant` na `size` huchagua mwonekano; `loading` inaonyesha kizunguko.

Tumia `state` mtu anaposubiri jibu, kwa mfano baada ya Hifadhi: maneno husema kinachoendelea na jinsi kilivyoisha. Irudishe `idle` baada ya sekunde mbili hivi. Kwa kazi ndefu zaidi, au isiyohitaji kusubiriwa, tumia toast.

## Ufikikaji

Kitufe chenye ikoni tu kinahitaji `label`. Kitufe kinachoenda ukurasa kiwe kiungo: pitisha `navigate`, `patch` au `href`. Mandhari ndiyo huamua umbo la mshale, si kijenzi.

## Kitufe au toggle

`button` hufanya jambo mara moja. `toggle` hubaki imewashwa au imezimwa.

## Mifano

### Ukubwa

xs, sm, ya kawaida na lg.

```elixir
defmodule MyAppWeb.ButtonSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button size="xs" variant="outline">Extra small</.button>
      <.button size="sm" variant="outline">Small</.button>
      <.button size="default" variant="outline">Default</.button>
      <.button size="lg" variant="outline">Large</.button>
    </div>
    """
  end
end
```

### Kawaida

Kitendo kikuu cha skrini. Tumia kimoja.

```elixir
defmodule MyAppWeb.ButtonDefault do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="default">Create order</.button>
      <.button variant="default" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Ya mstari

Kitendo cha pili chenye mpaka.

```elixir
defmodule MyAppWeb.ButtonOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="outline">Export</.button>
      <.button variant="outline" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Ya pili

Kitendo kilichojazwa lakini cha utulivu.

```elixir
defmodule MyAppWeb.ButtonSecondary do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="secondary">Preview</.button>
      <.button variant="secondary" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Ya kimya

Hakina mandhari hadi mshale upite, kwa zana na mistari.

```elixir
defmodule MyAppWeb.ButtonGhost do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="ghost">Skip for now</.button>
      <.button variant="ghost" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Ya hatari

Kwa vitendo vinavyoondoa kitu.

```elixir
defmodule MyAppWeb.ButtonDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="destructive">Delete account</.button>
      <.button variant="destructive" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Kiungo

Kitufe kinachoonekana kama kiungo cha maandishi.

```elixir
defmodule MyAppWeb.ButtonTextLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="link">Read the terms</.button>
      <.button variant="link" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Aikoni

Vitufe vya mraba vyenye ikoni tu. Kila kimoja kinahitaji label.

```elixir
defmodule MyAppWeb.ButtonIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <div class="flex flex-wrap items-center gap-4">
        <.button size="icon-xs" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon-sm" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon-lg" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon" variant="ghost" label="More options">
          <.icon name="ellipsis" />
        </.button>
      </div>
      <div class="flex flex-wrap items-center gap-4">
        <.button>
          <.icon name="plus" />
          New item
        </.button>
        <.button variant="secondary">
          Next
          <.icon name="arrow-right" class="rtl:-scale-x-100" />
        </.button>
      </div>
    </div>
    """
  end
end
```

### Na aikoni

Ikoni kabla au baada ya maandishi.

```elixir
defmodule MyAppWeb.ButtonWithIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button><.icon name="plus" />New contact</.button>
      <.button variant="outline"><.icon name="download" />Download</.button>
      <.button variant="secondary">Next step<.icon
        name="arrow-right"
        class="rtl:-scale-x-100"
      /></.button>
    </div>
    """
  end
end
```

### Inapakia

loading inaonyesha kizunguko na kuzuia bonyezo la pili.

```elixir
defmodule MyAppWeb.ButtonLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button loading>Saving</.button>
      <.button loading variant="outline">Saving</.button>
      <.button loading variant="secondary" size="sm">Saving</.button>
      <.button loading variant="destructive">Deleting</.button>
    </div>
    """
  end
end
```

### Kitufe kinachotoa taarifa

state hubadilisha maneno papo hapo, na upana wa kitufe haubadiliki.

```elixir
defmodule MyAppWeb.ButtonStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, save: "idle", send: "idle")}

  # The "work" is a timer: what the button says follows the server.
  @impl true
  def update(%{step: {button, state}} = assigns, socket) do
    if state != "idle", do: next(assigns.id, button, "idle", 1800)
    {:ok, assign(socket, button, state)}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("save", _params, socket) do
    next(socket.assigns.id, :save, "success", 1400)
    {:noreply, assign(socket, save: "loading")}
  end

  def handle_event("send", _params, socket) do
    next(socket.assigns.id, :send, "error", 1400)
    {:noreply, assign(socket, send: "loading")}
  end

  defp next(id, button, state, after_ms),
    do: send_update_after(__MODULE__, [id: id, step: {button, state}], after_ms)

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button
        id="button-state-save"
        state={@save}
        loading_label="Saving"
        phx-click="save"
        phx-target={@myself}
      >
        Save changes
      </.button>
      <.button
        id="button-state-send"
        variant="outline"
        state={@send}
        loading_label="Sending"
        error_label="Not sent"
        phx-click="send"
        phx-target={@myself}
      >
        <.icon name="send" />Send receipt
      </.button>
    </div>
    """
  end
end
```

### Kundi la vitufe

Vitendo vinavyohusiana vilivyounganishwa kuwa kidhibiti kimoja.

```elixir
defmodule MyAppWeb.ButtonButtonGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button_group label="Message actions">
        <.button variant="outline">Reply</.button>
        <.button variant="outline">Forward</.button>
        <.button variant="outline" size="icon" label="More options"><.icon name="ellipsis" /></.button>
      </.button_group>
    </div>
    """
  end
end
```

### Kama kiungo

Kwa navigate, patch au href kitufe ni kiungo halisi.

```elixir
defmodule MyAppWeb.ButtonLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button navigate="/components/button">Navigate</.button>
      <.button href="/docs/installation" variant="outline">
        Plain link
      </.button>
      <.button href="/docs/installation" variant="link">
        Text link
      </.button>
      <.button href="/docs/installation" variant="secondary" disabled>
        Disabled link
      </.button>
    </div>
    """
  end
end
```

### Aina

Mitindo yote sita kando kwa kando.

```elixir
defmodule MyAppWeb.ButtonVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button variant="default">Default</.button>
      <.button variant="secondary">Secondary</.button>
      <.button variant="destructive">Destructive</.button>
      <.button variant="outline">Outline</.button>
      <.button variant="ghost">Ghost</.button>
      <.button variant="link">Link</.button>
      <.button disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Mwendo chini ya kielekezi

Mshale wa kwenda mbele, na wa kurudi nyuma. Weka kielekezi juu yake, au tumia Tab.

```elixir
defmodule MyAppWeb.ButtonHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="outline" hover="nudge-back">
        <.icon name="arrow-left" class="rtl:-scale-x-100" />Back
      </.button>
      <.button hover="nudge">
        Next step<.icon name="arrow-right" class="rtl:-scale-x-100" />
      </.button>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Ikoni zinabaki upande wa mwanzo na mishale inageuka.

```elixir
defmodule MyAppWeb.ButtonRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex flex-wrap items-center gap-3 p-6">
      <.button><.icon name="plus" />New contact</.button>
      <.button variant="outline">Next step<.icon
        name="arrow-right"
        class="rtl:-scale-x-100"
      /></.button>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Linatoa `<button>`, au kiungo ukiweka `navigate`, `patch` au `href`, na madarasa yale yale. Aina na ukubwa ni vya shadcn/ui new-york v4.

```heex
<.button>Hifadhi</.button>
<.button variant="outline" size="sm" phx-click="refresh">Onyesha upya</.button>
<.button variant="destructive" loading={@deleting}>Futa</.button>
<.button navigate="/payments">Angalia malipo</.button>
<.button size="icon" label="Funga"><.icon name="x" /></.button>
```

Kiungo kilichozimwa hakina `href` na kina `aria-disabled="true"`, kwa sababu kiungo hakina hali ya `disabled`. Ukiweka `loading`, kitufe kinazimwa, kinapata `aria-busy="true"`, na mbele ya maudhui kunaonekana kiashiria cha kuzunguka na neno "Inapakia" (kwa wasomaji wa skrini tu).

Kwa kazi inayofanywa na seva, `state` hukifanya kitufe kitoe taarifa. Maneno hubadilika papo hapo, kutoka yako hadi "Inapakia", kisha "Imekamilika" au "Imeshindwa", na upana wa kitufe hubaki ule wa neno refu zaidi. Seva ndiyo huweka hali, na huirudisha `idle` jibu likishasomwa:

```heex
<.button state={@save} loading_label="Inahifadhi" phx-click="save">Hifadhi mabadiliko</.button>
```

Kitufe hupungua kidogo kinapobonyezwa. `--motion: 0` kwenye mandhari, au mpangilio wa mtu wa kupunguza mwendo, huzima miendo yote miwili.

Ukubwa wa aikoni (`icon`, `icon-xs`, `icon-sm`, `icon-lg`) hauna maandishi yanayoonekana, kwa hiyo `label` inahitajika: inakuwa `aria-label`. Ukiisahau, kuonyesha kitufe kunatoa `ArgumentError`.

`button_variants/1` inarudisha madarasa yale yale kama maandishi, ili kijenzi kingine (kiungo cha kurasa, kitendo cha dirisha) kiyatumie.

`hover="nudge"` husogeza ikoni ya mwisho kidogo mbele kielekezi au kitovu cha kibodi kikiwa kwenye kitufe, kwa mshale wa kwenda mbele. `nudge-back` husogeza ya kwanza kurudi nyuma. Zote hugeuka kwenye maandishi ya kulia kwenda kushoto.

## Marejeo ya API

### `<.button>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` | aina ya `<button>`: `button` (kawaida), `submit` au `reset`. Haitumiki kitufe kikiwa kiungo. |
| `variant` | `"default" \| "destructive" \| "outline" \| "secondary" \| "ghost" \| "link"` | `"default"` | mwonekano: `default`, `destructive`, `outline`, `secondary`, `ghost` au `link`. |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"default"` | ukubwa: `default`, `xs`, `sm`, `lg`, `icon`, `icon-xs`, `icon-sm` au `icon-lg`. Ukubwa wa `icon` ni miraba na unahitaji `label`. |
| `hover` | `"none" \| "nudge" \| "nudge-back"` | `"none"` | `none`, `nudge` (ikoni ya mwisho inasogea mbele) au `nudge-back` (ya kwanza inarudi nyuma). |
| `navigate` | `string` | `nil` | unatoa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | unatoa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | unatoa kiungo cha kawaida. |
| `loading` | `boolean` | `false` | inazima kitufe, inaweka `aria-busy`, na inaonyesha kiashiria cha kuzunguka na neno la "Inapakia" lililofichwa mbele ya maudhui. |
| `state` | `nil \| "idle" \| "loading" \| "success" \| "error"` | `nil` | hali ya kitufe kinachotoa taarifa: `idle`, `loading`, `success` au `error`. Maneno hubadilika papo hapo, na `loading` pia inazima kitufe. Seva ndiyo inayoimiliki. |
| `loading_label` | `string` | `nil` | maneno ya hali `loading`. Kawaida ni "Inapakia". |
| `success_label` | `string` | `nil` | maneno ya hali `success`. Kawaida ni "Imekamilika". |
| `error_label` | `string` | `nil` | maneno ya hali `error`. Kawaida ni "Imeshindwa". |
| `disabled` | `boolean` | `false` | inazima kitufe. Kiungo kinakosa `href` na kinapata `aria-disabled="true"`. |
| `label` | `string` | `nil` | jina la kitufe kwa teknolojia saidizi (`aria-label`). Inahitajika kwa ukubwa wa aikoni. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `button` au kiungo: `phx-click`, `form`, `name`, `value`, `aria-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

## Kibodi

Mtindo: Button

| Kitufe | Kitendo |
| --- | --- |
| `Enter` | Huwasha kitufe, au hufuata kiungo |
| `Space` | Huwasha kitufe (kiungo hakiwashwi na Space) |
