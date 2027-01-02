# Radio Group

Kundi la vitufe vya duara asilia katika umbo la shadcn, lenye id, jina, thamani iliyochaguliwa na hali ya kosa kutoka kwa uga wa fomu.

```elixir
defmodule MyAppWeb.RadioGroupDescription do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.radio_group
        id={"#{@id}-delivery"}
        name="delivery"
        value="standard"
        aria-label="Delivery"
      >
        <:item
          value="standard"
          label="Standard"
          description="Two to three days."
        />
        <:item
          value="same_day"
          label="Same day"
          description="Order before 11:00."
        />
        <:item
          value="pickup"
          label="Collect from the shop"
          description="Ready in one hour."
        />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupDescription() {
	<div id="example" class="w-full max-w-sm">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-delivery", Name: "delivery", Value: "standard"},
			Attrs:   templ.Attributes{"aria-label": "Delivery"},
			Items: []ui.RadioGroupOption{
				{Value: "standard", Label: "Standard", Description: "Two to three days."},
				{Value: "same_day", Label: "Same day", Description: "Order before 11:00."},
				{Value: "pickup", Label: "Collect from the shop", Description: "Ready in one hour."},
			},
		})
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add radio_group
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.radio_group name="delivery" value="standard" aria-label="Usafirishaji">
  <:item value="standard" label="Kawaida" />
  <:item value="same_day" label="Siku hiyo hiyo" />
</.radio_group>
```

## Muundo

```text
radio_group
└── item (value, label, description)
```

## Radio group, select au segmented

Tumia radio kwa chaguo hadi takriban tano zinazostahili kuonekana pamoja. Zikiwa zaidi, tumia `select/1`.

## Mifano

### Kundi la chaguo

Chaguo moja kati ya machache.

```elixir
defmodule MyAppWeb.RadioGroupBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.radio_group
        id={"#{@id}-density"}
        name="density"
        value="comfortable"
        aria-label="Density"
      >
        <:item value="default" label="Default" />
        <:item value="comfortable" label="Comfortable" />
        <:item value="compact" label="Compact" />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupBasic() {
	<div id="example" class="w-full max-w-sm">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-density", Name: "density", Value: "comfortable"},
			Attrs:   templ.Attributes{"aria-label": "Density"},
			Items: []ui.RadioGroupOption{
				{Value: "default", Label: "Default"},
				{Value: "comfortable", Label: "Comfortable"},
				{Value: "compact", Label: "Compact"},
			},
		})
	</div>
}
```

### Mlalo

Vipengee bega kwa bega.

```elixir
defmodule MyAppWeb.RadioGroupHorizontal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.radio_group
        id={"#{@id}-size"}
        name="size"
        value="m"
        orientation="horizontal"
        aria-label="Size"
      >
        <:item value="s" label="Small" />
        <:item value="m" label="Medium" />
        <:item value="l" label="Large" />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupHorizontal() {
	<div id="example" class="w-full max-w-md">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control:     ui.Control{ID: "example-size", Name: "size", Value: "m"},
			Orientation: "horizontal",
			Attrs:       templ.Attributes{"aria-label": "Size"},
			Items: []ui.RadioGroupOption{
				{Value: "s", Label: "Small"},
				{Value: "m", Label: "Medium"},
				{Value: "l", Label: "Large"},
			},
		})
	</div>
}
```

### Kadi za kuchagua

Kadi nzima ni lebo, kwa hiyo inaweza kubonyezwa popote.

```elixir
defmodule MyAppWeb.RadioGroupChoiceCard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid w-full max-w-sm gap-3"
      role="radiogroup"
      aria-label="Plan"
    >
      <.label
        :for={
          {value, name, note} <- [
            {"basic", "Basic",
             "One person answers calls."},
            {"team", "Team", "Up to ten people."}
          ]
        }
        for={"#{@id}-#{value}"}
        class="flex items-start gap-3 rounded-lg border p-4 has-[:checked]:border-primary has-[:checked]:bg-muted/50"
      >
        <span class="grid flex-1 gap-1">
          <span class="text-sm font-medium">{name}</span>
          <span class="text-sm font-normal text-muted-foreground">{note}</span>
        </span>
        <.radio_group_item
          id={"#{@id}-#{value}"}
          name="plan"
          value={value}
          checked={value == "basic"}
        />
      </.label>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupChoiceCard() {
	{{
		plans := []struct{ value, name, note string }{
			{"basic", "Basic", "One person answers calls."},
			{"team", "Team", "Up to ten people."},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-3" role="radiogroup" aria-label="Plan">
		for _, plan := range plans {
			@ui.Label(ui.LabelProps{
				For:   "example-" + plan.value,
				Class: "flex items-start gap-3 rounded-lg border p-4 has-[:checked]:border-primary has-[:checked]:bg-muted/50",
			}) {
				<span class="grid flex-1 gap-1">
					<span class="text-sm font-medium">{ plan.name }</span>
					<span class="text-sm font-normal text-muted-foreground">{ plan.note }</span>
				</span>
				@ui.RadioGroupItem(ui.RadioGroupItemProps{
					ID:      "example-" + plan.value,
					Name:    "plan",
					Value:   plan.value,
					Checked: plan.value == "basic",
				})
			}
		}
	</div>
}
```

### Kundi la sehemu

Fieldset inalipa kundi jina kwa kila mtu, na legend inayoonekana.

```elixir
defmodule MyAppWeb.RadioGroupFieldset do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <fieldset id={@id} class="grid w-full max-w-sm gap-3">
      <legend class="mb-1 text-sm font-medium">
        How do you want your receipt?
      </legend>
      <.radio_group id={"#{@id}-receipt"} name="receipt" value="sms">
        <:item value="sms" label="Text message" />
        <:item value="email" label="Email" />
        <:item value="none" label="No receipt" />
      </.radio_group>
    </fieldset>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupFieldset() {
	<fieldset id="example" class="grid w-full max-w-sm gap-3">
		<legend class="mb-1 text-sm font-medium">
			How do you want your receipt?
		</legend>
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-receipt", Name: "receipt", Value: "sms"},
			Items: []ui.RadioGroupOption{
				{Value: "sms", Label: "Text message"},
				{Value: "email", Label: "Email"},
				{Value: "none", Label: "No receipt"},
			},
		})
	</fieldset>
}
```

### Imezimwa

Kundi zima au kipengee kimoja kinaweza kuzimwa.

```elixir
defmodule MyAppWeb.RadioGroupDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.radio_group
        id={"#{@id}-one"}
        name="one"
        value="pro"
        aria-label="Plan"
      >
        <:item value="free" label="Free" />
        <:item value="pro" label="Pro" />
        <:item value="team" label="Team, not available yet" disabled />
      </.radio_group>

      <.radio_group
        id={"#{@id}-all"}
        name="all"
        value="free"
        disabled
        aria-label="Locked plan"
      >
        <:item value="free" label="Free" />
        <:item value="pro" label="Pro" />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupDisabled() {
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-one", Name: "one", Value: "pro"},
			Attrs:   templ.Attributes{"aria-label": "Plan"},
			Items: []ui.RadioGroupOption{
				{Value: "free", Label: "Free"},
				{Value: "pro", Label: "Pro"},
				{Value: "team", Label: "Team, not available yet", Disabled: true},
			},
		})
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-all", Name: "all", Value: "free", Disabled: true},
			Attrs:   templ.Attributes{"aria-label": "Locked plan"},
			Items: []ui.RadioGroupOption{
				{Value: "free", Label: "Free"},
				{Value: "pro", Label: "Pro"},
			},
		})
	</div>
}
```

### Si sahihi

Kosa limeunganishwa na kundi na linasomwa.

```elixir
defmodule MyAppWeb.RadioGroupInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn -> ["Choose how to pay."] end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field :let={c} id={"#{@id}-pay"} label="Payment" errors={@errors}>
        <.radio_group {c} aria-labelledby={"#{c.id}-label"}>
          <:item value="cash" label="Cash on delivery" />
          <:item value="mobile" label="Mobile money" />
        </.radio_group>
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupInvalid() {
	{{
		pay := ui.FieldProps{
			ID: "example-pay", Label: "Payment",
			Errors: []string{"Choose how to pay."},
		}
	}}
	<div id="example" class="w-full max-w-sm">
		@ui.Field(pay) {
			@ui.RadioGroup(ui.RadioGroupProps{
				Control: pay.Control(),
				Attrs:   templ.Attributes{"aria-labelledby": pay.ID + "-label"},
				Items: []ui.RadioGroupOption{
					{Value: "cash", Label: "Cash on delivery"},
					{Value: "mobile", Label: "Mobile money"},
				},
			})
		}
	</div>
}
```

### Ndani ya uga

Ndani ya uga wenye lebo, maelezo na kosa.

```elixir
defmodule MyAppWeb.RadioGroupWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["Choose a plan to continue."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-size"}
        label="Size"
        description="You can change it later."
      >
        <.radio_group {c} value="m" aria-labelledby={"#{c.id}-label"}>
          <:item value="s" label="Small" />
          <:item value="m" label="Medium" />
          <:item value="l" label="Large" />
        </.radio_group>
      </.field>

      <.field :let={c} id={"#{@id}-plan"} label="Plan" errors={@errors}>
        <.radio_group {c} aria-labelledby={"#{c.id}-label"}>
          <:item value="free" label="Free" />
          <:item value="pro" label="Pro" />
        </.radio_group>
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupWithField() {
	{{
		size := ui.FieldProps{
			ID: "example-size", Value: "m",
			Label: "Size", Description: "You can change it later.",
		}
	}}
	{{
		plan := ui.FieldProps{
			ID: "example-plan", Label: "Plan",
			Errors: []string{"Choose a plan to continue."},
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Field(size) {
			@ui.RadioGroup(ui.RadioGroupProps{
				Control: size.Control(),
				Attrs:   templ.Attributes{"aria-labelledby": size.ID + "-label"},
				Items: []ui.RadioGroupOption{
					{Value: "s", Label: "Small"},
					{Value: "m", Label: "Medium"},
					{Value: "l", Label: "Large"},
				},
			})
		}
		@ui.Field(plan) {
			@ui.RadioGroup(ui.RadioGroupProps{
				Control: plan.Control(),
				Attrs:   templ.Attributes{"aria-labelledby": plan.ID + "-label"},
				Items: []ui.RadioGroupOption{
					{Value: "free", Label: "Free"},
					{Value: "pro", Label: "Pro"},
				},
			})
		}
	</div>
}
```

### Kadi

Kila kipengele ni kadi inayoweza kubonyezwa popote, yenye aikoni na mstari wa msaada.

```elixir
defmodule MyAppWeb.RadioGroupCards do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.radio_group
        id={"#{@id}-send"}
        name="send"
        value="phone"
        variant="card"
        orientation="horizontal"
        aria-label="Send the receipt by"
      >
        <:item
          value="phone"
          icon="phone"
          label="Phone"
          description="Arrives at once."
        />
        <:item
          value="email"
          icon="mail"
          label="Email"
          description="With the receipt attached."
        />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupCards() {
	<div id="example" class="w-full max-w-md">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control:     ui.Control{ID: "example-send", Name: "send", Value: "phone"},
			Variant:     "card",
			Orientation: "horizontal",
			Attrs:       templ.Attributes{"aria-label": "Send the receipt by"},
			Items: []ui.RadioGroupOption{
				{Value: "phone", Icon: "phone", Label: "Phone", Description: "Arrives at once."},
				{Value: "email", Icon: "mail", Label: "Email", Description: "With the receipt attached."},
			},
		})
	</div>
}
```

### Kulia kwenda kushoto

Duara zinahamia kulia na vitufe vya mishale vinafuata.

```elixir
defmodule MyAppWeb.RadioGroupRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RadioGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm">
      <.radio_group id={"#{@id}-pay"} name="pay_ar" value="cash" aria-label="طريقة الدفع">
        <:item value="cash" label="نقدا عند الاستلام" />
        <:item value="card" label="بطاقة" />
      </.radio_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ radioGroupRtl() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-sm">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "example-pay", Name: "pay_ar", Value: "cash"},
			Attrs:   templ.Attributes{"aria-label": "طريقة الدفع"},
			Items: []ui.RadioGroupOption{
				{Value: "cash", Label: "نقدا عند الاستلام"},
				{Value: "card", Label: "بطاقة"},
			},
		})
	</div>
}
```

## Kuhusu

HTML tu, hakuna JavaScript. Linatoa vipengele asilia vya `<input type="radio">` vyenye `name` moja, ndani ya kipengele chenye `role="radiogroup"`, kwa hiyo kivinjari kinafanya kazi: `Tab` inaingia kwenye kundi kwenye kitufe kilichochaguliwa, vitufe vya mshale vinahamia kwenye kitufe kinachofuata au kilichotangulia na kukichagua, na kundi linatumwa kama thamani moja. Nukta ni `circle` ya Lucide ambayo CSS inaionyesha kitufe kikiwa `:checked`.

Kitufe ni cha shadcn: `size-4 rounded-full border border-input shadow-xs`, chenye nukta iliyojazwa ya `size-2`. `orientation` ni `vertical` (`grid gap-3`) au `horizontal` (safu inayofunga mstari).

```heex
<.radio_group id="plan" name="plan" value="pro" aria-label="Mpango">
  <:item value="free" label="Bure" />
  <:item value="pro" label="Kitaalamu" description="Inalipwa kila mwezi." />
  <:item value="team" label="Timu" disabled />
</.radio_group>
```

Kwa vipengele vinavyohitaji HTML yake yenyewe, tumia kizuizi cha ndani cha kundi. Kinapokea ramani ambayo `radio_group_item/1` inahitaji; isambaze na uongeze `value` na `id` ya kipengele:

```heex
<.radio_group :let={g} id="plan" name="plan" value="pro" aria-label="Mpango">
  <div class="flex items-center gap-3">
    <.radio_group_item {g} value="free" id="plan-free" />
    <.label for="plan-free">Bure</.label>
  </div>
</.radio_group>
```

`variant="card"` inachora kila kipengele kama kadi inayoweza kubonyezwa popote, yenye `icon` ukipenda, na inaonyesha iliyochaguliwa kwa mpaka na usuli wake. Ukiweka `orientation="horizontal"` kadi zinagawana upana na kushuka mstari. `size` ni `sm`, `default` au `lg`.

Ukiweka `field={@form[:plan]}`, id, jina na thamani iliyochaguliwa vinatoka kwenye uga wa fomu. Uga ukiwa umetumika na una makosa, kundi na kila kitufe vinapata `aria-invalid="true"`. Ndani ya `<.field>`, sambaza ramani kwenye kundi, na lipe jina la lebo ya uga, kwa kuwa `<label for>` haiwezi kuelekeza kwenye kundi:

```heex
<.field :let={c} field={@form[:plan]} label="Mpango">
  <.radio_group {c} aria-labelledby={"#{c.id}-label"}>
    <:item value="free" label="Bure" />
  </.radio_group>
</.field>
```

Bila `name`, vitufe vinashiriki `id` ya kundi kama jina lao, kwa hiyo vitufe vya mshale bado vinahamia kati yao.

## Marejeo ya API

### `<.radio_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya kundi. Inahitajika kama hakuna `field`. Id za vipengele zinatokana nayo. |
| `name` | `string` | `—` | jina ambalo vitufe vinashiriki. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | thamani iliyochaguliwa (inalinganishwa kama maandishi). Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:plan]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `orientation` | `"vertical" \| "horizontal"` | `"vertical"` | `vertical` (kawaida) au `horizontal`. |
| `variant` | `"default" \| "card"` | `"default"` | `default`, au `card` inayochora kila `:item` kama kadi inayoweza kubonyezwa popote. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | kitufe cha px 16 (`default`), px 14 (`sm`) au px 20 (`lg`). Kwenye kadi pia nafasi ya ndani. |
| `disabled` | `boolean` | `false` | inazima kila kitufe kwenye kundi. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye kundi. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kundi: `aria-label` au `aria-labelledby` (moja inahitajika), `phx-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `item` | `value`, `id`, `label`, `description`, `icon`, `disabled`, `class` | kitufe kimoja pamoja na lebo yake. Sifa: `value` (kinachotumwa kikichaguliwa), `id`, `label`, `description`, `icon` (kwa `variant="card"`), `disabled`, `class`. |
| `inner_block` |  | vipengele vyenye HTML yake. `:let` inapokea ramani ya kusambaza kwenye kila `radio_group_item/1`. |

### `<.radio_group_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya kitufe. |
| `name` | `string` | `—` | jina ambalo vitufe vya kundi vinashiriki. Linatoka kwenye ramani ya kundi. |
| `value` (Inahitajika) | `any` | `—` | kinachotumwa kitufe hiki kikichaguliwa. |
| `selected` | `any` | `nil` | thamani iliyochaguliwa ya kundi. Kitufe hiki kinateuliwa ikiwa inalingana na `value`. |
| `checked` | `boolean` | `nil` | inabatilisha ulinganisho wa `selected` na `value`. |
| `invalid` | `boolean` | `false` | inaweka `aria-invalid="true"`. Inatoka kwenye ramani ya kundi. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | px 16, px 14 au px 20. Inatoka kwenye ramani ya kundi. |
| `disabled` | `boolean` | `false` | inazima kitufe. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye `input`. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `aria-*` (kama `aria-describedby`), `phx-*`. |

## Marejeo ya API (Go)

### `ui.RadioGroup`

`RadioGroup(p RadioGroupProps)`

RadioGroup is a set of native radio buttons where one can be chosen.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Id ya kidhibiti, ambayo lebo yake inaielekezea. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Orientation` | `string` | `vertical` (kawaida) au `horizontal`. |
| `Variant` | `string` | default or card. |
| `Size` | `string` | kitufe cha px 16 (`default`), px 14 (`sm`) au px 20 (`lg`). Kwenye kadi pia nafasi ya ndani. |
| `Items` | `[]RadioGroupOption` |  |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye kundi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.RadioGroupItem`

`RadioGroupItem(p RadioGroupItemProps)`

RadioGroupItem is one native radio button with its indicator dot.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | id ya kitufe. |
| `Name` | `string` | jina ambalo vitufe vya kundi vinashiriki. Linatoka kwenye ramani ya kundi. |
| `Value` | `string` | kinachotumwa kitufe hiki kikichaguliwa. |
| `Selected` | `string` | thamani iliyochaguliwa ya kundi. Kitufe hiki kinateuliwa ikiwa inalingana na `value`. |
| `Checked` | `bool` | inabatilisha ulinganisho wa `selected` na `value`. |
| `Invalid` | `bool` | inaweka `aria-invalid="true"`. Inatoka kwenye ramani ya kundi. |
| `Size` | `string` | px 16, px 14 au px 20. Inatoka kwenye ramani ya kundi. |
| `Disabled` | `bool` | inazima kitufe. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwenye `input`. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.RadioGroupOption`

RadioGroupOption is one radio button with its label in RadioGroupProps.Items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` |  |
| `Description` | `string` |  |
| `Icon` | `string` |  |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |

## Kibodi

Mtindo: Radio Group

| Kitufe | Kitendo |
| --- | --- |
| `Tab`, `Shift+Tab` | Huhamisha kitovu kwenye kundi, kwenye kitufe kilichochaguliwa (au cha kwanza), na kutoka nje |
| `ArrowDown`, `ArrowRight` | Huhamia kwenye kitufe kinachofuata na kukichagua |
| `ArrowUp`, `ArrowLeft` | Huhamia kwenye kitufe kilichotangulia na kukichagua |
| `Space` | Huchagua kitufe chenye kitovu kama hakuna kilichochaguliwa |
