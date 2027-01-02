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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldInput() {
	{{
		name := ui.FieldProps{ID: "field-input-name", Name: "field-input-name", Label: "Full name"}
		phone := ui.FieldProps{
			ID:          "field-input-phone",
			Name:        "field-input-phone",
			Label:       "Phone number",
			Description: "We send your receipt here.",
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6 p-6">
		@ui.Field(name) {
			@ui.Input(ui.InputProps{Control: name.Control(), Attrs: templ.Attributes{"autocomplete": "name"}})
		}
		@ui.Field(phone) {
			@ui.Input(ui.InputProps{Control: phone.Control(), Type: "tel"})
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add field
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldTextarea() {
	{{
		msg := ui.FieldProps{
			ID:          "field-textarea",
			Name:        "field-textarea",
			Label:       "What happened?",
			Description: "A few sentences are enough.",
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6 p-6">
		@ui.Field(msg) {
			@ui.Textarea(ui.TextareaProps{Control: msg.Control(), Attrs: templ.Attributes{"rows": "4"}})
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldSelect() {
	{{ department := ui.FieldProps{ID: "field-select", Name: "field-select", Label: "Department"} }}
	<div id="example" class="grid w-full max-w-sm gap-6 p-6">
		@ui.Field(department) {
			@ui.Select(ui.SelectProps{
				Control:     department.Control(),
				Placeholder: "Choose one",
				Options: []ui.SelectOption{
					{Label: "Sales", Value: "sales"},
					{Label: "Support", Value: "support"},
				},
			})
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldSlider() {
	{{
		ring := ui.FieldProps{
			ID:          "field-slider",
			Name:        "field-slider",
			Label:       "Ring time",
			Description: "Seconds before the next person is rung.",
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6 p-6">
		@ui.Field(ring) {
			@ui.Slider(ui.SliderProps{Control: ring.Control(), Min: new(5.0), Max: new(60.0), Step: 5})
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldFieldset() {
	{{
		street := ui.FieldProps{ID: "field-set-street", Name: "field-set-street", Label: "Street"}
		city := ui.FieldProps{ID: "field-set-city", Name: "field-set-city", Label: "City"}
		post := ui.FieldProps{ID: "field-set-post", Name: "field-set-post", Label: "Postal code"}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6 p-6">
		<fieldset class="grid gap-4">
			<legend class="mb-1 font-medium">Address</legend>
			<p class="text-sm text-muted-foreground">Where we deliver.</p>
			@ui.Field(street) {
				@ui.Input(ui.InputProps{
					Control: street.Control(),
					Attrs:   templ.Attributes{"autocomplete": "street-address"},
				})
			}
			<div class="grid grid-cols-2 gap-4">
				@ui.Field(city) {
					@ui.Input(ui.InputProps{Control: city.Control()})
				}
				@ui.Field(post) {
					@ui.Input(ui.InputProps{Control: post.Control()})
				}
			</div>
		</fieldset>
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldCheckbox() {
	{{
		calls := ui.FieldProps{
			ID: "field-checkbox-calls", Name: "field-checkbox-calls",
			Label: "Missed calls", Orientation: "horizontal",
		}
		bills := ui.FieldProps{
			ID: "field-checkbox-bills", Name: "field-checkbox-bills",
			Label: "Bills", Orientation: "horizontal",
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6 p-6">
		@ui.Field(calls) {
			@ui.Checkbox(ui.CheckboxProps{Control: calls.Control()})
		}
		@ui.Field(bills) {
			@ui.Checkbox(ui.CheckboxProps{Control: bills.Control()})
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldRadio() {
	<div id="example" class="grid w-full max-w-sm gap-6 p-6">
		<fieldset class="grid gap-3">
			<legend class="mb-2 text-sm font-medium">
				How often do you want a report?
			</legend>
			@ui.RadioGroup(ui.RadioGroupProps{
				Control: ui.Control{ID: "field-radio", Name: "report", Value: "week"},
				Attrs:   templ.Attributes{"aria-label": "Report frequency"},
				Items: []ui.RadioGroupOption{
					{Value: "day", Label: "Every day"},
					{Value: "week", Label: "Every week"},
					{Value: "month", Label: "Every month"},
				},
			})
		</fieldset>
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldSwitch() {
	{{
		night := ui.FieldProps{
			ID:          "field-switch",
			Name:        "field-switch",
			Label:       "Night mode for calls",
			Description: "Send callers to voicemail after 18:00.",
			Orientation: "horizontal",
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6 p-6">
		@ui.Field(night) {
			@ui.Switch(ui.SwitchProps{Control: night.Control(), Checked: true})
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldChoiceCard() {
	<div id="example" class="grid w-full max-w-sm gap-6 p-6">
		@ui.RadioGroup(ui.RadioGroupProps{
			Control: ui.Control{ID: "field-choice", Name: "plan", Value: "team"},
			Attrs:   templ.Attributes{"aria-label": "Plan"},
		}) {
			<label
				for="field-choice-solo"
				class="flex cursor-pointer items-start justify-between gap-3 rounded-lg border p-4 has-[:checked]:border-primary has-[:checked]:bg-primary/5"
			>
				<span class="grid gap-1">
					<span class="text-sm font-medium">Solo</span>
					<span class="text-sm text-muted-foreground">One person, one number.</span>
				</span>
				@ui.RadioGroupItem(ui.RadioGroupItemProps{
					ID: "field-choice-solo", Name: "plan", Value: "solo", Selected: "team",
				})
			</label>
			<label
				for="field-choice-team"
				class="flex cursor-pointer items-start justify-between gap-3 rounded-lg border p-4 has-[:checked]:border-primary has-[:checked]:bg-primary/5"
			>
				<span class="grid gap-1">
					<span class="text-sm font-medium">Team</span>
					<span class="text-sm text-muted-foreground">Up to ten people.</span>
				</span>
				@ui.RadioGroupItem(ui.RadioGroupItemProps{
					ID: "field-choice-team", Name: "plan", Value: "team", Selected: "team",
				})
			</label>
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldGroup() {
	{{
		company := ui.FieldProps{ID: "field-group-name", Name: "field-group-name", Label: "Company name"}
		mail := ui.FieldProps{
			ID: "field-group-mail", Name: "field-group-mail",
			Label: "Email me a summary", Orientation: "horizontal",
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6 p-6">
		@ui.Field(company) {
			@ui.Input(ui.InputProps{Control: company.Control()})
		}
		@ui.Separator(ui.SeparatorProps{})
		@ui.Field(mail) {
			@ui.Checkbox(ui.CheckboxProps{Control: mail.Control()})
		}
		@ui.Button(ui.ButtonProps{Type: "button"}) {
			Continue
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldResponsive() {
	{{
		first := ui.FieldProps{ID: "field-wide-first", Name: "field-wide-first", Label: "First name"}
		last := ui.FieldProps{ID: "field-wide-last", Name: "field-wide-last", Label: "Last name"}
	}}
	<div id="example" class="grid w-full max-w-lg gap-6 p-6 sm:grid-cols-2">
		@ui.Field(first) {
			@ui.Input(ui.InputProps{Control: first.Control(), Attrs: templ.Attributes{"autocomplete": "given-name"}})
		}
		@ui.Field(last) {
			@ui.Input(ui.InputProps{Control: last.Control(), Attrs: templ.Attributes{"autocomplete": "family-name"}})
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldDescription() {
	{{
		username := ui.FieldProps{
			ID:          "example-username",
			Label:       "Username",
			Description: "This is your public name. You can change it later.",
		}
		city := ui.FieldProps{
			ID:          "example-city",
			Orientation: "horizontal",
			Label:       "City",
			Description: "Where you live.",
		}
		locked := ui.FieldProps{
			ID:          "example-locked",
			Disabled:    true,
			Label:       "Account number",
			Description: "A disabled field dims its label.",
		}
		lockedControl := locked.Control()
		lockedControl.Value = "0042-1187"
	}}
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Field(username) {
			@ui.Input(ui.InputProps{
				Control: username.Control(),
				Attrs:   templ.Attributes{"placeholder": "amina"},
			})
		}
		@ui.Field(city) {
			@ui.Input(ui.InputProps{
				Control: city.Control(),
				Class:   "w-40",
				Attrs:   templ.Attributes{"placeholder": "Dodoma"},
			})
		}
		@ui.Field(locked) {
			@ui.Input(ui.InputProps{Control: lockedControl})
		}
	</div>
}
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

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ fieldErrors() {
	{{
		name := ui.FieldProps{
			ID:     "example-name",
			Label:  "Name",
			Errors: []string{"can't be blank"},
		}
		email := ui.FieldProps{
			ID:          "example-email",
			Label:       "Email",
			Description: "We use it to send your receipt.",
			Errors: []string{
				"has invalid format",
				fmt.Sprintf("should be at least %v character(s)", 8),
			},
		}
		emailControl := email.Control()
		emailControl.Value = "amina"
	}}
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Field(name) {
			@ui.Input(ui.InputProps{Control: name.Control()})
		}
		@ui.Field(email) {
			@ui.Input(ui.InputProps{Control: emailControl, Type: "email"})
		}
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"fmt"
	"net/url"
	"strings"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openFieldForm() Example { return &fieldForm{} }

type fieldForm struct {
	name, email, password string
	saved                 string
	form                  url.Values
	submitted             bool
}

func (f *fieldForm) handle(e *Event) {
	f.name = e.get("account[name]")
	f.email = e.get("account[email]")
	f.password = e.get("account[password]")
	f.form = e.Form
	switch e.Name {
	case "validate":
		f.submitted = false
		f.saved = ""
	case "save":
		f.submitted = true
		if len(f.errors(e.ctx, true)) == 0 {
			f.saved = f.name
			f.name, f.email, f.password = "", "", ""
			f.form = nil
			f.submitted = false
		} else {
			f.saved = ""
		}
	}
}

func (f *fieldForm) errors(ctx context.Context, all bool) map[string][]string {
	errs := map[string][]string{}
	used := func(name string) bool { return all || f.submitted || moja.Used(f.form, name) }
	if used("account[name]") && f.name == "" {
		errs["name"] = []string{"can't be blank"}
	}
	if used("account[email]") {
		if f.email == "" {
			errs["email"] = []string{"can't be blank"}
		} else if !strings.Contains(f.email, "@") {
			errs["email"] = []string{"has invalid format"}
		}
	}
	if used("account[password]") {
		if f.password == "" {
			errs["password"] = []string{"can't be blank"}
		} else if utf8.RuneCountInString(f.password) < 8 {
			errs["password"] = []string{fmt.Sprintf("should be at least %v character(s)", 8)}
		}
	}
	return errs
}

templ (f *fieldForm) view() {
	{{
		errs := f.errors(ctx, false)
		name := ui.FieldProps{
			ID: "account_name", Name: "account[name]", Value: f.name,
			Label: "Name", Errors: errs["name"],
		}
		email := ui.FieldProps{
			ID: "account_email", Name: "account[email]", Value: f.email,
			Label:       "Email",
			Description: "We use it to send your receipt.",
			Errors:      errs["email"],
		}
		password := ui.FieldProps{
			ID: "account_password", Name: "account[password]", Value: f.password,
			Label: "Password", Errors: errs["password"],
		}
	}}
	<div id="example" class="w-full max-w-sm">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-6"
		>
			@ui.Field(name) {
				@ui.Input(ui.InputProps{Control: name.Control(), Attrs: templ.Attributes{"autocomplete": "name"}})
			}
			@ui.Field(email) {
				@ui.Input(ui.InputProps{Control: email.Control(), Type: "email", Attrs: templ.Attributes{"autocomplete": "email"}})
			}
			@ui.Field(password) {
				@ui.Input(ui.InputProps{Control: password.Control(), Type: "password", Attrs: templ.Attributes{"autocomplete": "new-password"}})
			}
			@ui.Button(ui.ButtonProps{Type: "submit"}) {
				Create account
			}
			if f.saved != "" {
				<p id="example-saved" role="status" class="text-sm text-muted-foreground">
					{ fmt.Sprintf("Account created for %v.", f.saved) }
				</p>
			}
		</form>
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openFieldMarks() Example { return &fieldMarks{} }

type fieldMarks struct {
	name, nickname string
	form           url.Values
}

func (f *fieldMarks) handle(e *Event) {
	if e.Name == "check" {
		f.name = e.get("person[name]")
		f.nickname = e.get("person[nickname]")
		f.form = e.Form
	}
}

templ (f *fieldMarks) view() {
	{{
		var nameErrs []string
		if moja.Used(f.form, "person[name]") && strings.TrimSpace(f.name) == "" {
			nameErrs = []string{"can't be blank"}
		}
		name := ui.FieldProps{
			ID:               "person_name",
			Name:             "person[name]",
			Value:            f.name,
			Label:            "Name",
			Description:      "As it is on your card.",
			DescriptionAbove: true,
			Mark:             "required",
			Animate:          true,
			Errors:           nameErrs,
		}
		nickname := ui.FieldProps{
			ID:    "person_nickname",
			Name:  "person[nickname]",
			Value: f.nickname,
			Label: "Nickname",
			Mark:  "optional",
		}
	}}
	<div id="example" class="w-full max-w-sm">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("check"))... }
			{ moja.On("submit", moja.Post("check"))... }
			class="grid gap-6"
		>
			@ui.Field(name) {
				@ui.Input(ui.InputProps{Control: name.Control(), Attrs: templ.Attributes{"required": true}})
			}
			@ui.Field(nickname) {
				@ui.Input(ui.InputProps{Control: nickname.Control()})
			}
		</form>
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fieldRTL() {
	{{
		email := ui.FieldProps{
			ID:          "field-rtl",
			Name:        "field-rtl",
			Label:       "Email",
			Description: "We never share it.",
		}
	}}
	<div id="example" dir="rtl" class="grid w-full max-w-sm gap-6 p-6">
		@ui.Field(email) {
			@ui.Input(ui.InputProps{Control: email.Control(), Type: "email"})
		}
	</div>
}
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

## Marejeo ya API (Go)

### `ui.Field`

`Field(p FieldProps)`

Field is a control, its children, with its label, description and errors.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | ID is the control's id. The ids of the parts come from it. |
| `Name` | `string` |  |
| `Value` | `string` |  |
| `Label` | `string` | jina linaloonekana la kidhibiti. |
| `Description` | `string` | maelezo ya msaada chini ya kidhibiti. `aria-describedby` ya kidhibiti inayataja. |
| `Errors` | `[]string` | Errors are texts in the person's language. Show them once the control has been used, so that a form does not open covered in red. |
| `Orientation` | `string` | `horizontal` inaweka lebo na maandishi kando ya kidhibiti. |
| `DescriptionAbove` | `bool` | DescriptionAbove puts the description before the control. |
| `Mark` | `string` | inasema kando ya lebo kwamba jibu ni `required` au `optional`. |
| `Animate` | `bool` | maandishi ya kosa yanafunguka kwa urefu wake yanapotokea. |
| `Disabled` | `bool` | inafifisha lebo na kumpa kidhibiti `disabled: true`. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwa hiyo yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi; kidhibiti chake ndicho kinachopata.
