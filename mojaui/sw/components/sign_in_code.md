# Sign In Code

Ukurasa wa msimbo wa mara moja, unaosema umetumwa wapi na njia ya kupata mwingine.

```elixir
defmodule MyAppWeb.SignInCodeBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInCode
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(%{wait: seconds}, socket), do: {:ok, wait(socket, seconds)}

  def update(assigns, socket) do
    socket = assign(socket, assigns)

    if socket.assigns[:form],
      do: {:ok, socket},
      else: {:ok, socket |> assign(form: empty(), error: nil, done: false) |> wait(30)}
  end

  @impl true
  def handle_event("change", %{"check" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "check"))}

  def handle_event("check", %{"check" => %{"code" => code}}, socket) do
    # An example only: a host checks the code here. This one takes 123456.
    if code == "123456",
      do: {:noreply, assign(socket, error: nil, done: true)},
      else:
        {:noreply,
         assign(socket,
           form: empty(),
           error: "That code is wrong. Try again."
         )}
  end

  def handle_event("send", _params, socket), do: {:noreply, wait(socket, 30)}

  defp empty, do: to_form(%{"code" => ""}, as: "check")

  # Counts down until another one may be sent.
  defp wait(socket, seconds) do
    if seconds > 0 and seconds != socket.assigns[:seconds] do
      send_update_after(__MODULE__, [id: socket.assigns.id, wait: seconds - 1], 1000)
    end

    assign(socket, seconds: seconds)
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_code
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        groups={[3, 3]}
        destination="+255 ••• ••• 345"
        error={@error}
        on_change="change"
        on_submit="check"
        on_resend="send"
        resend_in={@seconds}
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo><:note>
          <span :if={@done} id={"#{@id}-done"} role="status" class="font-medium text-foreground">
            That is where the host signs the person in.
          </span>
          <span :if={!@done}>In this example the code is 123456.</span>
        </:note>
      </.sign_in_code>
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

func openSignInCodeBasic() Example { return &signInCodeBasic{seconds: 30} }

type signInCodeBasic struct {
	code    string
	errMsg  string
	done    bool
	seconds int
}

func (s *signInCodeBasic) tick(int) {
	if s.seconds > 0 {
		s.seconds--
	}
}

func (s *signInCodeBasic) handle(e *Event) {
	switch e.Name {
	case "change":
		if e.has("check[code]") {
			s.code = e.get("check[code]")
		}
	case "check":
		code := e.get("check[code]")
		if code == "123456" {
			s.errMsg = ""
			s.done = true
		} else {
			s.code = ""
			s.errMsg = "That code is wrong. Try again."
		}
	case "send":
		s.seconds = 30
	}
}

templ (s *signInCodeBasic) view() {
	<div id="example" class="w-full">
		@ui.SignInCode(ui.SignInCodeProps{
			ID:          "example-block",
			Class:       "min-h-160 rounded-xl",
			FormName:    "check",
			Code:        ui.SignInSimpleField{Value: s.code},
			Groups:      []int{3, 3},
			Destination: "+255 ••• ••• 345",
			Error:       s.errMsg,
			OnChange:    moja.Post("change"),
			OnSubmit:    moja.Post("check"),
			OnResend:    moja.Post("send"),
			ResendIn:    s.seconds,
			Logo:        signInCodeLogo(),
			Note:        signInCodeBasicNote(s.done),
		})
	</div>
}

templ signInCodeBasicNote(done bool) {
	if done {
		<span id="example-done" role="status" class="font-medium text-foreground">
			That is where the host signs the person in.
		</span>
	} else {
		<span>In this example the code is 123456.</span>
	}
}

templ signInCodeLogo() {
	<span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
	Your app
}
```

## Usakinishaji

```bash
mix moja_ui.add sign_in_code
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Msimbo usio sahihi

```elixir
defmodule MyAppWeb.SignInCodeError do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInCode

  @impl true
  # An example only: a host checks the code, sends another or goes back.
  def handle_event(_event, _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_code
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={to_form(%{"code" => ""}, as: "wrong")}
        length={4}
        destination="a•••@example.com"
        error="That code is wrong. Try again."
        on_submit="check"
        on_resend="send"
        on_back="back"
        target={@myself}
      >
      </.sign_in_code>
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

func openSignInCodeError() Example { return &signInCodeError{} }

type signInCodeError struct{}

func (s *signInCodeError) handle(*Event) {}

templ (s *signInCodeError) view() {
	<div id="example" class="w-full">
		@ui.SignInCode(ui.SignInCodeProps{
			ID:          "example-block",
			Class:       "min-h-160 rounded-xl",
			FormName:    "wrong",
			Length:      4,
			Destination: "a•••@example.com",
			Error:       "That code is wrong. Try again.",
			OnSubmit:    moja.Post("check"),
			OnResend:    moja.Post("send"),
			OnBack:      moja.Post("back"),
		})
	</div>
}
```

## Kuhusu

Sehemu tayari juu ya `input_otp`. Haitumi wala haikagui msimbo: mfumo wako unapokea `on_submit` yenye sehemu `code`, na `on_resend`.

`destination` inasema msimbo umetumwa wapi. Onyesha sehemu yake tu: mtu anajua iliyobaki. Wakati `resend_in` ni zaidi ya 0, kitufe cha "Tuma msimbo mpya" kinasubiri na kuonyesha sekunde, ambazo mfumo wako unazihesabu.

Msimbo ukikosewa, weka `error` na uondoe `code` kwenye fomu. Ujumbe unatangazwa, na sehemu iko tayari kwa jaribio lingine.

## Marejeo ya API

### `<.sign_in_code>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `form` (Inahitajika) | `Phoenix.HTML.Form` | `—` | sehemu yake ni `code`. |
| `length` | `integer` | `6` | tarakimu za msimbo. |
| `groups` | `list` | `nil` | jinsi tarakimu zinavyokaa pamoja, kama kwenye `input_otp`: `[3, 3]`. Chaguo-msingi ni kundi moja. |
| `destination` | `string` | `nil` | msimbo umetumwa wapi, umefichwa kidogo. |
| `on_submit` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}` la `phx-submit`. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-change`. |
| `on_resend` | `any` | `nil` | inaonyesha "Tuma msimbo mpya" na kutuma tukio hili. |
| `resend_in` | `integer` | `0` | sekunde zilizobaki kabla ya kutuma mpya. |
| `on_back` | `any` | `nil` | inaonyesha "Rudi nyuma" na kutuma tukio hili. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `error` | `string` | `nil` | kilichoharibika, kama "Msimbo si sahihi". |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `disabled` | `boolean` | `false` | inazima fomu nzima. |
| `title` | `string` | `nil` | chaguo-msingi ni "Weka msimbo". |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama yako na jina, juu ya kadi. |
| `note` |  | maandishi madogo chini ya kadi. |

## Marejeo ya API (Go)

### `ui.SignInCode`

`SignInCode(p SignInCodeProps)`

SignInCode renders a verification code page over InputOtp inside AuthPage.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. |
| `FormName` | `string` |  |
| `Code` | `SignInSimpleField` |  |
| `Length` | `int` | tarakimu za msimbo. |
| `Groups` | `[]int` | Groups splits the digits into groups, e.g. []int{3, 3}. Defaults to []int{Length}. |
| `Destination` | `string` | msimbo umetumwa wapi, umefichwa kidogo. |
| `OnSubmit` | `moja.JS` | OnSubmit is required. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `OnResend` | `moja.JS` | inaonyesha "Tuma msimbo mpya" na kutuma tukio hili. |
| `ResendIn` | `int` | sekunde zilizobaki kabla ya kutuma mpya. |
| `OnBack` | `moja.JS` | inaonyesha "Rudi nyuma" na kutuma tukio hili. |
| `Error` | `string` | kilichoharibika, kama "Msimbo si sahihi". |
| `Loading` | `bool` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `Disabled` | `bool` | inazima fomu nzima. |
| `Title` | `string` | chaguo-msingi ni "Weka msimbo". |
| `Logo` | `templ.Component` | alama yako na jina, juu ya kadi. |
| `Note` | `templ.Component` | maandishi madogo chini ya kadi. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SignInSimpleField`

SignInSimpleField holds one field's value, validation errors, and optional id/name overrides.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Name` | `string` |  |
| `Value` | `string` |  |
| `Errors` | `[]string` |  |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Enter` ndani ya sehemu hutuma fomu, na `input_otp` ina vitufe vyake.
