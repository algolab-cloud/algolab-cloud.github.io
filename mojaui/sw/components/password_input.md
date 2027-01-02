# Password Input

Sehemu ya nenosiri yenye kuonyesha na kuficha, tahadhari ya Caps Lock na mstari wa hiari wa nguvu ambao kiwango chake kinatoka kwa seva.

```elixir
defmodule MyAppWeb.PasswordInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-current"}>Password</.label>
        <.password_input id={"#{@id}-current"} name="password" />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Door code word</.label>
        <.password_input
          id={"#{@id}-small"}
          name="code_word"
          size="sm"
          autocomplete="off"
          value="acacia"
        />
      </div>
      <span class="sr-only" id={"#{@id}-tick"}>{@tick}</span>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPasswordInputBasic() Example { return &passwordInputBasic{} }

type passwordInputBasic struct {
	count int
}

func (p *passwordInputBasic) tick(n int) { p.count = n }

templ (p *passwordInputBasic) view() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-current"}) {
				Password
			}
			@ui.PasswordInput(ui.PasswordInputProps{
				Control: ui.Control{ID: "example-current", Name: "password"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-small"}) {
				Door code word
			}
			@ui.PasswordInput(ui.PasswordInputProps{
				Control: ui.Control{ID: "example-small", Name: "code_word", Value: "acacia"},
				Size:    "sm",
				Attrs:   templ.Attributes{"autocomplete": "off"},
			})
		</div>
		<span class="sr-only" id="example-tick">{ strconv.Itoa(p.count) }</span>
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add password_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.label for="password">Nenosiri</.label>
<.password_input id="password" name="password" autocomplete="current-password" />
```

## Nguvu

`strength` inachora upau. Ikokotoe kwenye seva, kutokana na thamani ambayo fomu yako inapokea.

## Ufikivu

Kitufe cha kuonyesha kinasema kitakachofanya. Weka `autocomplete` sahihi ili wasimamizi wa nenosiri wafanye kazi: `current-password` kuingia, `new-password` kuchagua jipya.

## Mifano

### Nguvu kutoka kwa seva

Seva inapima nenosiri na upau unaonyesha matokeo.

```elixir
defmodule MyAppWeb.PasswordInputStrength do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, form: to_form(%{"password" => ""}, as: "signup"))}
  end

  @impl true
  def handle_event("check", %{"signup" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "signup"))}
  end

  # A stand-in for the host's own judgement.
  defp strength(""), do: 0

  defp strength(password) do
    kinds = Enum.count([~r/\p{Ll}/u, ~r/\p{Lu}/u, ~r/\d/, ~r/[^\p{L}\d]/u], &(password =~ &1))

    cond do
      String.length(password) < 8 -> 1
      kinds < 2 -> 2
      String.length(password) < 12 or kinds < 3 -> 3
      true -> 4
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form for={@form} id={"#{@id}-form"} phx-change="check" phx-target={@myself}>
        <.field
          :let={c}
          field={@form[:password]}
          label="New password"
          description="At least 8 characters."
        >
          <.password_input
            {c}
            autocomplete="new-password"
            strength={strength(to_string(@form[:password].value))}
          />
        </.field>
      </.form>
      <span class="sr-only" id={"#{@id}-tick"}>{@tick}</span>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"
	"unicode"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPasswordInputStrength() Example { return &passwordInputStrength{} }

type passwordInputStrength struct {
	password string
	count    int
}

func (p *passwordInputStrength) tick(n int) { p.count = n }

func (p *passwordInputStrength) handle(e *Event) {
	if e.Name == "check" {
		p.password = e.get("signup[password]")
	}
}

templ (p *passwordInputStrength) view() {
	{{
		field := ui.FieldProps{
			ID:          "signup_password",
			Name:        "signup[password]",
			Value:       p.password,
			Label:       "New password",
			Description: "At least 8 characters.",
		}
		level := passwordInputJudge(p.password)
	}}
	<div id="example" class="w-full max-w-sm">
		<form id="example-form" { moja.On("change", moja.Post("check"))... }>
			@ui.Field(field) {
				@ui.PasswordInput(ui.PasswordInputProps{
					Control:  field.Control(),
					Strength: new(level),
					Attrs:    templ.Attributes{"autocomplete": "new-password"},
				})
			}
		</form>
		<span class="sr-only" id="example-tick">{ strconv.Itoa(p.count) }</span>
	</div>
}

func passwordInputCheckKinds(s string) (lower, upper, digit, other bool) {
	for _, r := range s {
		switch {
		case unicode.IsLower(r):
			lower = true
		case unicode.IsUpper(r):
			upper = true
		case r >= '0' && r <= '9':
			digit = true
		case !unicode.IsLetter(r):
			other = true
		}
	}
	return
}

func passwordInputJudge(password string) int {
	if password == "" {
		return 0
	}
	lower, upper, digit, other := passwordInputCheckKinds(password)
	kinds := 0
	for _, b := range []bool{lower, upper, digit, other} {
		if b {
			kinds++
		}
	}
	n := utf8.RuneCountInString(password)
	switch {
	case n < 8:
		return 1
	case kinds < 2:
		return 2
	case n < 12 || kinds < 3:
		return 3
	default:
		return 4
	}
}
```

### Ndani ya fomu

Ndani ya fomu yenye ukaguzi wa seva.

```elixir
defmodule MyAppWeb.PasswordInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, saved: false, form: empty())}

  @impl true
  def handle_event("validate", %{"account" => params}, socket) do
    {:noreply, assign(socket, saved: false, form: changed_form(params))}
  end

  def handle_event("save", %{"account" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] -> {:noreply, assign(socket, saved: true, form: empty())}
      _ -> {:noreply, assign(socket, saved: false, form: changed_form(params))}
    end
  end

  defp empty, do: to_form(%{"password" => ""}, as: "account")
  defp changed_form(params), do: to_form(params, as: "account", errors: errors(params))

  defp errors(%{"password" => password}) do
    if String.length(password) < 8,
      do: [password: {"should be at least %{count} character(s)", [count: 8]}],
      else: []
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.field :let={c} field={@form[:password]} label="New password">
          <.password_input {c} autocomplete="new-password" />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Password changed.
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
	"fmt"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPasswordInputForm() Example { return &passwordInputForm{} }

type passwordInputForm struct {
	password string
	used     bool
	saved    bool
}

func (p *passwordInputForm) handle(e *Event) {
	p.password = e.get("account[password]")
	switch e.Name {
	case "validate":
		p.saved = false
		p.used = moja.Used(e.Form, "account[password]")
	case "save":
		if utf8.RuneCountInString(p.password) < 8 {
			p.saved = false
			p.used = true
		} else {
			p.saved = true
			p.password = ""
			p.used = false
		}
	}
}

templ (p *passwordInputForm) view() {
	{{
		field := ui.FieldProps{
			ID:    "account_password",
			Name:  "account[password]",
			Value: p.password,
			Label: "New password",
		}
	}}
	if p.used && utf8.RuneCountInString(p.password) < 8 {
		{{ field.Errors = []string{fmt.Sprintf("should be at least %v character(s)", 8)} }}
	}
	<div id="example" class="w-full max-w-sm">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-4"
		>
			@ui.Field(field) {
				@ui.PasswordInput(ui.PasswordInputProps{
					Control: field.Control(),
					Attrs:   templ.Attributes{"autocomplete": "new-password"},
				})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Save
			}
			if p.saved {
				<p id="example-saved" role="status" class="text-sm font-medium">
					Password changed.
				</p>
			}
		</form>
	</div>
}
```

### Imezimwa

Sehemu isiyoweza kutumika.

```elixir
defmodule MyAppWeb.PasswordInputDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-password"}>Password</.label>
      <.password_input id={"#{@id}-password"} name="password" value="acacia" disabled />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ passwordInputDisabled() {
	<div id="example" class="grid w-full max-w-sm gap-2">
		@ui.Label(ui.LabelProps{For: "example-password"}) {
			Password
		}
		@ui.PasswordInput(ui.PasswordInputProps{
			Control: ui.Control{ID: "example-password", Name: "password", Value: "acacia", Disabled: true},
		})
	</div>
}
```

### Masharti

Seva inasema yapi yametimizwa, na tiki inachorwa kwa kila moja.

```elixir
defmodule MyAppWeb.PasswordInputRequirements do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket) do
    {:ok, assign(socket, :form, to_form(%{"password" => ""}, as: "join"))}
  end

  @impl true
  def handle_event("check", %{"join" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "join"))}
  end

  # A stand-in for the host's own rules.
  defp requirements(form) do
    password = to_string(form[:password].value)

    [
      %{
        text: "At least 8 characters",
        met: String.length(password) >= 8
      },
      %{text: "A small letter", met: password =~ ~r/\p{Ll}/u},
      %{text: "A capital letter", met: password =~ ~r/\p{Lu}/u},
      %{text: "A number", met: password =~ ~r/\d/}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form for={@form} id={"#{@id}-form"} phx-change="check" phx-target={@myself}>
        <.field :let={c} field={@form[:password]} label="New password">
          <.password_input
            {c}
            autocomplete="new-password"
            meter="line"
            strength={Enum.count(requirements(@form), & &1.met)}
            requirements={requirements(@form)}
          />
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
	"context"
	"unicode"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPasswordInputRequirements() Example { return &passwordInputRequirements{} }

type passwordInputRequirements struct {
	password string
}

func (p *passwordInputRequirements) handle(e *Event) {
	if e.Name == "check" {
		p.password = e.get("join[password]")
	}
}

templ (p *passwordInputRequirements) view() {
	{{
		field := ui.FieldProps{
			ID:    "join_password",
			Name:  "join[password]",
			Value: p.password,
			Label: "New password",
		}
		reqs, met := passwordInputReqs(ctx, p.password)
	}}
	<div id="example" class="w-full max-w-sm">
		<form id="example-form" { moja.On("change", moja.Post("check"))... }>
			@ui.Field(field) {
				@ui.PasswordInput(ui.PasswordInputProps{
					Control:      field.Control(),
					Meter:        "line",
					Strength:     new(met),
					Requirements: reqs,
					Attrs:        templ.Attributes{"autocomplete": "new-password"},
				})
			}
		</form>
	</div>
}

func passwordInputCheckKinds(s string) (lower, upper, digit, other bool) {
	for _, r := range s {
		switch {
		case unicode.IsLower(r):
			lower = true
		case unicode.IsUpper(r):
			upper = true
		case r >= '0' && r <= '9':
			digit = true
		case !unicode.IsLetter(r):
			other = true
		}
	}
	return
}

func passwordInputReqs(ctx context.Context, password string) ([]ui.PasswordRequirement, int) {
	lower, upper, digit, _ := passwordInputCheckKinds(password)
	reqs := []ui.PasswordRequirement{
		{Text: "At least 8 characters", Met: utf8.RuneCountInString(password) >= 8},
		{Text: "A small letter", Met: lower},
		{Text: "A capital letter", Met: upper},
		{Text: "A number", Met: digit},
	}
	met := 0
	for _, r := range reqs {
		if r.Met {
			met++
		}
	}
	return reqs, met
}
```

## Kuhusu

HTML pamoja na hook yetu (`.PasswordInput`) iliyo ndani ya faili ya kijenzi, bila UI SDK. Hakuna mtindo wa APG kwa hiki. Umbo ni la `input`: `h-9`, `rounded-md`, mpaka wa 1 px. `size="sm"` inatoa `h-8`.

```heex
<.field :let={c} field={@form[:password]} label="Nenosiri">
  <.password_input {c} autocomplete="new-password" strength={@strength} />
</.field>
```

`autocomplete` ni `current-password` usipotoa nyingine.

`variant` ni mwonekano wa umbo: `outline` (mpaka, wa kawaida), `filled` (usuli wa kijivu) au `underline` (mstari mmoja chini). `size` ni `sm`, `default` au `lg`. Majina ni yale yale kwenye `input`, `textarea`, `native_select`, `number_input`, `password_input` na `phone_input`, kwa hiyo sehemu za fomu moja zinaweza kufanana.

### Kuonyesha nenosiri

Kitufe cha mwisho hubadilisha sehemu kati ya kuficha na kuonyesha. Ni kitufe cha kuwasha na kuzima kiitwacho "Onyesha nenosiri", kikibaki kimebonyezwa nenosiri linapoonekana. Sehemu hufichwa tena fomu inapotumwa.

### Nguvu

Seva huhukumu nenosiri na kupitisha `strength`: `0` (hakuna cha kusema), `1` dhaifu, `2` wastani, `3` nzuri au `4` imara. `nil`, ambayo ni chaguo-msingi, haichori mstari. Kiwango huandikwa kwa maneno kando ya mstari, husomwa kinapobadilika na ni sehemu ya maelezo ya sehemu ya kuandika.

`meter` inachora kiwango kama `bars` nne au kama `line` moja inayokua hatua kwa hatua.

### Masharti

`requirements` inaorodhesha kile ambacho nenosiri linapaswa kuwa nacho, na kama kila kimoja kimetimizwa, kama seva ilivyoona: `%{text: "Angalau herufi 8", met: true}`. Lililotimizwa linapata tiki, ambayo inachorwa linapotimizwa. Kila moja linasomwa kama "Limetimizwa" au "Halijatimizwa", na idadi ya yaliyotimizwa inasomwa inapobadilika.

### Caps Lock

Tahadhari huonekana chini ya sehemu inapokuwa na mkazo na Caps Lock imewashwa.

### Seva ndiyo inayomiliki thamani

`value` (au thamani ya uga wa fomu) huandikwa kwenye sehemu kama kwa `input`. Baada ya kiraka nenosiri lililoandikwa hubaki; hubadilishwa tu thamani ya seva inapobadilika.

## Marejeo ya API

### `<.password_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu ya kuandika, ili `<label for>` iipe jina. Kipengele cha hook ni `"#{id}-root"`. |
| `name` | `string` | `—` | jina ambalo nenosiri hutumwa nalo. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | nenosiri ambalo seva inalo. Ukiweka `field`, linatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:password]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `strength` | `nil \| 0 \| 1 \| 2 \| 3 \| 4` | `nil` | kiwango ambacho seva inatoa, `0` hadi `4`. `nil` haichori mstari wa nguvu. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `meter` | `"bars" \| "line"` | `"bars"` | jinsi `strength` inavyochorwa: `bars` (nne) au `line` (mstari mmoja unaokua). |
| `requirements` | `list` | `[]` | kile ambacho nenosiri linapaswa kuwa nacho: `%{text: "…", met: true}` kwa kila kimoja. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` ni `h-9` (px 36), `sm` ni `h-8` na `lg` ni `h-10`. |
| `disabled` | `boolean` | `false` | huzima sehemu na kitufe. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya kisanduku, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `placeholder`, `autocomplete`, `aria-*`, `phx-*`. |

## Marejeo ya API (Go)

### `ui.PasswordInput`

`PasswordInput(p PasswordInputProps)`

PasswordInput is a password field with a show/hide button, Caps Lock notice, and optional strength meter and requirements list.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the id of the input: a Label's For names it. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Strength` | `*int` | Strength is the server's judgement, 0 to 4. Nil draws no strength meter. |
| `Variant` | `string` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `Meter` | `string` | jinsi `strength` inavyochorwa: `bars` (nne) au `line` (mstari mmoja unaokua). |
| `Requirements` | `[]PasswordRequirement` | Requirements lists rules the password must meet. |
| `Size` | `string` | `default` ni `h-9` (px 36), `sm` ni `h-8` na `lg` ni `h-10`. |
| `Class` | `string` | huunganishwa na madarasa ya kisanduku, kwa hiyo yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.PasswordRequirement`

PasswordRequirement is one rule shown under the password field.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Text` | `string` |  |
| `Met` | `bool` |  |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhamia kutoka kwenye sehemu hadi kitufe cha kuonyesha |
| `Enter`, `Space` | Kwenye kitufe, huonyesha au huficha nenosiri |
