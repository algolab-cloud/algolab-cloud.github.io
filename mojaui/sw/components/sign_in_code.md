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

## Usakinishaji

```bash
mix moja_ui.add sign_in_code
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

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Enter` ndani ya sehemu hutuma fomu, na `input_otp` ina vitufe vyake.
