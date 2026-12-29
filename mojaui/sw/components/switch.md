# Switch

Swichi asilia (kisanduku cha kuteua chenye role switch) katika umbo la shadcn, yenye id, jina, hali na hali ya kosa kutoka kwa uga wa fomu.

```elixir
defmodule MyAppWeb.SwitchDescription do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm items-start justify-between gap-4">
      <div class="grid gap-1">
        <.label for={"#{@id}-sms"}>Text message alerts</.label>
        <p id={"#{@id}-help"} class="text-sm text-muted-foreground">
          We tell you when a call is missed.
        </p>
      </div>
      <.switch id={"#{@id}-sms"} name="sms" checked aria-describedby={"#{@id}-help"} />
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add switch
```

## Matumizi

```heex
<.label for="alerts">Arifa</.label>
<.switch id="alerts" name="alerts" checked />
```

## Switch au checkbox

Swichi inafanya kazi mara tu inaposogezwa. Kwenye fomu inayohifadhiwa kwa kitufe, tumia `checkbox/1`.

## Mifano

### Swichi

Imewashwa au imezimwa, kwa ukubwa mbili.

```elixir
defmodule MyAppWeb.SwitchBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm items-center gap-6">
      <.switch id={"#{@id}-off"} name="off" aria-label="Airplane mode" />
      <.switch id={"#{@id}-on"} name="on" checked aria-label="Wi-Fi" />
      <.switch
        id={"#{@id}-small"}
        name="small"
        size="sm"
        checked
        aria-label="Bluetooth"
      />
    </div>
    """
  end
end
```

### Pamoja na lebo

Swichi na maneno yanayoitaja.

```elixir
defmodule MyAppWeb.SwitchWithLabel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="flex items-center gap-3">
        <.switch id={"#{@id}-airplane"} name="airplane" />
        <.label for={"#{@id}-airplane"}>Airplane mode</.label>
      </div>

      <div class="flex items-center justify-between gap-4 rounded-lg border p-4">
        <div class="grid gap-1.5">
          <.label for={"#{@id}-emails"}>Marketing emails</.label>
          <p id={"#{@id}-emails-description"} class="text-sm text-muted-foreground">
            Receive news about new features.
          </p>
        </div>
        <.switch
          id={"#{@id}-emails"}
          name="emails"
          checked
          aria-describedby={"#{@id}-emails-description"}
        />
      </div>
    </div>
    """
  end
end
```

### Kadi za kuchagua

Kadi nzima inawasha au kuzima swichi.

```elixir
defmodule MyAppWeb.SwitchChoiceCard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-3">
      <.label
        :for={
          {key, name, note, on} <- [
            {"calls", "Record calls",
             "Callers are told first.", false},
            {"hours", "Office hours only",
             "Ring outside hours is off.", true}
          ]
        }
        for={"#{@id}-#{key}"}
        class="flex items-start gap-4 rounded-lg border p-4 has-[:checked]:border-primary"
      >
        <span class="grid flex-1 gap-1">
          <span class="text-sm font-medium">{name}</span>
          <span class="text-sm font-normal text-muted-foreground">{note}</span>
        </span>
        <.switch id={"#{@id}-#{key}"} name={key} checked={on} />
      </.label>
    </div>
    """
  end
end
```

### Ukubwa

Ukubwa mdogo kwa safu zilizobana.

```elixir
defmodule MyAppWeb.SwitchSize do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-3">
      <div class="flex items-center gap-2">
        <.switch id={"#{@id}-sm"} name="sm" size="sm" checked /><.label for={"#{@id}-sm"}>
          Small
        </.label>
      </div>
      <div class="flex items-center gap-2">
        <.switch id={"#{@id}-md"} name="md" checked /><.label for={"#{@id}-md"}>
          Default
        </.label>
      </div>
    </div>
    """
  end
end
```

### Imezimwa

Swichi isiyobadilishwa.

```elixir
defmodule MyAppWeb.SwitchDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="group flex items-center gap-3" data-disabled="true">
        <.switch id={"#{@id}-off"} disabled />
        <.label for={"#{@id}-off"}>Not available</.label>
      </div>
      <div class="group flex items-center gap-3" data-disabled="true">
        <.switch id={"#{@id}-on"} disabled checked />
        <.label for={"#{@id}-on"}>Always on</.label>
      </div>
    </div>
    """
  end
end
```

### Si sahihi

Mpangilio wa lazima ambao bado umezimwa.

```elixir
defmodule MyAppWeb.SwitchInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Switch

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn -> ["Turn this on to continue."] end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-terms"}
        label="I accept the terms"
        errors={@errors}
        orientation="horizontal"
      >
        <.switch {c} name="terms" />
      </.field>
    </div>
    """
  end
end
```

### Ndani ya uga

Ndani ya uga wenye maelezo na kosa.

```elixir
defmodule MyAppWeb.SwitchWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["Turn this on to continue."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-alerts"}
        orientation="horizontal"
        label="Security alerts"
        description="Get an email when someone signs in."
      >
        <.switch {c} name="alerts" checked />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-consent"}
        orientation="horizontal"
        label="Share usage data"
        description="It helps us fix problems sooner."
        errors={@errors}
      >
        <.switch {c} name="consent" />
      </.field>
    </div>
    """
  end
end
```

### Aikoni na ukubwa mkubwa

Aikoni kwenye kitufe inaonyesha kuwashwa na kuzimwa bila kutegemea rangi.

```elixir
defmodule MyAppWeb.SwitchIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-4">
      <div class="flex items-center gap-3">
        <.switch id={"#{@id}-a"} name="a" size="lg" on_icon="check" off_icon="x" checked />
        <.label for={"#{@id}-a"}>Send receipts</.label>
      </div>
      <div class="flex items-center gap-3">
        <.switch id={"#{@id}-b"} name="b" size="lg" on_icon="check" off_icon="x" />
        <.label for={"#{@id}-b"}>Weekly summary</.label>
      </div>
      <div class="flex items-center gap-3">
        <.switch id={"#{@id}-c"} name="c" on_icon="check" off_icon="x" checked />
        <.label for={"#{@id}-c"}>Low stock alerts</.label>
      </div>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Kitufe kinasogea kushoto kikiwashwa.

```elixir
defmodule MyAppWeb.SwitchRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Switch

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex items-center gap-2">
      <.switch id={"#{@id}-on"} name="on_ar" checked />
      <.label for={"#{@id}-on"}>{"تنبيهات الرسائل"}</.label>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Inatoa `<input type="checkbox" role="switch">` asilia, kwa hiyo `Space` inaibadilisha, fomu inaituma, na kisoma-skrini kinatangaza "swichi, imewashwa" au "swichi, imezimwa". Njia ni input yenyewe (`appearance-none`, `rounded-full`) na kitovu ni ndugu yake ambacho CSS inakisogeza input ikiwa `:checked`.

Umbo ni la shadcn: `h-[1.15rem] w-8` (`size="sm"`: `h-3.5 w-6`), `bg-primary` ikiwa imewashwa na `bg-input` ikiwa imezimwa. Kitovu kinasogea upande mwingine katika `dir="rtl"`.

Ukiweka `field={@form[:notifications]}`, id, jina na hali vinatoka kwenye uga wa fomu. Swichi ni uga wa kweli/siyo kweli, kwa hiyo inatuma `"false"` kutoka kwa input iliyofichwa kwanza, kama `<.input type="checkbox">` ya Phoenix. Ndani ya `<.field>` lebo, maelezo na maandishi ya kosa vinaunganishwa kwa ajili yako:

```heex
<.field :let={c} field={@form[:notifications]} label="Arifa" orientation="horizontal">
  <.switch {c} />
</.field>
```

`checked` ndiyo hali. Isipowekwa, `value` inasomwa kama thamani ya fomu: `true` na `"true"` vinaiwasha swichi.

Swichi isiyo na maandishi yanayoonekana karibu nayo inahitaji jina: `<.label for={id}>`, `<.field>`, au `aria-label` kwenye sifa.

## Marejeo ya API

### `<.switch>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya swichi. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | thamani ya fomu: `true` au `"true"` inaiwasha swichi. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:notifications]`. Unatoa id, jina, hali na `aria-invalid`. |
| `checked` | `any` | `nil` | hali. Ikiwa `nil`, inasomwa kutoka `value`. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `sm`, `default` au `lg`. |
| `on_icon` | `string` | `nil` | An icon on the thumb when on, such as `check`. For `default` and `lg`. |
| `off_icon` | `string` | `nil` | An icon on the thumb when off, such as `x`. |
| `hidden_input` | `boolean` | `true` | tuma `"false"` kutoka kwa input iliyofichwa swichi ikiwa imezimwa, kama Phoenix inavyofanya. |
| `disabled` | `boolean` | `false` | inazima swichi. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye `input`. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `aria-*` (kama `aria-label`), `phx-*`. |

## Kibodi

Mtindo: Switch

| Kitufe | Kitendo |
| --- | --- |
| `Space` | Huiwasha au kuizima swichi |
