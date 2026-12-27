# Sign In Email

Fomu ya kuingia inayouliza barua pepe tu, kisha inasema kiungo kiko wapi.

```elixir
defmodule MyAppWeb.SignInEmailBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInEmail
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(%{wait: seconds}, socket), do: {:ok, wait(socket, seconds)}

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "signin") end)
     |> assign_new(:step, fn -> "email" end)
     |> assign_new(:seconds, fn -> 0 end)}
  end

  @impl true
  def handle_event("change", %{"signin" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "signin"))}

  def handle_event("send", %{"signin" => params}, socket) do
    # An example only: a host sends the link here.
    {:noreply, socket |> assign(form: to_form(params, as: "signin"), step: "sent") |> wait(30)}
  end

  def handle_event("send_again", _params, socket), do: {:noreply, wait(socket, 30)}
  def handle_event("back", _params, socket), do: {:noreply, assign(socket, step: "email")}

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
      <.sign_in_email
        id={"#{@id}-block"}
        form={@form}
        step={@step}
        on_change="change"
        on_submit="send"
        on_resend="send_again"
        resend_in={@seconds}
        on_back="back"
        target={@myself}
        description="We send you a link. There is no password to remember."
      >
        <:logo>
          <span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
        </:logo><:providers>
          <.button variant="outline" class="max-sm:h-10">
            <.icon name="phone" />Continue with your phone
          </.button>
        </:providers><:note>
          By going on you accept the
          <.link href="#terms">terms of use</.link>.
        </:note>
      </.sign_in_email>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sign_in_email
```

## Mifano

### Baada ya kiungo kutumwa

```elixir
defmodule MyAppWeb.SignInEmailSent do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInEmail

  @impl true
  # An example only: a host sends the link again, or shows the form.
  def handle_event(_event, _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_email
        id={"#{@id}-block"}
        form={to_form(%{"email" => "asha@example.com"}, as: "sent")}
        step="sent"
        on_submit="send"
        on_resend="send_again"
        on_back="back"
        target={@myself}
      >
      </.sign_in_email>
    </div>
    """
  end
end
```

## Kuhusu

Sehemu tayari ya kuingia bila nenosiri. Haitumi barua pepe wala haimwingizi mtu yeyote: mfumo wako unapokea `on_submit`, unatuma kiungo na kuweka `step="sent"`. Fomu ina sehemu moja, `email`.

### Hatua

`step="email"` inauliza barua pepe. `step="sent"` inataja anwani ambayo kiungo kimetumwa. Hapo `on_resend` inaonyesha "Tuma tena"; wakati `resend_in` ni zaidi ya 0 kitufe kinasubiri na kuonyesha sekunde, ambazo mfumo wako unazihesabu. `on_back` inamruhusu mtu kutoa barua pepe nyingine.

Sema vilevile iwe anwani ina akaunti au haina. Ukurasa unaojibu "hakuna akaunti hiyo" unamwambia yeyote nani anayo.

## Marejeo ya API

### `<.sign_in_email>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `form` (Inahitajika) | `Phoenix.HTML.Form` | `—` | sehemu yake ni `email`. |
| `step` | `"email" \| "sent"` | `"email"` | `sent` inasema kiungo kimetumwa wapi. |
| `on_submit` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}` la `phx-submit`. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-change`. |
| `on_resend` | `any` | `nil` | inaonyesha "Tuma tena" na kutuma tukio hili. |
| `resend_in` | `integer` | `0` | sekunde zilizobaki kabla ya kutuma tena. |
| `on_back` | `any` | `nil` | inaonyesha "Tumia barua pepe nyingine" na kutuma tukio hili. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `error` | `string` | `nil` | kilichoharibika kwa jaribio zima. |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `disabled` | `boolean` | `false` | inazima fomu nzima. |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `title` | `string` | `nil` | chaguo-msingi ni "Ingia". |
| `submit_label` | `string` | `nil` | chaguo-msingi ni "Endelea kwa barua pepe". |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama juu ya kichwa. |
| `providers` |  | njia nyingine za kuingia, chini ya fomu, baada ya "au". |
| `note` |  | maandishi madogo mwishoni. |

### `<.link_sent>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | id ya sehemu. |
| `email` | `string` | `nil` | kiungo kimetumwa wapi. |
| `title` | `string` | `nil` | chaguo-msingi ni "Angalia barua pepe yako". |
| `on_resend` | `any` | `nil` | inaonyesha "Tuma tena" na kutuma tukio hili. |
| `resend_in` | `integer` | `0` | sekunde zilizobaki kabla ya kutuma tena. |
| `on_back` | `any` | `nil` | inaonyesha "Tumia barua pepe nyingine" na kutuma tukio hili. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Enter` ndani ya sehemu hutuma fomu.
