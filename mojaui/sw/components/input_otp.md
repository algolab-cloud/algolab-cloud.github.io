# Input OTP

Sehemu ya msimbo wa mara moja: sehemu moja halisi ya kuandika inayochorwa kama mstari wa visanduku, yenye makundi, kubandika msimbo mzima na tukio la kukamilika.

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

## Usakinishaji

```bash
mix moja_ui.add input_otp
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

`input_otp/1` ni sehemu moja halisi ya kuandika inayochorwa kama visanduku tofauti. Ipe `id`, `name` au uga wa fomu, `length`, na `label` kwa visoma skrini.

```heex
<.input_otp id="code" name="code" length={6} groups={[3, 3]} label="Msimbo wa uthibitisho" />
```

## Muundo

`groups` inakuchorea nafasi na vitenganishi. Kuvichora mwenyewe, tumia sehemu zake.

```text
input_otp
├── input_otp_group
│   └── input_otp_slot (index)
└── input_otp_separator
```

## Ufikivu

Visoma skrini vinakutana na uga mmoja wa maandishi, si sita. Kubandika na pendekezo la msimbo la simu vinaujaza kwa hatua moja.

## Mifano

### Na kitenganishi

Gawa msimbo mrefu katika makundi yanayosomeka kwa urahisi.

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

### Tarakimu nne

Msimbo mfupi kama PIN.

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

### Herufi na tarakimu

Mtindo unaokubali herufi na tarakimu.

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

### Mtindo

Mtindo unaamua herufi zipi zinaweza kuandikwa: tarakimu tu, au herufi na tarakimu.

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

### Imezimwa

Uga wa msimbo uliozimwa unaonyesha thamani yake bila kupokea maandishi.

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

### Si sahihi

Msimbo usio sahihi unapata mpaka wa hatari na ujumbe unaoeleza cha kufanya.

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

### Ndani ya fomu

Seva inakagua msimbo na kuonyesha kosa chini ya uga.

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

### Thamani iliyowekwa na seva

Seva inamiliki thamani na inaweza kuijaza au kuifuta.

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

### Visanduku tofauti, imekubaliwa na imekataliwa

Seva inajibu msimbo uliokamilika: tiki ukiwa sahihi, mtikisiko usipokuwa sahihi. Hapa 1234 ni sahihi.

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

### Kulia kwenda kushoto

Misimbo husomwa kushoto kwenda kulia hata kwenye ukurasa wa kulia kwenda kushoto, kwa hiyo uga wenyewe ubaki hivyo.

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

## Kuhusu

HTML pamoja na hook yetu (`.InputOtp`) iliyo ndani ya faili ya kijenzi, bila UI SDK. Inafuata `input-otp` ya shadcn. Haina mtindo wa APG.

`<input>` moja ya asili ndiyo inayobeba thamani, kwa hiyo fomu, ujazaji wa kiotomatiki na teknolojia saidizi huona sehemu ya kawaida ya maandishi yenye jina `name`, `autocomplete="one-time-code"` na kibodi ya namba kwenye simu. Imelala juu ya visanduku bila kuonekana; visanduku vinaonyesha tu kilichomo. Visanduku vimefichwa kwa teknolojia saidizi, ambayo husoma sehemu ya kuandika.

```heex
<.field :let={c} field={@form[:code]} label="Msimbo wa uthibitisho">
  <.input_otp {c} length={6} on_complete="verify" />
</.field>
```

`length` ni idadi ya visanduku (chaguo-msingi `6`). `groups` huvigawanya, na kitenganishi huwekwa kati ya makundi: `groups={[3, 3]}` huchora `000-000`. Jumla ya ukubwa lazima iwe sawa na `length`.

`pattern` ni `"digits"` (kawaida) au `"alphanumeric"`. Kitufe ambacho muundo hauruhusu hupuuzwa, na msimbo uliobandikwa au kujazwa kiotomatiki hutolewa kila kisichoruhusiwa (`"123 456"` huwa `123456`). Kubandika msimbo mzima hujaza visanduku vyote, kaneti ilipokuwa popote.

`on_complete` ni jina la tukio au `%JS{}`, hutumwa pale kuandika, kubandika au kujaza kiotomatiki kwa mtu kunapojaza kisanduku cha mwisho. Hupokea `%{"id" => id, "value" => msimbo}`. Thamani ambayo seva imeweka haitumi tukio hili.

`variant` ni `joined` (safu moja ya visanduku vinavyoshiriki mistari) au `separate` (kisanduku cha peke yake kwa kila herufi). `size` ni `sm`, `default` au `lg`. `mask` inachora nukta kwenye visanduku, kwa PIN inayoandikwa mahali ambapo wengine wanaona skrini; sehemu yenyewe inabaki ya maandishi, kwa hiyo kisoma-skrini bado kinasoma kinachoandikwa.

`success` inasema kwamba msimbo ulikuwa sahihi: visanduku vinapata rangi ya mafanikio, tiki inafuata na "Msimbo umekubaliwa" inasomwa. Weka `false` hadi hapo, ili mahali pa ujumbe pawepo. Ukiweka `animate` kila herufi inapanda kwenye kisanduku chake, na safu inatikisika mara moja seva inapoukataa msimbo.

### Seva ndiyo inayomiliki thamani

`value` (au thamani ya uga wa fomu) hufika kwenye ukurasa kupitia `data-moja-value` na huandikwa kwenye sehemu ya kuandika bila tukio, kwa hiyo hakuna mrudisho. Baada ya kiraka msimbo ambao mtu ameandika hubaki; hubadilishwa tu pale thamani ya seva inapobadilika tangu kiraka cha mwisho. Ndani ya fomu, `phx-change` hupokea msimbo ulioandikwa kama kwa sehemu yoyote ya maandishi.

Sehemu ya kuandika haina maandishi yanayoonekana yenyewe. Ipe jina kwa `<.label for={id}>`, `<.field>` au `label` (`aria-label`). Makosa kutoka kwa `field` huonekana tu baada ya sehemu kutumika, na huipa sehemu `aria-invalid` na kila kisanduku mpaka wa rangi ya hatari.

Kishale bandia hupepesa kupitia Web Animations API, si kwa CSS, kwa hiyo kijenzi hakihitaji sheria ya mtindo; hakipepesi mtu anapoomba mwendo mdogo.

## Marejeo ya API

### `<.input_otp>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu ya kuandika, ili `<label for>` iipe jina. Kipengele cha hook ni `"#{id}-root"`. |
| `name` | `string` | `—` | jina ambalo msimbo hutumwa nalo. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | msimbo ambao seva inao. Ukiweka `field`, unatoka kwenye uga. Ukiwa mrefu kuliko `length` hukatwa. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:code]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `length` | `integer` | `6` | idadi ya visanduku. |
| `groups` | `list` | `nil` | visanduku kwa kila kundi, kama `[3, 3]`. Kitenganishi huchorwa kati ya makundi. Jumla ni `length`. |
| `pattern` | `"digits" \| "alphanumeric"` | `"digits"` | `digits` (kibodi ya namba) au `alphanumeric` (herufi na tarakimu). |
| `variant` | `"joined" \| "separate"` | `"joined"` | `joined` (visanduku vinavyoshiriki mistari) au `separate` (kisanduku kwa kila herufi). |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | visanduku vya px 36 (`default`), px 32 (`sm`) au px 40 (`lg`). |
| `mask` | `boolean` | `false` | inachora nukta badala ya kila herufi. |
| `success` | `boolean` | `nil` | msimbo umekubaliwa: rangi ya mafanikio, tiki na ujumbe. `false` hadi hapo. |
| `animate` | `boolean` | `false` | herufi zinapanda kwenye visanduku vyake, na safu inatikisika msimbo unapokataliwa. |
| `label` | `string` | `nil` | jina linalosomwa na visoma skrini, halionyeshwi. Liache ikiwa `<.label for>` au `<.field>` tayari inaipa jina. |
| `disabled` | `boolean` | `false` | huzima sehemu ya kuandika. |
| `invalid` | `boolean` | `false` | Draws the slots as invalid. With `field`, it follows the field's errors. |
| `on_complete` | `any` | `nil` | jina la tukio au `%JS{}`; hupokea `%{"id" => id, "value" => msimbo}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_complete`. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya kipengele cha msingi. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `aria-*`, `autofocus`, `required`, `phx-*`. |

### `<.input_otp_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | visanduku vya kundi. |

### `<.input_otp_slot>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `index` (Inahitajika) | `integer` | `—` | mahali pake katika msimbo, kuanzia 0. |
| `char` | `string` | `nil` | herufi ambayo seva huchora ndani yake. |
| `variant` | `"joined" \| "separate"` | `"joined"` | `joined` au `separate`. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default`, `sm` au `lg`. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele. |

### `<.input_otp_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele. |

## Marejeo ya API (Go)

### `ui.InputOtp`

`InputOtp(p InputOtpProps)`

InputOtp is a one-time code field drawn as a row of single-character slots.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the id of the input: a Label's For names it. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Length` | `int` | idadi ya visanduku. |
| `Groups` | `[]int` | visanduku kwa kila kundi, kama `[3, 3]`. Kitenganishi huchorwa kati ya makundi. Jumla ni `length`. |
| `Pattern` | `string` | `digits` (kibodi ya namba) au `alphanumeric` (herufi na tarakimu). |
| `Variant` | `string` | `joined` (visanduku vinavyoshiriki mistari) au `separate` (kisanduku kwa kila herufi). |
| `Size` | `string` | visanduku vya px 36 (`default`), px 32 (`sm`) au px 40 (`lg`). |
| `Mask` | `bool` | inachora nukta badala ya kila herufi. |
| `Success` | `*bool` | Success shows the accepted state when true. Pass new(false) before then so the status region is present. |
| `Animate` | `bool` | herufi zinapanda kwenye visanduku vyake, na safu inatikisika msimbo unapokataliwa. |
| `Label` | `string` | jina linalosomwa na visoma skrini, halionyeshwi. Liache ikiwa `<.label for>` au `<.field>` tayari inaipa jina. |
| `OnComplete` | `moja.JS` | OnComplete runs when the person fills the last slot. |
| `Class` | `string` | huunganishwa na madarasa ya kipengele cha msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.InputOtpGroup`

`InputOtpGroup(p PartProps)`

InputOtpGroup is a row of slots.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.InputOtpSlot`

`InputOtpSlot(p InputOtpSlotProps)`

InputOtpSlot is one character box.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Index` | `int` | mahali pake katika msimbo, kuanzia 0. |
| `Char` | `string` | herufi ambayo seva huchora ndani yake. |
| `Variant` | `string` | `joined` au `separate`. |
| `Size` | `string` | `default`, `sm` au `lg`. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.InputOtpSeparator`

`InputOtpSeparator(p PartProps)`

InputOtpSeparator is the dash between two groups.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `ArrowLeft`, `ArrowRight` | Huhamia kisanduku kilichotangulia au kinachofuata (hubadilishana kwa maandishi ya kulia-kwenda-kushoto) |
| `Home`, `End` | Huhamia kisanduku cha kwanza, au cha kwanza kilicho tupu (cha mwisho kikiwa kimejaa) |
| `Backspace` | Hufuta kisanduku kilicho kabla ya kaneti, au kilichochaguliwa, na kurudi nyuma |
| `Delete` | Hufuta kisanduku kilichochaguliwa |
| Tarakimu (herufi au tarakimu kwa `alphanumeric`) | Hujaza kisanduku na kuendelea |
