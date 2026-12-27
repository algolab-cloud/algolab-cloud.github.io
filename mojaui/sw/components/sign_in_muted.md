# Sign In Muted

Fomu ya kuingia katika kadi kwenye ukurasa mtulivu, njia nyingine za kuingia zikiwa kwanza.

```elixir
defmodule MyAppWeb.SignInMutedBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInMuted
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, form: to_form(%{}, as: "muted"), error: nil, done: false)}

  @impl true
  # Keeps what is typed through a patch and a reconnect.
  def handle_event("change", %{"muted" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "muted"))}

  def handle_event("sign_in", %{"muted" => params}, socket) do
    # An example only: a host checks the email and the password here.
    wrong? = String.length(params["password"] || "") < 8

    {:noreply,
     assign(socket,
       form: to_form(params, as: "muted"),
       error: if(wrong?, do: "Wrong email or password."),
       done: !wrong?
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_muted
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
        remember={false}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo><:providers>
          <.button variant="outline" class="max-sm:h-10">
            <.icon name="phone" />Continue with your phone
          </.button>
          <.button variant="outline" class="max-sm:h-10">
            <.icon name="mail" />Continue with your email
          </.button>
        </:providers><:footer>
          <span :if={@done} id={"#{@id}-done"} role="status" class="font-medium text-foreground">
            That is where the host signs the person in.
          </span>
          <span :if={!@done}>
            No account yet?
            <.link
              href="#sign-up"
              class="rounded-md font-medium text-link underline-offset-4 hover:underline"
            >
              Create one
            </.link>
          </span>
        </:footer><:note>
          By going on you accept the
          <.link href="#terms">terms of use</.link>.
        </:note>
      </.sign_in_muted>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sign_in_muted
```

## Mifano

### Nenosiri lisilo sahihi

```elixir
defmodule MyAppWeb.SignInMutedError do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInMuted
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, :email, "asha@example.com")}

  @impl true
  # An example only: every password is wrong here.
  def handle_event("sign_in", %{"wrong" => %{"email" => email}}, socket),
    do: {:noreply, assign(socket, :email, email)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_muted
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={to_form(%{"email" => @email}, as: "wrong")}
        on_submit="sign_in"
        target={@myself}
        error="Wrong email or password."
        forgot_href="#forgot"
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_muted>
    </div>
    """
  end
end
```

## Kuhusu

Sehemu tayari. Fomu ni `sign_in_simple`, na sifa zake, matukio na hatua ya pili; sehemu hii inaiweka katika kadi katikati ya ukurasa mtulivu, alama yako juu yake na maandishi madogo chini yake. Haimwingizi mtu yeyote.

`auth_page`, yaani ukurasa wenye alama, kadi na maandishi madogo, ni wa fomu yako mwenyewe pia.

## Marejeo ya API

### `<.sign_in_muted>`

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
| `providers_first` | `boolean` | `true` | inaweka `:providers` juu ya fomu, na "au" kati yao. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama yako na jina, juu ya kadi. |
| `providers` |  | njia nyingine za kuingia. |
| `footer` |  | mstari wa mwisho, kama kiungo cha kujisajili. |
| `note` |  | maandishi madogo chini ya kadi. |

### `<.auth_page>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya ukurasa. |
| `logo` | `list` | `[]` | `:logo` ya sehemu. |
| `note` | `list` | `[]` | `:note` ya sehemu. |
| `size` | `"sm" \| "lg"` | `"sm"` | `lg` inaacha nafasi ya picha. |
| `card_class` | `any` | `nil` | madarasa ya ziada ya kadi. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | fomu. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Enter` ndani ya sehemu hutuma fomu, na `input_otp` ina vitufe vyake.
