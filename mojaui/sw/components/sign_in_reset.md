# Sign In Reset

Nenosiri lililosahaulika mwanzo hadi mwisho: omba kiungo, chagua nenosiri jipya, tayari.

```elixir
defmodule MyAppWeb.SignInResetBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInReset
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "reset") end)
     |> assign_new(:step, fn -> "ask" end)}
  end

  @impl true
  def handle_event("change", %{"reset" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params))}

  # An example only: a host sends the link, and saves the new password.
  def handle_event("next", %{"reset" => params}, %{assigns: %{step: "ask"}} = socket),
    do: {:noreply, assign(socket, form: form_of(params), step: "sent")}

  def handle_event("next", %{"reset" => params}, socket) do
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, step: if(form.errors == [], do: "done", else: "new"))}
  end

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, step: "sent")}
  def handle_event("restart", _params, socket), do: {:noreply, assign(socket, step: "ask")}

  defp form_of(params), do: to_form(params, as: "reset", errors: errors(params))

  defp errors(%{"password" => password} = params) do
    cond do
      String.length(password) < 12 ->
        [password: {"should be at least %{count} character(s)", [count: 12]}]

      password != params["password_confirmation"] ->
        [password_confirmation: {"The two are not the same.", []}]

      true ->
        []
    end
  end

  defp errors(_params), do: []

  # 0 to 4. A host may ask a library that knows the common passwords.
  defp strength(password) do
    Enum.count(
      [
        String.length(password) >= 12,
        String.length(password) >= 16,
        password =~ ~r/[^a-z]/,
        password =~ ~r/[A-Z]/ and password =~ ~r/[0-9]/
      ],
      & &1
    )
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_reset
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        step={@step}
        strength={strength(@form[:password].value || "")}
        password_hint="At least 12 characters."
        on_change="change"
        on_submit="next"
        on_resend="again"
        on_restart="restart"
        sign_in_href="#sign-in"
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_reset>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sign_in_reset
```

## Mifano

### Nenosiri jipya

```elixir
defmodule MyAppWeb.SignInResetNewPassword do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInReset
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "chosen") end)
     |> assign_new(:step, fn -> "new" end)}
  end

  @impl true
  def handle_event("change", %{"chosen" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params))}

  # An example only: a host sends the link, and saves the new password.
  def handle_event("next", %{"chosen" => params}, %{assigns: %{step: "ask"}} = socket),
    do: {:noreply, assign(socket, form: form_of(params), step: "sent")}

  def handle_event("next", %{"chosen" => params}, socket) do
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, step: if(form.errors == [], do: "done", else: "new"))}
  end

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, step: "sent")}
  def handle_event("restart", _params, socket), do: {:noreply, assign(socket, step: "ask")}

  defp form_of(params), do: to_form(params, as: "chosen", errors: errors(params))

  defp errors(%{"password" => password} = params) do
    cond do
      String.length(password) < 12 ->
        [password: {"should be at least %{count} character(s)", [count: 12]}]

      password != params["password_confirmation"] ->
        [password_confirmation: {"The two are not the same.", []}]

      true ->
        []
    end
  end

  defp errors(_params), do: []

  # 0 to 4. A host may ask a library that knows the common passwords.
  defp strength(password) do
    Enum.count(
      [
        String.length(password) >= 12,
        String.length(password) >= 16,
        password =~ ~r/[^a-z]/,
        password =~ ~r/[A-Z]/ and password =~ ~r/[0-9]/
      ],
      & &1
    )
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_reset
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        step={@step}
        strength={strength(@form[:password].value || "")}
        password_hint="At least 12 characters."
        on_change="change"
        on_submit="next"
        on_resend="again"
        on_restart="restart"
        sign_in_href="#sign-in"
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_reset>
    </div>
    """
  end
end
```

### Kiungo kisichofanya kazi tena

```elixir
defmodule MyAppWeb.SignInResetExpired do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInReset
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "expired") end)
     |> assign_new(:step, fn -> "expired" end)}
  end

  @impl true
  def handle_event("change", %{"expired" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params))}

  # An example only: a host sends the link, and saves the new password.
  def handle_event("next", %{"expired" => params}, %{assigns: %{step: "ask"}} = socket),
    do: {:noreply, assign(socket, form: form_of(params), step: "sent")}

  def handle_event("next", %{"expired" => params}, socket) do
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, step: if(form.errors == [], do: "done", else: "new"))}
  end

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, step: "sent")}
  def handle_event("restart", _params, socket), do: {:noreply, assign(socket, step: "ask")}

  defp form_of(params), do: to_form(params, as: "expired", errors: errors(params))

  defp errors(%{"password" => password} = params) do
    cond do
      String.length(password) < 12 ->
        [password: {"should be at least %{count} character(s)", [count: 12]}]

      password != params["password_confirmation"] ->
        [password_confirmation: {"The two are not the same.", []}]

      true ->
        []
    end
  end

  defp errors(_params), do: []

  # 0 to 4. A host may ask a library that knows the common passwords.
  defp strength(password) do
    Enum.count(
      [
        String.length(password) >= 12,
        String.length(password) >= 16,
        password =~ ~r/[^a-z]/,
        password =~ ~r/[A-Z]/ and password =~ ~r/[0-9]/
      ],
      & &1
    )
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_reset
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        step={@step}
        strength={strength(@form[:password].value || "")}
        password_hint="At least 12 characters."
        on_change="change"
        on_submit="next"
        on_resend="again"
        on_restart="restart"
        sign_in_href="#sign-in"
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_reset>
    </div>
    """
  end
end
```

## Kuhusu

Sehemu tayari. Haibadilishi nenosiri lolote: mfumo wako unatuma kiungo, unakikagua na kuhifadhi. `step` inasema ni ukurasa upi kati ya mitano unaoonekana.

| Hatua | Inachoonyesha |
|---|---|
| `ask` | Fomu yenye sehemu `email` |
| `sent` | Kiungo kimetumwa wapi, na njia ya kukituma tena |
| `new` | Fomu yenye `password` na `password_confirmation` |
| `done` | Kwamba nenosiri limebadilishwa, na kiungo cha kuingia |
| `expired` | Kwamba kiungo hakifanyi kazi tena, na kitufe cha kuomba kipya |

Kiungo cha kwenye barua pepe kinafungua ukurasa wako na `step="new"`, au `expired`. `strength`, kutoka 0 hadi 4, inatoka kwenye mfumo wako kama kwenye `password_input`.

Sema vilevile iwe anwani ina akaunti au haina.

## Marejeo ya API

### `<.sign_in_reset>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `form` (Inahitajika) | `Phoenix.HTML.Form` | `—` | sehemu zake ni `email`, `password` na `password_confirmation`. |
| `step` | `"ask" \| "sent" \| "new" \| "done" \| "expired"` | `"ask"` | ni ukurasa upi unaoonekana. |
| `on_submit` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}` la `phx-submit` ya fomu zote mbili. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-change`. |
| `on_resend` | `any` | `nil` | inaonyesha "Tuma tena" na kutuma tukio hili. |
| `resend_in` | `integer` | `0` | sekunde zilizobaki kabla ya kutuma tena. |
| `on_restart` | `any` | `nil` | inarudi `ask`, kutoka `sent` na `expired`. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `sign_in_href` | `string` | `nil` | mahali mtu anapoingia. |
| `strength` | `integer` | `nil` | nguvu ya nenosiri jipya, 0 hadi 4. |
| `password_hint` | `string` | `nil` | sheria za nenosiri, chini ya sehemu yake. |
| `error` | `string` | `nil` | kilichoharibika kwa jaribio zima. |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama yako na jina, juu ya kadi. |
| `note` |  | maandishi madogo chini ya kadi. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Enter` ndani ya sehemu hutuma fomu.
