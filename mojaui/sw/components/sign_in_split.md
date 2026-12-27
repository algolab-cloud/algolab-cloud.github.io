# Sign In Split

Fomu ya kuingia kando ya picha au ujumbe, na safu moja pale nafasi ni finyu.

```elixir
defmodule MyAppWeb.SignInSplitBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "split") end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"split" => params}, socket) do
    # Keeps what is typed through a patch and a reconnect.
    {:noreply, assign(socket, form: to_form(params, as: "split"))}
  end

  def handle_event("sign_in", %{"split" => params}, socket) do
    # An example only: a host checks the email and the password here.
    form = to_form(params, as: "split")

    if String.length(params["password"] || "") < 8 do
      {:noreply,
       assign(socket,
         form: form,
         done: false,
         error: "Wrong email or password."
       )}
    else
      {:noreply, assign(socket, form: form, done: true, error: nil)}
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_split
        id={"#{@id}-block"}
        class="min-h-144"
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
      >
        <:aside>
          <p class="text-2xl font-semibold tracking-tight">
            Invoices, quotes and receipts in one place.
          </p>
          <p class="text-sm text-muted-foreground">
            See what is paid and what is still owed.
          </p>
        </:aside>
      </.sign_in_split>
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host signs the person in.
      </p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sign_in_split
```

## Mifano

### Picha upande wa kwanza

```elixir
defmodule MyAppWeb.SignInSplitPicture do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "picture") end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"picture" => params}, socket) do
    # Keeps what is typed through a patch and a reconnect.
    {:noreply, assign(socket, form: to_form(params, as: "picture"))}
  end

  def handle_event("sign_in", %{"picture" => params}, socket) do
    # An example only: a host checks the email and the password here.
    form = to_form(params, as: "picture")

    if String.length(params["password"] || "") < 8 do
      {:noreply,
       assign(socket,
         form: form,
         done: false,
         error: "Wrong email or password."
       )}
    else
      {:noreply, assign(socket, form: form, done: true, error: nil)}
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_split
        id={"#{@id}-block"}
        class="min-h-144"
        aside_side="start"
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
      >
        <:aside>
          <svg
            viewBox="0 0 400 600"
            preserveAspectRatio="xMidYMid slice"
            aria-hidden="true"
            class="absolute inset-0 size-full"
          >
            <circle cx="290" cy="150" r="60" class="fill-chart-4" />
            <path d="M0 420 L120 260 L230 420 Z" class="fill-chart-2" />
            <path d="M80 440 L250 230 L420 440 Z" class="fill-chart-3" />
            <path d="M0 400 Q100 370 200 410 T400 390 V600 H0 Z" class="fill-chart-1" />
          </svg>
        </:aside>
      </.sign_in_split>
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host signs the person in.
      </p>
    </div>
    """
  end
end
```

### Na hatua ya pili

```elixir
defmodule MyAppWeb.SignInSplitSecondStep do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "step") end)
     |> assign_new(:step, fn -> "credentials" end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"step" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "step"))}
  end

  def handle_event("sign_in", %{"step" => %{"code" => _} = params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "step"), done: true)}
  end

  def handle_event("sign_in", %{"step" => _params}, socket) do
    # The host would check the password here.
    {:noreply, assign(socket, step: "code", form: to_form(%{}, as: "step"))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_split
        id={"#{@id}-block"}
        class="min-h-144"
        form={@form}
        step={@step}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        description={
          @step == "code" && "The code is in your authenticator app."
        }
      >
        <:aside>
          <p class="text-2xl font-semibold tracking-tight">
            Invoices, quotes and receipts in one place.
          </p>
          <p class="text-sm text-muted-foreground">
            See what is paid and what is still owed.
          </p>
        </:aside>
      </.sign_in_split>
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host signs the person in.
      </p>
    </div>
    """
  end
end
```

## Kuhusu

Sehemu tayari. Fomu ni `sign_in_simple`, na sifa zake zote, matukio na hatua ya pili; sehemu hii inaiweka nusu moja na `:aside` nusu nyingine. Haimwingizi mtu yeyote.

```heex
<.sign_in_split id="sign-in" form={@form} on_change="keep" on_submit="sign_in">
  <:aside>
    <img src={@picture} alt="" class="absolute inset-0 size-full object-cover" />
  </:aside>
</.sign_in_split>
```

Inafuata upana wa nafasi iliyopewa, si wa skrini: chini ya 48rem kuna safu moja, na `:aside` inafichwa. Kwa hiyo usiseme huko jambo ambalo mtu lazima alisome. Inajaza urefu wa skrini; `class` inabadilisha hilo.

## Marejeo ya API

### `<.sign_in_split>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `form` (Inahitajika) | `Phoenix.HTML.Form` | `—` | sehemu zake ni `email`, `password`, `remember` na `code`. |
| `step` | `"credentials" \| "code"` | `"credentials"` | `code` ni hatua ya pili. |
| `on_submit` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-submit`. Lazima, isipokuwa umetoa `action`. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-change`. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `action` | `string` | `nil` | ambako kivinjari kinatuma fomu, kwa controller inayoweka kikao. |
| `trigger_action` | `boolean` | `false` | inatuma fomu kwa `action` sasa (`phx-trigger-action`). |
| `error` | `string` | `nil` | kilichoharibika kwa jaribio zima. |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `disabled` | `boolean` | `false` | inazima fomu nzima. |
| `title` | `string` | `nil` | chaguo-msingi ni "Ingia". |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `submit_label` | `string` | `nil` | chaguo-msingi ni "Ingia". |
| `remember` | `boolean` | `true` | inaonyesha "Nikumbuke". |
| `forgot_href` | `string` | `nil` | inaonyesha "Umesahau nenosiri?", ikiunganisha huko. |
| `code_length` | `integer` | `6` | tarakimu za msimbo wa hatua ya pili. |
| `on_back` | `any` | `nil` | inaonyesha "Rudi nyuma" kwenye hatua ya pili na kutuma tukio hili. |
| `aside_side` | `"start" \| "end"` | `"end"` | upande wa `:aside`. `start` ni kushoto kwa maandishi ya kushoto-kwenda-kulia. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `aside` |  | picha au maneno machache kando ya fomu. Hufichwa pale sehemu ni nyembamba kuliko 48rem. |
| `logo` |  | alama juu ya kichwa. |
| `providers` |  | njia nyingine za kuingia, chini ya fomu, baada ya "au". |
| `footer` |  | mstari wa mwisho, kama kiungo cha kujisajili. |

### `<.split_layout>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu. |
| `aside_side` | `"start" \| "end"` | `"end"` | upande wa `:aside`. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | fomu. |
| `aside` |  | nusu ya pili. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Enter` ndani ya sehemu hutuma fomu, na `input_otp` ina vitufe vyake.
