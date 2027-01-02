# Input OTP

A one-time code field: one real input drawn as a row of slots, with groups, paste of a whole code and a completion event.

```elixir
defmodule MyAppWeb.InputOtpBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputOtp
  import MyAppWeb.Components.UI.Label

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, entered: nil, completions: 0)}

  # on_complete: the last slot was filled by the person.
  @impl true
  def handle_event("complete", %{"value" => value}, socket) do
    {:noreply, assign(socket, entered: value, completions: socket.assigns.completions + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4">
      <div class="grid gap-2">
        <.label for={"#{@id}-code"}>Verification code</.label>
        <.input_otp
          id={"#{@id}-code"}
          name="code"
          length={6}
          on_complete="complete"
          target={@myself}
        />
      </div>
      <p class="text-sm text-muted-foreground">
        Full code:
        <span id={"#{@id}-entered"} class="font-medium text-foreground">{@entered}</span>
        <span id={"#{@id}-completions"} class="sr-only">{@completions}</span>
      </p>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openInputOtpBasic() Example { return &inputOtpBasic{} }

type inputOtpBasic struct {
	entered     string
	completions int
}

func (o *inputOtpBasic) handle(e *Event) {
	if e.Name == "complete" {
		o.entered = e.get("value")
		o.completions++
	}
}

templ (o *inputOtpBasic) view() {
	<div id="example" class="flex flex-col gap-4">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-code"}) {
				Verification code
			}
			@ui.InputOtp(ui.InputOtpProps{
				Control:    ui.Control{ID: "example-code", Name: "code"},
				Length:     6,
				OnComplete: moja.Post("complete"),
			})
		</div>
		<p class="text-sm text-muted-foreground">
			Full code:
			<span id="example-entered" class="font-medium text-foreground">{ o.entered }</span>
			<span id="example-completions" class="sr-only">{ strconv.Itoa(o.completions) }</span>
		</p>
	</div>
}
```

## Installation

```bash
mix moja_ui.add input_otp
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

`input_otp/1` is one real input drawn as separate boxes. Give it an `id`, a `name` or a form field, a `length`, and a `label` for screen readers.

```heex
<.input_otp id="code" name="code" length={6} groups={[3, 3]} label="Verification code" />
```

## Composition

`groups` draws the slots and separators for you. To draw them yourself, use the parts.

```text
input_otp
├── input_otp_group
│   └── input_otp_slot (index)
└── input_otp_separator
```

## Accessibility

Screen readers meet one text field, not six. Paste and the phone's one-time-code suggestion fill it in one step.

## Examples

### With a separator

Split a long code into groups that are easier to read.

```elixir
defmodule MyAppWeb.InputOtpSeparator do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputOtp
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-2">
      <.label for={"#{@id}-code"}>Verification code</.label>
      <.input_otp id={"#{@id}-code"} name="code" length={6} groups={[3, 3]} />
      <p class="text-sm text-muted-foreground">
        Six digits, in two groups of three.
      </p>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputOtpSeparator() {
	<div id="example" class="grid gap-2">
		@ui.Label(ui.LabelProps{For: "example-code"}) {
			Verification code
		}
		@ui.InputOtp(ui.InputOtpProps{
			Control: ui.Control{ID: "example-code", Name: "code"},
			Length:  6,
			Groups:  []int{3, 3},
		})
		<p class="text-sm text-muted-foreground">
			Six digits, in two groups of three.
		</p>
	</div>
}
```

### Four digits

A short code such as a PIN.

```elixir
defmodule MyAppWeb.InputOtpFourDigits do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputOtp

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center">
      <.input_otp
        id={"#{@id}-pin"}
        name="pin"
        length={4}
        label="Four digit PIN"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputOtpFourDigits() {
	<div id="example" class="flex justify-center">
		@ui.InputOtp(ui.InputOtpProps{
			Control: ui.Control{ID: "example-pin", Name: "pin"},
			Length:  4,
			Label:   "Four digit PIN",
		})
	</div>
}
```

### Letters and digits

A pattern that accepts letters and digits.

```elixir
defmodule MyAppWeb.InputOtpAlphanumeric do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputOtp
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-2">
      <.label for={"#{@id}-code"}>Backup code</.label>
      <.input_otp id={"#{@id}-code"} name="backup" length={6} pattern="alphanumeric" />
      <p class="text-sm text-muted-foreground">
        Letters and digits are allowed.
      </p>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputOtpAlphanumeric() {
	<div id="example" class="grid gap-2">
		@ui.Label(ui.LabelProps{For: "example-code"}) {
			Backup code
		}
		@ui.InputOtp(ui.InputOtpProps{
			Control: ui.Control{ID: "example-code", Name: "backup"},
			Length:  6,
			Pattern: "alphanumeric",
		})
		<p class="text-sm text-muted-foreground">
			Letters and digits are allowed.
		</p>
	</div>
}
```

### Pattern

The pattern decides which characters can be typed: digits only, or letters and digits.

```elixir
defmodule MyAppWeb.InputOtpPattern do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputOtp

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-center gap-6">
      <div class="grid justify-items-center gap-2">
        <p class="text-sm font-medium">Digits only</p>
        <.input_otp
          id={"#{@id}-digits"}
          name="digits"
          length={4}
          pattern="digits"
          label="Digits only"
        />
      </div>
      <div class="grid justify-items-center gap-2">
        <p class="text-sm font-medium">Letters and digits</p>
        <.input_otp
          id={"#{@id}-mixed"}
          name="mixed"
          length={4}
          pattern="alphanumeric"
          label="Letters and digits"
        />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputOtpPattern() {
	<div id="example" class="flex flex-col items-center gap-6">
		<div class="grid justify-items-center gap-2">
			<p class="text-sm font-medium">Digits only</p>
			@ui.InputOtp(ui.InputOtpProps{
				Control: ui.Control{ID: "example-digits", Name: "digits"},
				Length:  4,
				Pattern: "digits",
				Label:   "Digits only",
			})
		</div>
		<div class="grid justify-items-center gap-2">
			<p class="text-sm font-medium">Letters and digits</p>
			@ui.InputOtp(ui.InputOtpProps{
				Control: ui.Control{ID: "example-mixed", Name: "mixed"},
				Length:  4,
				Pattern: "alphanumeric",
				Label:   "Letters and digits",
			})
		</div>
	</div>
}
```

### Disabled

A disabled code field shows its value and takes no input.

```elixir
defmodule MyAppWeb.InputOtpDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputOtp

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center">
      <.input_otp
        id={"#{@id}-code"}
        name="code"
        value="4821"
        length={6}
        disabled
        label="Code already used"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputOtpDisabled() {
	<div id="example" class="flex justify-center">
		@ui.InputOtp(ui.InputOtpProps{
			Control: ui.Control{ID: "example-code", Name: "code", Value: "4821", Disabled: true},
			Length:  6,
			Label:   "Code already used",
		})
	</div>
}
```

### Invalid

A wrong code gets the danger border and a message that says what to do.

```elixir
defmodule MyAppWeb.InputOtpInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputOtp

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-center gap-2">
      <.input_otp
        id={"#{@id}-code"}
        name="code"
        value="000000"
        length={6}
        groups={[3, 3]}
        invalid
        label="Verification code"
        aria-describedby={"#{@id}-error"}
      />
      <p id={"#{@id}-error"} class="text-sm text-destructive">
        That code is not right. Ask for a new one.
      </p>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputOtpInvalid() {
	<div id="example" class="flex flex-col items-center gap-2">
		@ui.InputOtp(ui.InputOtpProps{
			Control: ui.Control{
				ID:          "example-code",
				Name:        "code",
				Value:       "000000",
				Invalid:     true,
				DescribedBy: "example-error",
			},
			Length: 6,
			Groups: []int{3, 3},
			Label:  "Verification code",
		})
		<p id="example-error" class="text-sm text-destructive">
			That code is not right. Ask for a new one.
		</p>
	</div>
}
```

### In a form

The server validates the code and shows the error under the field.

```elixir
defmodule MyAppWeb.InputOtpForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.InputOtp

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "verify") end)
     |> assign_new(:verified, fn -> false end)}
  end

  @impl true
  def handle_event("validate", %{"verify" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "verify", errors: errors(params)))}
  end

  def handle_event("save", %{"verify" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, verified: true, form: to_form(params, as: "verify"))}

      errors ->
        {:noreply,
         assign(socket, verified: false, form: to_form(params, as: "verify", errors: errors))}
    end
  end

  defp errors(%{"code" => code}) when byte_size(code) >= 6, do: []
  defp errors(%{"code" => ""}), do: [code: {"can't be blank", []}]

  defp errors(_params),
    do: [
      code:
        {"should be at least %{count} character(s)", [count: 6, validation: :length, kind: :min]}
    ]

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
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:code]}
          label="Verification code"
          description="We sent it to your phone."
        >
          <.input_otp {c} length={6} groups={[3, 3]} />
        </.field>
        <.button type="submit" class="w-fit">Verify</.button>
        <p :if={@verified} id={"#{@id}-verified"} role="status" class="text-sm font-medium">
          Code accepted.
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openInputOtpForm() Example { return &inputOtpForm{} }

type inputOtpForm struct {
	code     string
	used     bool
	verified bool
}

func (o *inputOtpForm) handle(e *Event) {
	o.code = e.get("verify[code]")
	switch e.Name {
	case "validate":
		o.used = moja.Used(e.Form, "verify[code]")
	case "save":
		o.used = true
		o.verified = len(o.code) >= 6
	}
}

templ (o *inputOtpForm) view() {
	{{
		field := ui.FieldProps{
			ID:          "verify_code",
			Name:        "verify[code]",
			Value:       o.code,
			Label:       "Verification code",
			Description: "We sent it to your phone.",
		}
		if o.used {
			if o.code == "" {
				field.Errors = []string{"can't be blank"}
			} else if len(o.code) < 6 {
				field.Errors = []string{fmt.Sprintf("should be at least %v character(s)", 6)}
			}
		}
	}}
	<div id="example" class="w-full max-w-sm">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-6"
		>
			@ui.Field(field) {
				@ui.InputOtp(ui.InputOtpProps{
					Control: field.Control(),
					Length:  6,
					Groups:  []int{3, 3},
				})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Verify
			}
			if o.verified {
				<p id="example-verified" role="status" class="text-sm font-medium">
					Code accepted.
				</p>
			}
		</form>
	</div>
}
```

### Value set by the server

The server owns the value and can fill or clear it.

```elixir
defmodule MyAppWeb.InputOtpServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.InputOtp
  import MyAppWeb.Components.UI.Label

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, completions: 0)}

  @impl true
  def handle_event("set", %{"code" => code}, socket) do
    {:noreply, assign(socket, :value, if(code == "", do: nil, else: code))}
  end

  # on_complete: only the person's typing sends it, never a value set here.
  def handle_event("complete", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, completions: socket.assigns.completions + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4">
      <div class="grid gap-2">
        <.label for={"#{@id}-code"}>Verification code</.label>
        <.input_otp
          id={"#{@id}-code"}
          name="code"
          value={@value}
          on_complete="complete"
          target={@myself}
        />
      </div>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-code="123456"
          phx-target={@myself}
        >
          Fill with 123456
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-code=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-completions"} class="sr-only">{@completions}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openInputOtpServerValue() Example { return &inputOtpServerValue{} }

type inputOtpServerValue struct {
	value              string
	completions, count int
}

func (o *inputOtpServerValue) tick(n int) { o.count = n }

func (o *inputOtpServerValue) handle(e *Event) {
	switch e.Name {
	case "set":
		o.value = e.get("code")
	case "complete":
		o.value = e.get("value")
		o.completions++
	}
}

templ (o *inputOtpServerValue) view() {
	<div id="example" class="flex flex-col gap-4">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-code"}) {
				Verification code
			}
			@ui.InputOtp(ui.InputOtpProps{
				Control:    ui.Control{ID: "example-code", Name: "code", Value: o.value},
				OnComplete: moja.Post("complete"),
			})
		</div>
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-set",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-code": "123456"}),
			}) {
				Fill with 123456
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-clear",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-code": ""}),
			}) {
				Clear
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="example-value" class="font-medium text-foreground">{ o.value }</span>
			<span id="example-completions" class="sr-only">{ strconv.Itoa(o.completions) }</span>
			<span id="example-tick" class="sr-only">{ strconv.Itoa(o.count) }</span>
		</p>
	</div>
}
```

### Separate boxes, accepted and refused

The server answers a full code: a tick when it is right, a shake when it is not. Here 1234 is right.

```elixir
defmodule MyAppWeb.InputOtpStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputOtp
  import MyAppWeb.Components.UI.Label

  @impl true
  def update(assigns, socket) do
    {:ok, socket |> assign(assigns) |> assign_new(:result, fn -> nil end)}
  end

  @impl true
  def handle_event("check", %{"value" => "1234"}, socket),
    do: {:noreply, assign(socket, :result, :accepted)}

  def handle_event("check", _params, socket),
    do: {:noreply, assign(socket, :result, :refused)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-code"}>Verification code</.label>
        <.input_otp
          id={"#{@id}-code"}
          name="code"
          length={4}
          variant="separate"
          size="lg"
          animate
          invalid={@result == :refused}
          success={@result == :accepted}
          on_complete="check"
          target={@myself}
        />
        <p
          id={"#{@id}-result"}
          role="alert"
          class="text-sm text-destructive empty:hidden"
          phx-no-format
        >{if @result == :refused, do: "That code is not right."}</p>
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-pin"}>PIN</.label>
        <.input_otp id={"#{@id}-pin"} name="pin" length={4} size="sm" value="12" mask />
      </div>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openInputOtpStates() Example { return &inputOtpStates{} }

type inputOtpStates struct {
	result string
}

func (o *inputOtpStates) handle(e *Event) {
	if e.Name == "check" {
		if e.get("value") == "1234" {
			o.result = "accepted"
		} else {
			o.result = "refused"
		}
	}
}

templ (o *inputOtpStates) view() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-code"}) {
				Verification code
			}
			@ui.InputOtp(ui.InputOtpProps{
				Control:    ui.Control{ID: "example-code", Name: "code", Invalid: o.result == "refused"},
				Length:     4,
				Variant:    "separate",
				Size:       "lg",
				Animate:    true,
				Success:    new(o.result == "accepted"),
				OnComplete: moja.Post("check"),
			})
			<p id="example-result" role="alert" class="text-sm text-destructive empty:hidden">
				if o.result == "refused" {
					That code is not right.
				}
			</p>
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-pin"}) {
				PIN
			}
			@ui.InputOtp(ui.InputOtpProps{
				Control: ui.Control{ID: "example-pin", Name: "pin", Value: "12"},
				Length:  4,
				Size:    "sm",
				Mask:    true,
			})
		</div>
	</div>
}
```

### Right to left

Codes are read left to right even on a right-to-left page, so keep the field itself in that direction.

```elixir
defmodule MyAppWeb.InputOtpRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputOtp

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex flex-col items-center gap-2">
      <p class="text-sm">{"رمز التحقق"}</p>
      <div dir="ltr">
        <.input_otp
          id={"#{@id}-code"}
          name="code_ar"
          length={6}
          groups={[3, 3]}
          label="رمز التحقق"
        />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputOtpRtl() {
	<div id="example" dir="rtl" lang="ar" class="flex flex-col items-center gap-2">
		<p class="text-sm">رمز التحقق</p>
		<div dir="ltr">
			@ui.InputOtp(ui.InputOtpProps{
				Control: ui.Control{ID: "example-code", Name: "code_ar"},
				Length:  6,
				Groups:  []int{3, 3},
				Label:   "رمز التحقق",
			})
		</div>
	</div>
}
```

## About

Markup plus a colocated hook (`.InputOtp`), no UI SDK. It follows shadcn's
`input-otp`. There is no APG pattern for it.

One native `<input>` carries the value, so the form, autofill and assistive
technology all see an ordinary text field named by `name`, with
`autocomplete="one-time-code"` and a numeric keypad on phones. It lies over
the slots and is invisible; the slots only show what it holds. The slots are
hidden from assistive technology, which reads the input.

    <.field :let={c} field={@form[:code]} label="Verification code">
      <.input_otp {c} length={6} on_complete="verify" />
    </.field>

`length` is the number of slots (default `6`). `groups` splits them, with a
separator between the groups: `groups={[3, 3]}` draws `000-000`. The sizes
must add up to `length`.

`variant` is `joined` (one row of boxes that share their lines) or `separate` (a box of
its own for each character). `size` is `sm`, `default` or `lg`. `mask` draws dots in
the slots, for a PIN typed where others can see the screen; the input itself stays a
text field, so a screen reader still reads what is typed.

`success` says that the code was right: the slots take the success colour, a tick
follows them and "Code accepted" is read out. Pass `false` until then, so the place
for the message is there. With `animate` each character rises into its slot, and the
row shakes once when the server refuses the code.

`pattern` is `"digits"` (the default) or `"alphanumeric"`. A key the pattern
does not allow is ignored, and a pasted or autofilled code is stripped of
what it does not allow (`"123 456"` becomes `123456`). A paste of a full code
fills every slot, wherever the caret was.

`on_complete` is an event name or a `%JS{}`, sent when a person's typing,
paste or autofill fills the last slot. It receives `%{"id" => id, "value" =>
code}`. A value the server sets never sends it.

### The server owns the value

`value` (or the form field's value) reaches the page through
`data-moja-value` and is written to the input without an event, so there is
no echo. After a patch the code the person has typed stays; it is replaced
only when the server's value has changed since the last patch. Inside a form,
`phx-change` receives the typed code as for any text field.

The input has no visible text of its own. Name it with a `<.label for={id}>`,
`<.field>`, or `label` (an `aria-label`). Errors from `field` show only once
the input has been used, and give the input `aria-invalid` and every slot the
destructive border.

The fake caret blinks through the Web Animations API, not a CSS keyframe, so
the component needs no stylesheet rule; it does not blink when the person
asks for reduced motion.

## API Reference

### `<.input_otp>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | The input's id, so a `<label for>` names it. Required unless `field` is given. The hook's element is `"#{id}-root"`. |
| `name` | `string` | `—` | The name the code is sent under. With `field`, it comes from it. |
| `value` | `any` | `—` | The code the server holds. With `field`, it comes from it. Longer than `length` is cut. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:code]`. Gives id, name, value and `aria-invalid`. |
| `length` | `integer` | `6` | The number of slots. |
| `groups` | `list` | `nil` | Slots per group, such as `[3, 3]`. A separator is drawn between groups. Adds up to `length`. |
| `pattern` | `"digits" \| "alphanumeric"` | `"digits"` | `digits` (a numeric keypad) or `alphanumeric` (letters and digits). |
| `variant` | `"joined" \| "separate"` | `"joined"` | Boxes that share their lines, or a box for each character. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | Slots of 36 px, 32 px or 40 px. |
| `mask` | `boolean` | `false` | Draws a dot in place of each character. |
| `success` | `boolean` | `nil` | The code was accepted: success colour, a tick and a message. `false` until then. |
| `animate` | `boolean` | `false` | Characters rise into their slots, and the row shakes when the code is refused. |
| `label` | `string` | `nil` | The accessible name, read by screen readers and not shown. Leave it out when a `<.label for>` or `<.field>` already names the input. |
| `disabled` | `boolean` | `false` |  |
| `invalid` | `boolean` | `false` | Draws the slots as invalid. With `field`, it follows the field's errors. |
| `on_complete` | `any` | `nil` | An event name or a `%JS{}`; receives `%{"id" => id, "value" => code}`. |
| `target` | `any` | `nil` | `phx-target` for `on_complete`. |
| `class` | `any` | `nil` | Merged into the classes of the root element. |
| `rest` | `global` | `—` | Spread on the `input`: `aria-*`, `autofocus`, `required`, `phx-*`. |

### `<.input_otp_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.input_otp_slot>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `index` (Required) | `integer` | `—` | Its place in the code, from 0. |
| `char` | `string` | `nil` | The character the server renders in it. |
| `variant` | `"joined" \| "separate"` | `"joined"` |  |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.input_otp_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.InputOtp`

`InputOtp(p InputOtpProps)`

InputOtp is a one-time code field drawn as a row of single-character slots.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the id of the input: a Label's For names it. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Length` | `int` | Length is the number of slots, 6 when 0. |
| `Groups` | `[]int` | Groups splits the slots with separators, such as []int{3, 3}. Must sum to Length. |
| `Pattern` | `string` | digits (default) or alphanumeric. |
| `Variant` | `string` | joined (default) or separate. |
| `Size` | `string` | default, sm or lg. |
| `Mask` | `bool` | Mask draws a dot in place of each character. |
| `Success` | `*bool` | Success shows the accepted state when true. Pass new(false) before then so the status region is present. |
| `Animate` | `bool` | Animate lets characters rise into slots and shakes the row on invalid. |
| `Label` | `string` | Label is the accessible name when no Label or Field names the input. |
| `OnComplete` | `moja.JS` | OnComplete runs when the person fills the last slot. |
| `Class` | `string` | Class goes to the root, Attrs to the input. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.InputOtpGroup`

`InputOtpGroup(p PartProps)`

InputOtpGroup is a row of slots.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.InputOtpSlot`

`InputOtpSlot(p InputOtpSlotProps)`

InputOtpSlot is one character box.

| Field | Type | Description |
| --- | --- | --- |
| `Index` | `int` | Its place in the code, from 0. |
| `Char` | `string` | The character the server renders in it. |
| `Variant` | `string` |  |
| `Size` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.InputOtpSeparator`

`InputOtpSeparator(p PartProps)`

InputOtpSeparator is the dash between two groups.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `ArrowLeft`, `ArrowRight` | Moves to the previous or next slot (swapped in right-to-left text) |
| `Home`, `End` | Moves to the first slot, or to the first empty slot (the last when full) |
| `Backspace` | Clears the slot before the caret, or the selected one, and moves back |
| `Delete` | Clears the selected slot |
| A digit (a letter or digit with `alphanumeric`) | Fills the slot and moves on |
