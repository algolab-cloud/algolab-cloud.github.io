# Field

Kidhibiti cha fomu chenye lebo, maelezo na maandishi ya kosa, vilivyounganishwa kwa for, aria-describedby na aria-invalid.

```elixir
defmodule MyAppWeb.FieldInput do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6 p-6">
      <.field
        :let={c}
        id="field-input-name"
        name="field-input-name"
        label="Full name"
      >
        <.input {c} autocomplete="name" />
      </.field>
      <.field
        :let={c}
        id="field-input-phone"
        name="field-input-phone"
        label="Phone number"
        description="We send your receipt here."
      >
        <.input {c} type="tel" />
      </.field>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add field
```

## Matumizi

```heex
<.field :let={c} id="email" name="email" label="Barua pepe">
  <.input {c} type="email" />
</.field>
```

Eneza `{c}` kwenye kidhibiti; inabeba kitambulisho, thamani na sifa za ARIA.

## Muundo

```text
field
└─ input | textarea | select | checkbox | switch | slider
```

## Ufikikaji

Kosa linatangazwa linapotokea na kidhibiti kinawekwa `aria-invalid`.

## Mifano

### Eneo la maandishi

Kwa zaidi ya mstari mmoja.

```elixir
defmodule MyAppWeb.FieldTextarea do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Textarea

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6 p-6">
      <.field
        :let={c}
        id="field-textarea"
        name="field-textarea"
        label="What happened?"
        description="A few sentences are enough."
      >
        <.textarea {c} rows="4" />
      </.field>
    </div>
    """
  end
end
```

### Orodha

Orodha ya chaguo yenye lebo.

```elixir
defmodule MyAppWeb.FieldSelect do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Select

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6 p-6">
      <.field
        :let={c}
        id="field-select"
        name="field-select"
        label="Department"
      >
        <.select
          {c}
          placeholder="Choose one"
          options={[
            {"Sales", "sales"},
            {"Support", "support"}
          ]}
        />
      </.field>
    </div>
    """
  end
end
```

### Kitelezi

Kitelezi chenye lebo na maelezo.

```elixir
defmodule MyAppWeb.FieldSlider do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Slider

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6 p-6">
      <.field
        :let={c}
        id="field-slider"
        name="field-slider"
        label="Ring time"
        description="Seconds before the next person is rung."
      >
        <.slider {c} min={5} max={60} step={5} />
      </.field>
    </div>
    """
  end
end
```

### Kundi la sehemu

Sehemu zinazohusiana chini ya kichwa kimoja.

```elixir
defmodule MyAppWeb.FieldFieldset do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6 p-6">
      <fieldset class="grid gap-4">
        <legend class="mb-1 font-medium">Address</legend>
        <p class="text-sm text-muted-foreground">Where we deliver.</p>
        <.field
          :let={c}
          id="field-set-street"
          name="field-set-street"
          label="Street"
        >
          <.input {c} autocomplete="street-address" />
        </.field>
        <div class="grid grid-cols-2 gap-4">
          <.field
            :let={c}
            id="field-set-city"
            name="field-set-city"
            label="City"
          >
            <.input {c} />
          </.field>
          <.field
            :let={c}
            id="field-set-post"
            name="field-set-post"
            label="Postal code"
          >
            <.input {c} />
          </.field>
        </div>
      </fieldset>
    </div>
    """
  end
end
```

### Kisanduku cha kuteua

Visanduku vyenye lebo kando yake.

```elixir
defmodule MyAppWeb.FieldCheckbox do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Checkbox

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6 p-6">
      <.field
        :let={c}
        id="field-checkbox-calls"
        name="field-checkbox-calls"
        label="Missed calls"
        orientation="horizontal"
      >
        <.checkbox {c} />
      </.field>
      <.field
        :let={c}
        id="field-checkbox-bills"
        name="field-checkbox-bills"
        label="Bills"
        orientation="horizontal"
      >
        <.checkbox {c} />
      </.field>
    </div>
    """
  end
end
```

### Kundi la chaguo

Chaguo moja lenye maelezo ya kila moja.

```elixir
defmodule MyAppWeb.FieldRadio do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6 p-6">
      <fieldset class="grid gap-3">
        <legend class="mb-2 text-sm font-medium">
          How often do you want a report?
        </legend>
        <.radio_group
          id="field-radio"
          name="report"
          value="week"
          aria-label="Report frequency"
        >
          <:item value="day" label="Every day" />
          <:item value="week" label="Every week" />
          <:item value="month" label="Every month" />
        </.radio_group>
      </fieldset>
    </div>
    """
  end
end
```

### Swichi

Mpangilio unaofanya kazi mara moja, pamoja na maelezo yake.

```elixir
defmodule MyAppWeb.FieldSwitch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Switch

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6 p-6">
      <.field
        :let={c}
        id="field-switch"
        name="field-switch"
        label="Night mode for calls"
        description="Send callers to voicemail after 18:00."
        orientation="horizontal"
      >
        <.switch {c} checked />
      </.field>
    </div>
    """
  end
end
```

### Kadi za kuchagua

Kadi nzima ni lebo ya kitufe chake cha kuchagua.

```elixir
defmodule MyAppWeb.FieldChoiceCard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6 p-6">
      <.radio_group
        :let={g}
        id="field-choice"
        name="plan"
        value="team"
        aria-label="Plan"
      >
        <label
          for="field-choice-solo"
          class="flex cursor-pointer items-start justify-between gap-3 rounded-lg border p-4 has-[:checked]:border-primary has-[:checked]:bg-primary/5"
        >
          <span class="grid gap-1">
            <span class="text-sm font-medium">Solo</span>
            <span class="text-sm text-muted-foreground">One person, one number.</span>
          </span>
          <.radio_group_item {g} value="solo" id="field-choice-solo" />
        </label>
        <label
          for="field-choice-team"
          class="flex cursor-pointer items-start justify-between gap-3 rounded-lg border p-4 has-[:checked]:border-primary has-[:checked]:bg-primary/5"
        >
          <span class="grid gap-1">
            <span class="text-sm font-medium">Team</span>
            <span class="text-sm text-muted-foreground">Up to ten people.</span>
          </span>
          <.radio_group_item {g} value="team" id="field-choice-team" />
        </label>
      </.radio_group>
    </div>
    """
  end
end
```

### Kundi la fomu

Sehemu za fomu moja, zilizotenganishwa kwa mstari.

```elixir
defmodule MyAppWeb.FieldGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Separator
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6 p-6">
      <.field
        :let={c}
        id="field-group-name"
        name="field-group-name"
        label="Company name"
      >
        <.input {c} />
      </.field>
      <.separator />
      <.field
        :let={c}
        id="field-group-mail"
        name="field-group-mail"
        label="Email me a summary"
        orientation="horizontal"
      >
        <.checkbox {c} />
      </.field>
      <.button type="button">Continue</.button>
    </div>
    """
  end
end
```

### Mpangilio unaobadilika

Sehemu zinakaa kando kwa kando kukiwa na nafasi na kupangwa wima kusipokuwa na.

```elixir
defmodule MyAppWeb.FieldResponsive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-6 p-6 sm:grid-cols-2">
      <.field
        :let={c}
        id="field-wide-first"
        name="field-wide-first"
        label="First name"
      >
        <.input {c} autocomplete="given-name" />
      </.field>
      <.field
        :let={c}
        id="field-wide-last"
        name="field-wide-last"
        label="Last name"
      >
        <.input {c} autocomplete="family-name" />
      </.field>
    </div>
    """
  end
end
```

### Maelezo na mwelekeo

Maelezo chini ya kidhibiti, na lebo kando yake.

```elixir
defmodule MyAppWeb.FieldDescription do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-username"}
        label="Username"
        description="This is your public name. You can change it later."
      >
        <.input {c} placeholder="amina" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-city"}
        orientation="horizontal"
        label="City"
        description="Where you live."
      >
        <.input {c} class="w-40" placeholder="Dodoma" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-locked"}
        disabled
        label="Account number"
        description="A disabled field dims its label."
      >
        <.input {c} value="0042-1187" />
      </.field>
    </div>
    """
  end
end
```

### Makosa

Sehemu yenye kosa inaweka alama kwenye kidhibiti chake.

```elixir
defmodule MyAppWeb.FieldErrors do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    # Pairs are `{message, options}`, as Ecto gives them. The field translates
    # them from the host's `errors` domain; the last one carries a count.
    assigns =
      assign(assigns,
        blank: [{"can't be blank", []}],
        several: [
          {"has invalid format", []},
          {"should be at least %{count} character(s)",
           [count: 8, validation: :length, kind: :min]}
        ]
      )

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-name"}
        label="Name"
        errors={@blank}
      >
        <.input {c} value="" />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-email"}
        label="Email"
        description="We use it to send your receipt."
        errors={@several}
      >
        <.input {c} type="email" value="amina" />
      </.field>
    </div>
    """
  end
end
```

### Fomu yenye ukaguzi

Fomu inayokaguliwa kwenye seva inapojazwa.

```elixir
defmodule MyAppWeb.FieldForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Button

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "account") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  def handle_event("validate", %{"account" => params}, socket) do
    {:noreply,
     assign(socket, form: to_form(params, as: "account", errors: errors(params)), saved: nil)}
  end

  def handle_event("save", %{"account" => params}, socket) do
    # A submit counts every field as used, so every error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, form: to_form(%{}, as: "account"), saved: params["name"])}

      errors ->
        {:noreply,
         assign(socket, form: to_form(params, as: "account", errors: errors), saved: nil)}
    end
  end

  defp errors(params) do
    [
      name: blank(params["name"]),
      email: blank(params["email"]) || format(params["email"]),
      password: blank(params["password"]) || short(params["password"])
    ]
    |> Enum.flat_map(fn
      {_field, nil} -> []
      {field, error} -> [{field, error}]
    end)
  end

  defp blank(value) when value in [nil, ""], do: {"can't be blank", []}
  defp blank(_value), do: nil

  defp format(value), do: if(value =~ "@", do: nil, else: {"has invalid format", []})

  defp short(value) do
    if String.length(value) >= 8,
      do: nil,
      else:
        {"should be at least %{count} character(s)", [count: 8, validation: :length, kind: :min]}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field :let={c} field={@form[:name]} label="Name">
          <.input {c} autocomplete="name" />
        </.field>
        <.field
          :let={c}
          field={@form[:email]}
          label="Email"
          description="We use it to send your receipt."
        >
          <.input {c} type="email" autocomplete="email" />
        </.field>
        <.field :let={c} field={@form[:password]} label="Password">
          <.input {c} type="password" autocomplete="new-password" />
        </.field>
        <.button type="submit">
          Create account
        </.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm text-muted-foreground">
          {gettext("Account created for %{name}.", name: @saved)}
        </p>
      </.form>
    </div>
    """
  end
end
```

### Lazima, si lazima na kosa linalosogea

Alama kando ya lebo, msaada juu ya kidhibiti, na kosa linalofunguka chini yake.

```elixir
defmodule MyAppWeb.FieldMarks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "person") end)}
  end

  @impl true
  def handle_event("check", %{"person" => params}, socket) do
    errors =
      if String.trim(params["name"] || "") == "", do: [name: {"can't be blank", []}], else: []

    {:noreply, assign(socket, :form, to_form(params, as: "person", errors: errors))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="check"
        phx-submit="check"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:name]}
          label="Name"
          description="As it is on your card."
          description_position="above"
          mark="required"
          animate
        >
          <.input {c} required />
        </.field>
        <.field
          :let={c}
          field={@form[:nickname]}
          label="Nickname"
          mark="optional"
        >
          <.input {c} />
        </.field>
      </.form>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Lebo na maelezo yanaanzia kulia.

```elixir
defmodule MyAppWeb.FieldRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="grid w-full max-w-sm gap-6 p-6">
      <.field
        :let={c}
        id="field-rtl"
        name="field-rtl"
        label="Email"
        description="We never share it."
      >
        <.input {c} type="email" />
      </.field>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Haitaji mtindo wa APG; inaunganisha vipengele asilia (`for`, `aria-describedby`, `aria-invalid`).

`field/1` inachora lebo (`for` id ya kidhibiti), kidhibiti chenyewe, maelezo chini yake na maandishi ya kosa chini ya hayo, kisha inampa kidhibiti sifa zinazovifunga pamoja. Mtumiaji anazisambaza:

```heex
<.field :let={c} field={@form[:email]} label="Barua pepe" description="Hatuishiriki na yeyote.">
  <.input {c} type="email" autocomplete="email" />
</.field>
```

`c` ni ramani yenye `id`, `name`, `value`, `aria-describedby` na `aria-invalid` (na `disabled: true` uga ukiwa umezimwa). `aria-describedby` inataja tu id zilizo kwenye ukurasa: `<id>-description` kukiwa na maelezo, `<id>-error` kosa likionyeshwa. `aria-invalid` ni `"true"` wakati kosa linaonyeshwa, kwa hiyo kidhibiti kinapata mpaka wa rangi ya hatari.

`mark` inasema kando ya lebo kwamba jibu ni `required` (nyota, inayosomwa "inahitajika") au `optional` (kwa maneno). Weka alama kwa zile zilizo chache kwenye fomu. Ni maandishi tu: mpe kidhibiti `required` mwenyewe.

`description_position="above"` inaweka maelezo kati ya lebo na kidhibiti, kwa msaada unaohitajika kabla ya kuandika.

Ukiweka `animate` maandishi ya kosa yanafunguka kwa urefu wake, ili uga zilizo chini zisogee na zisiruke; kivinjari kisicho na `@starting-style` kinayaonyesha mara moja.

### Makosa

Ukiweka `field`, makosa yanaonyeshwa tu baada ya kidhibiti kutumika (`Phoenix.Component.used_input?/1`), ili fomu isianze ikiwa nyekundu yote. `errors` inachukua nafasi ya makosa ya uga na inaonyeshwa kila mara. Kosa ni jozi ya `{ujumbe, chaguo}` kama Ecto na `Phoenix.HTML.FormField` zinavyotoa, au maandishi ambayo tayari yametafsiriwa.

Jozi inatafsiriwa wakati wa kuchora kupitia Gettext ya programu yako, domeni `errors`: `Gettext.dgettext/4` kwa ujumbe, `Gettext.dngettext/6` chaguo likiwa na `:count`. Kisakinishi kinaelekeza hili kwenye Gettext ya programu yako. Ujumbe usio na tafsiri unaonekana kwa Kiingereza.

Kosa ni kizuizi cha `role="alert"`, kwa hiyo kisoma-skrini kinalitangaza linapotokea. Makosa kadhaa yanaonyeshwa kama orodha.

## Marejeo ya API

### `<.field>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:email]`. Unatoa id, jina, thamani na makosa. |
| `id` | `string` | `nil` | id ya kidhibiti. Inahitajika ikiwa hakuna `field`. Id za sehemu nyingine zinatokana nayo. |
| `name` | `string` | `—` | linapelekwa kwa kidhibiti. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | inapelekwa kwa kidhibiti. Ukiweka `field`, inatoka kwenye uga. |
| `label` (Inahitajika) | `string` | `—` | jina linaloonekana la kidhibiti. |
| `description` | `string` | `nil` | maelezo ya msaada chini ya kidhibiti. `aria-describedby` ya kidhibiti inayataja. |
| `errors` | `list` | `—` | inachukua nafasi ya makosa ya uga na inaonyeshwa kila mara: jozi za `{ujumbe, chaguo}` (zinatafsiriwa kutoka domeni ya `errors` ya programu yako) au maandishi yaliyotafsiriwa tayari. |
| `orientation` | `"vertical" \| "horizontal"` | `"vertical"` | `horizontal` inaweka lebo na maandishi kando ya kidhibiti. |
| `description_position` | `"below" \| "above"` | `"below"` | `below` (kawaida) au `above`, inayoweka maelezo kabla ya kidhibiti. Kwa mpangilio wa wima. |
| `mark` | `nil \| "required" \| "optional"` | `nil` | inasema kando ya lebo kwamba jibu ni `required` au `optional`. |
| `animate` | `boolean` | `false` | maandishi ya kosa yanafunguka kwa urefu wake yanapotokea. |
| `disabled` | `boolean` | `false` | inafifisha lebo na kumpa kidhibiti `disabled: true`. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha nje. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kidhibiti. `:let` inapokea ramani ya kusambaza juu yake. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi; kidhibiti chake ndicho kinachopata.
