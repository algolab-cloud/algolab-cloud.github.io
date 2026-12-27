# Sign In Simple

Fomu ya kuingia kwenye safu moja nyembamba, yenye hatua ya pili ya msimbo wa mara moja, makosa na njia nyingine za kuingia.

```elixir
defmodule MyAppWeb.SignInSimpleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSimple

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "basic") end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"basic" => params}, socket) do
    # Keeps what is typed through a patch and a reconnect.
    {:noreply, assign(socket, form: to_form(params, as: "basic"))}
  end

  def handle_event("sign_in", %{"basic" => params}, socket) do
    # An example only: a host checks the email and the password here.
    form = to_form(params, as: "basic")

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
      <.sign_in_simple
        id={"#{@id}-block"}
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
        description="A password shorter than 8 characters is refused."
      />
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
mix moja_ui.add sign_in_simple
```

## Mifano

### Hatua ya pili

```elixir
defmodule MyAppWeb.SignInSimpleCodeStep do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSimple

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "two") end)
     |> assign_new(:step, fn -> "credentials" end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"two" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "two"))}
  end

  def handle_event("sign_in", %{"two" => %{"code" => code} = params}, socket) do
    if code == "123456" do
      {:noreply, assign(socket, form: to_form(params, as: "two"), done: true, error: nil)}
    else
      error = "That code is not right."
      {:noreply, assign(socket, form: to_form(params, as: "two"), done: false, error: error)}
    end
  end

  def handle_event("sign_in", %{"two" => _params}, socket) do
    # The host would check the password here, and send the code.
    {:noreply, assign(socket, step: "code", form: to_form(%{}, as: "two"), error: nil)}
  end

  def handle_event("back", _params, socket) do
    {:noreply,
     assign(socket, step: "credentials", form: to_form(%{}, as: "two"), error: nil, done: false)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_simple
        id={"#{@id}-block"}
        form={@form}
        step={@step}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        on_back="back"
        target={@myself}
        description={
          @step == "credentials" && "The code of this example is 123456."
        }
      />
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host signs the person in.
      </p>
    </div>
    """
  end
end
```

### Njia nyingine za kuingia

```elixir
defmodule MyAppWeb.SignInSimpleProviders do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.SignInSimple

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "other") end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"other" => params}, socket) do
    # Keeps what is typed through a patch and a reconnect.
    {:noreply, assign(socket, form: to_form(params, as: "other"))}
  end

  def handle_event("sign_in", %{"other" => params}, socket) do
    # An example only: a host checks the email and the password here.
    form = to_form(params, as: "other")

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
      <.sign_in_simple
        id={"#{@id}-block"}
        form={@form}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        remember={false}
        forgot_href="#forgot"
      >
        <:logo>
          <span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="check" />
          </span>
        </:logo>
        <:providers>
          <.button variant="outline" class="max-sm:h-10">
            <.icon name="mail" />Email me a sign-in link
          </.button>
        </:providers>
        <:footer>
          No account yet?
          <.link
            href="#sign-up"
            class="rounded-md font-medium text-link underline-offset-4 hover:underline"
          >
            Create one
          </.link>
        </:footer>
      </.sign_in_simple>
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host signs the person in.
      </p>
    </div>
    """
  end
end
```

## Kuhusu

Sehemu tayari: ni HTML tu juu ya `field`, `input`, `checkbox`, `button`, `alert` na `input_otp`. Haimwingizi mtu yeyote. Mfumo wako unapokea matukio ya fomu (au POST yake), unayakagua na kusema kinachofuata.

```heex
<.sign_in_simple
  id="sign-in"
  form={@form}
  step={@step}
  error={@error}
  on_change="keep"
  on_submit="sign_in"
  on_back="start_again"
  forgot_href="/password/forgot"
/>
```

Toa `on_change` pia, na uhifadhi inachotuma katika `form`: bila hivyo, kiraka au muunganisho mpya unaweza kufuta alichoandika mtu.

### Hatua

`step="credentials"` huuliza barua pepe na nenosiri. `step="code"` huuliza msimbo wa mara moja kwenye `input_otp`, katika fomu yake, inayotuma `on_submit` ileile. Mfumo wako unahifadhi kilichotolewa hatua ya kwanza; hatua ya msimbo inatuma `code` peke yake.

### Makosa

`error` ni mstari mmoja kuhusu jaribio zima, unaotangazwa unapotokea. Sema kile tu kinachohitajika. Makosa ya sehemu moja yanatoka kwenye `form`, kama kwa `<.field>`.

### Controller inayoingiza

LiveView haiwezi kuweka kuki ya kikao. Ipe `action` njia inayoweza, kisha weka `trigger_action` pale thamani ni sahihi.

## Marejeo ya API

### `<.sign_in_simple>`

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
| `providers_first` | `boolean` | `false` | inaweka `:providers` juu ya fomu, na "au" kati yao. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama juu ya kichwa. |
| `providers` |  | njia nyingine za kuingia, chini ya fomu, baada ya "au". |
| `footer` |  | mstari wa mwisho, kama kiungo cha kujisajili. |

### `<.auth_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `title` (Inahitajika) | `string` | `—` | kichwa. |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `logo` | `list` | `[]` | slot ya `:logo` ya sehemu tayari. |

### `<.auth_providers>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `first` | `boolean` | `false` | juu ya fomu, na "au" chini yake. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | njia nyingine za kuingia, chini ya mstari wa "au". |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Enter` ndani ya sehemu hutuma fomu, na `input_otp` ina vitufe vyake.
