# Form

Jinsi fomu za Phoenix, field na vidhibiti vya fomu vinavyofanya kazi pamoja, kwa ukaguzi na tafsiri.

```elixir
defmodule MyAppWeb.FormSignup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.NativeSelect
  import MyAppWeb.Components.UI.RadioGroup

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> initial_form() end)
     |> assign_new(:saved, fn -> nil end)}
  end

  def handle_event("validate", %{"signup" => params}, socket) do
    {:noreply,
     assign(socket,
       form: to_form(params, as: "signup", errors: errors(params)),
       saved: nil
     )}
  end

  def handle_event("save", %{"signup" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, form: initial_form(), saved: params["name"])}

      errors ->
        {:noreply,
         assign(socket, form: to_form(params, as: "signup", errors: errors), saved: nil)}
    end
  end

  defp initial_form, do: to_form(%{"plan" => "free"}, as: "signup")

  defp errors(params) do
    [
      name: blank(params["name"]),
      email: blank(params["email"]) || format(params["email"]),
      password: blank(params["password"]) || short(params["password"]),
      country: blank(params["country"]),
      terms: accepted(params["terms"])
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

  defp accepted("true"), do: nil
  defp accepted(_value), do: "You must accept the terms."

  def render(assigns) do
    assigns =
      assign(assigns, :countries, [
        {"Kenya", "ke"},
        {"Tanzania", "tz"},
        {"Uganda", "ug"}
      ])

    ~H"""
    <div id={@id} class="w-full max-w-xl">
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
        <.field :let={c} field={@form[:country]} label="Country">
          <.native_select
            {c}
            options={@countries}
            prompt="Choose a country"
          />
        </.field>
        <.field
          :let={c}
          field={@form[:plan]}
          label="Plan"
          description="You can change it later."
        >
          <.radio_group {c} aria-labelledby={"#{c.id}-label"}>
            <:item value="free" label="Free" />
            <:item value="pro" label="Pro" />
          </.radio_group>
        </.field>
        <.field
          :let={c}
          field={@form[:terms]}
          orientation="horizontal"
          label="Accept terms and conditions"
          description="You can read them at any time."
        >
          <.checkbox {c} />
        </.field>
        <.button type="submit">
          Create account
        </.button>
        <p :if={@saved} id="signup-saved" role="status" class="text-sm text-muted-foreground">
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

func openFormSignup() Example { return &formSignup{plan: "free"} }

type formSignup struct {
	name, email, password, country, plan, terms string
	saved                                       string
	form                                        url.Values
	submitted                                   bool
}

func (f *formSignup) handle(e *Event) {
	f.name = e.get("signup[name]")
	f.email = e.get("signup[email]")
	f.password = e.get("signup[password]")
	f.country = e.get("signup[country]")
	f.plan = e.get("signup[plan]")
	f.terms = e.get("signup[terms]")
	f.form = e.Form
	switch e.Name {
	case "validate":
		f.submitted = false
		f.saved = ""
	case "save":
		f.submitted = true
		if len(f.errors(e.ctx, true)) == 0 {
			f.saved = f.name
			f.name, f.email, f.password, f.country, f.plan, f.terms = "", "", "", "", "free", ""
			f.form = nil
			f.submitted = false
		} else {
			f.saved = ""
		}
	}
}

func (f *formSignup) errors(ctx context.Context, all bool) map[string][]string {
	errs := map[string][]string{}
	used := func(name string) bool { return all || f.submitted || moja.Used(f.form, name) }
	if used("signup[name]") && f.name == "" {
		errs["name"] = []string{"can't be blank"}
	}
	if used("signup[email]") {
		if f.email == "" {
			errs["email"] = []string{"can't be blank"}
		} else if !strings.Contains(f.email, "@") {
			errs["email"] = []string{"has invalid format"}
		}
	}
	if used("signup[password]") {
		if f.password == "" {
			errs["password"] = []string{"can't be blank"}
		} else if utf8.RuneCountInString(f.password) < 8 {
			errs["password"] = []string{fmt.Sprintf("should be at least %v character(s)", 8)}
		}
	}
	if used("signup[country]") && f.country == "" {
		errs["country"] = []string{"can't be blank"}
	}
	if used("signup[terms]") && f.terms != "true" {
		errs["terms"] = []string{"You must accept the terms."}
	}
	return errs
}

templ (f *formSignup) view() {
	{{
		errs := f.errors(ctx, false)
		countries := []ui.SelectOption{
			{Label: "Kenya", Value: "ke"},
			{Label: "Tanzania", Value: "tz"},
			{Label: "Uganda", Value: "ug"},
		}
		name := ui.FieldProps{
			ID: "signup_name", Name: "signup[name]", Value: f.name,
			Label: "Name", Errors: errs["name"],
		}
		email := ui.FieldProps{
			ID: "signup_email", Name: "signup[email]", Value: f.email,
			Label:       "Email",
			Description: "We use it to send your receipt.",
			Errors:      errs["email"],
		}
		password := ui.FieldProps{
			ID: "signup_password", Name: "signup[password]", Value: f.password,
			Label: "Password", Errors: errs["password"],
		}
		country := ui.FieldProps{
			ID: "signup_country", Name: "signup[country]", Value: f.country,
			Label: "Country", Errors: errs["country"],
		}
		plan := ui.FieldProps{
			ID: "signup_plan", Name: "signup[plan]", Value: f.plan,
			Label:       "Plan",
			Description: "You can change it later.",
		}
		terms := ui.FieldProps{
			ID: "signup_terms", Name: "signup[terms]", Value: f.terms,
			Orientation: "horizontal",
			Label:       "Accept terms and conditions",
			Description: "You can read them at any time.",
			Errors:      errs["terms"],
		}
	}}
	<div id="example" class="w-full max-w-xl">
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
			@ui.Field(country) {
				@ui.NativeSelect(ui.NativeSelectProps{
					Control: country.Control(),
					Options: countries,
					Prompt:  "Choose a country",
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
			@ui.Field(terms) {
				@ui.Checkbox(ui.CheckboxProps{Control: terms.Control()})
			}
			@ui.Button(ui.ButtonProps{Type: "submit"}) {
				Create account
			}
			if f.saved != "" {
				<p id="signup-saved" role="status" class="text-sm text-muted-foreground">
					{ fmt.Sprintf("Account created for %v.", f.saved) }
				</p>
			}
		</form>
	</div>
}
```

## Matumizi

```heex
<.form for={@form} id="profile" phx-change="validate" phx-submit="save">
  <.field :let={c} field={@form[:name]} label="Jina">
    <.input {c} />
  </.field>
  <.button type="submit">Hifadhi</.button>
</.form>
```

Hakuna kijenzi cha fomu: tumia `Phoenix.Component.form/1` pamoja na `field` na vidhibiti.

## Ufikikaji

Kila kidhibiti kinahitaji lebo, na makosa yanaonekana baada ya kidhibiti kutumika.

## Mifano

### Mipangilio

Mipangilio inayohifadhiwa kwa aina kadhaa za vidhibiti.

```elixir
defmodule MyAppWeb.FormSettings do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Slider
  import MyAppWeb.Components.UI.Switch
  import MyAppWeb.Components.UI.Textarea

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> initial_form() end)
     |> assign_new(:saved, fn -> nil end)}
  end

  def handle_event("validate", %{"settings" => params}, socket) do
    {:noreply,
     assign(socket,
       form: to_form(params, as: "settings", errors: errors(params)),
       saved: nil
     )}
  end

  def handle_event("save", %{"settings" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply,
         assign(socket, form: to_form(params, as: "settings"), saved: params["username"])}

      errors ->
        {:noreply,
         assign(socket, form: to_form(params, as: "settings", errors: errors), saved: nil)}
    end
  end

  defp initial_form, do: to_form(%{"notifications" => "true", "volume" => "40"}, as: "settings")

  defp errors(params) do
    [
      username: blank(params["username"]) || short(params["username"]),
      bio: long(params["bio"])
    ]
    |> Enum.flat_map(fn
      {_field, nil} -> []
      {field, error} -> [{field, error}]
    end)
  end

  defp blank(value) when value in [nil, ""], do: {"can't be blank", []}
  defp blank(_value), do: nil

  defp short(value) do
    if String.length(value) >= 3,
      do: nil,
      else:
        {"should be at least %{count} character(s)", [count: 3, validation: :length, kind: :min]}
  end

  defp long(value) when value in [nil, ""], do: nil

  defp long(value) do
    if String.length(value) <= 160,
      do: nil,
      else: "Keep the bio under 160 characters."
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:username]}
          label="Username"
          description="This is your public name. You can change it later."
        >
          <.input_group>
            <.input_group_addon>
              <.input_group_text>@</.input_group_text>
            </.input_group_addon>
            <.input_group_input {c} autocomplete="username" />
          </.input_group>
        </.field>
        <.field
          :let={c}
          field={@form[:bio]}
          label="Bio"
          description="A few words about you."
        >
          <.textarea {c} rows="4" placeholder="Tell us about yourself." />
        </.field>
        <.field
          :let={c}
          field={@form[:notifications]}
          orientation="horizontal"
          label="Notifications"
          description="Get an email when someone signs in."
        >
          <.switch {c} />
        </.field>
        <.field
          :let={c}
          field={@form[:volume]}
          label="Volume"
          description="How loud the alarm rings."
        >
          <div class="grid gap-2">
            <.slider {c} min={0} max={100} step={1} />
            <output for={c.id} class="text-sm text-muted-foreground tabular-nums">
              {@form[:volume].value}
            </output>
          </div>
        </.field>
        <.button type="submit">
          Save settings
        </.button>
        <p :if={@saved} id="settings-saved" role="status" class="text-sm text-muted-foreground">
          {gettext("Settings saved for %{name}.", name: @saved)}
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
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openFormSettings() Example { return &formSettings{notifications: "true", volume: "40"} }

type formSettings struct {
	username, bio, notifications, volume string
	saved                                string
	form                                 url.Values
	submitted                            bool
}

func (f *formSettings) handle(e *Event) {
	f.username = e.get("settings[username]")
	f.bio = e.get("settings[bio]")
	f.notifications = e.get("settings[notifications]")
	f.volume = e.get("settings[volume]")
	f.form = e.Form
	switch e.Name {
	case "validate":
		f.submitted = false
		f.saved = ""
	case "save":
		f.submitted = true
		if len(f.errors(e.ctx, true)) == 0 {
			f.saved = f.username
			f.submitted = false
		} else {
			f.saved = ""
		}
	}
}

func (f *formSettings) errors(ctx context.Context, all bool) map[string][]string {
	errs := map[string][]string{}
	used := func(name string) bool { return all || f.submitted || moja.Used(f.form, name) }
	if used("settings[username]") {
		if f.username == "" {
			errs["username"] = []string{"can't be blank"}
		} else if utf8.RuneCountInString(f.username) < 3 {
			errs["username"] = []string{fmt.Sprintf("should be at least %v character(s)", 3)}
		}
	}
	if used("settings[bio]") && f.bio != "" && utf8.RuneCountInString(f.bio) > 160 {
		errs["bio"] = []string{"Keep the bio under 160 characters."}
	}
	return errs
}

templ (f *formSettings) view() {
	{{
		errs := f.errors(ctx, false)
		username := ui.FieldProps{
			ID: "settings_username", Name: "settings[username]", Value: f.username,
			Label:       "Username",
			Description: "This is your public name. You can change it later.",
			Errors:      errs["username"],
		}
		bio := ui.FieldProps{
			ID: "settings_bio", Name: "settings[bio]", Value: f.bio,
			Label:       "Bio",
			Description: "A few words about you.",
			Errors:      errs["bio"],
		}
		notifications := ui.FieldProps{
			ID: "settings_notifications", Name: "settings[notifications]", Value: f.notifications,
			Orientation: "horizontal",
			Label:       "Notifications",
			Description: "Get an email when someone signs in.",
		}
		volume := ui.FieldProps{
			ID: "settings_volume", Name: "settings[volume]", Value: f.volume,
			Label:       "Volume",
			Description: "How loud the alarm rings.",
		}
	}}
	<div id="example" class="w-full max-w-xl">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-6"
		>
			@ui.Field(username) {
				@ui.InputGroup(ui.InputGroupProps{}) {
					@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
						@ui.InputGroupText(ui.PartProps{}) {
							{ "@" }
						}
					}
					@ui.InputGroupInput(ui.InputGroupInputProps{
						Control: username.Control(),
						Attrs:   templ.Attributes{"autocomplete": "username"},
					})
				}
			}
			@ui.Field(bio) {
				@ui.Textarea(ui.TextareaProps{
					Control: bio.Control(),
					Attrs: templ.Attributes{
						"rows":        "4",
						"placeholder": "Tell us about yourself.",
					},
				})
			}
			@ui.Field(notifications) {
				@ui.Switch(ui.SwitchProps{Control: notifications.Control()})
			}
			@ui.Field(volume) {
				<div class="grid gap-2">
					@ui.Slider(ui.SliderProps{Control: volume.Control(), Min: new(0.0), Max: new(100.0), Step: 1})
					<output for={ volume.ID } class="text-sm text-muted-foreground tabular-nums">
						{ f.volume }
					</output>
				</div>
			}
			@ui.Button(ui.ButtonProps{Type: "submit"}) {
				Save settings
			}
			if f.saved != "" {
				<p id="settings-saved" role="status" class="text-sm text-muted-foreground">
					{ fmt.Sprintf("Settings saved for %v.", f.saved) }
				</p>
			}
		</form>
	</div>
}
```

### Fomu ya mawasiliano

Seva inakagua kila sehemu ikishatumika, kisha inathibitisha kutuma.

```elixir
defmodule MyAppWeb.FormContact do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Textarea
  import MyAppWeb.Components.UI.Button

  def mount(socket),
    do: {:ok, assign(socket, tick: 0, sent: false, form: to_form(%{}, as: "contact"))}

  def handle_event("validate", %{"contact" => params}, socket),
    do: {:noreply, assign(socket, form: build_form(params), sent: false)}

  def handle_event("send", %{"contact" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    if errors(params) == [] do
      {:noreply, assign(socket, form: to_form(%{}, as: "contact"), sent: true)}
    else
      {:noreply, assign(socket, form: build_form(params), sent: false)}
    end
  end

  defp build_form(params), do: to_form(params, as: "contact", errors: errors(params))

  defp errors(params) do
    for key <- ~w(name message)a, params[Atom.to_string(key)] in [nil, ""] do
      {key, {"can't be blank", []}}
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.form
        for={@form}
        id="form-contact"
        phx-change="validate"
        phx-submit="send"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field :let={c} field={@form[:name]} label="Name">
          <.input {c} autocomplete="name" />
        </.field>
        <.field :let={c} field={@form[:message]} label="Message">
          <.textarea {c} rows="4" />
        </.field>
        <.button type="submit">Send message</.button>
        <p :if={@sent} role="status" class="text-sm text-muted-foreground">
          Message sent.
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
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openFormContact() Example { return &formContact{} }

type formContact struct {
	name, message string
	sent          bool
	form          url.Values
	submitted     bool
}

func (f *formContact) handle(e *Event) {
	f.name = e.get("contact[name]")
	f.message = e.get("contact[message]")
	f.form = e.Form
	switch e.Name {
	case "validate":
		f.submitted = false
		f.sent = false
	case "send":
		f.submitted = true
		if len(f.errors(e.ctx, true)) == 0 {
			f.name, f.message = "", ""
			f.form = nil
			f.submitted = false
			f.sent = true
		} else {
			f.sent = false
		}
	}
}

func (f *formContact) errors(ctx context.Context, all bool) map[string][]string {
	errs := map[string][]string{}
	used := func(name string) bool { return all || f.submitted || moja.Used(f.form, name) }
	if used("contact[name]") && f.name == "" {
		errs["name"] = []string{"can't be blank"}
	}
	if used("contact[message]") && f.message == "" {
		errs["message"] = []string{"can't be blank"}
	}
	return errs
}

templ (f *formContact) view() {
	{{
		errs := f.errors(ctx, false)
		name := ui.FieldProps{
			ID: "contact_name", Name: "contact[name]", Value: f.name,
			Label: "Name", Errors: errs["name"],
		}
		message := ui.FieldProps{
			ID: "contact_message", Name: "contact[message]", Value: f.message,
			Label: "Message", Errors: errs["message"],
		}
	}}
	<div id="example" class="w-full max-w-sm p-6">
		<form
			id="form-contact"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("send"))... }
			class="grid gap-6"
		>
			@ui.Field(name) {
				@ui.Input(ui.InputProps{Control: name.Control(), Attrs: templ.Attributes{"autocomplete": "name"}})
			}
			@ui.Field(message) {
				@ui.Textarea(ui.TextareaProps{Control: message.Control(), Attrs: templ.Attributes{"rows": "4"}})
			}
			@ui.Button(ui.ButtonProps{Type: "submit"}) {
				Send message
			}
			if f.sent {
				<p role="status" class="text-sm text-muted-foreground">
					Message sent.
				</p>
			}
		</form>
	</div>
}
```

## Kuhusu

`form` si kipengele cha kisakinishaji. Ukurasa huu wa marejeo unaonyesha jinsi vidhibiti vinavyoshiriki id, jina, thamani na hali ya kosa kutoka kwa uga wa fomu, na jinsi `<.field>` inavyounganisha lebo, maelezo na maandishi ya kosa.

## Kibodi

Mtindo: hakuna

Hakuna vitufe vya kipengele hiki. Vidhibiti vya fomu vinavyoonekana vina vitufe vyake vya asili.
