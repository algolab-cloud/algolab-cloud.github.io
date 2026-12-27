# Form

Jinsi fomu za Phoenix, field na vidhibiti vya fomu vinavyofanya kazi pamoja, kwa ukaguzi na tafsiri.

```elixir
defmodule MyAppWeb.FormSignup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.NativeSelect
  import MyAppWeb.Components.UI.RadioGroup

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> initial_form() end)
     |> assign_new(:saved, fn -> nil end)}
  end

  def handle_event("validate", %{"signup" => params}, socket) do
    {:noreply,
     assign(socket,
       form: to_form(params, as: "signup", errors: errors(params)),
       saved: nil
     )}
  end

  def handle_event("save", %{"signup" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, form: initial_form(), saved: params["name"])}

      errors ->
        {:noreply,
         assign(socket, form: to_form(params, as: "signup", errors: errors), saved: nil)}
    end
  end

  defp initial_form, do: to_form(%{"plan" => "free"}, as: "signup")

  defp errors(params) do
    [
      name: blank(params["name"]),
      email: blank(params["email"]) || format(params["email"]),
      password: blank(params["password"]) || short(params["password"]),
      country: blank(params["country"]),
      terms: accepted(params["terms"])
    ]
    |> Enum.flat_map(fn
      {_field, nil} -> []
      {field, error} -> [{field, error}]
    end)
  end

  defp blank(value) when value in [nil, ""], do: {"can't be blank", []}
  defp blank(_value), do: nil

  defp format(value), do: if(value =~ "@", do: nil, else: {"has invalid format", []})

  defp short(value) do
    if String.length(value) >= 8,
      do: nil,
      else:
        {"should be at least %{count} character(s)", [count: 8, validation: :length, kind: :min]}
  end

  defp accepted("true"), do: nil
  defp accepted(_value), do: "You must accept the terms."

  def render(assigns) do
    assigns =
      assign(assigns, :countries, [
        {"Kenya", "ke"},
        {"Tanzania", "tz"},
        {"Uganda", "ug"}
      ])

    ~H"""
    <div id={@id} class="w-full max-w-xl">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field :let={c} field={@form[:name]} label="Name">
          <.input {c} autocomplete="name" />
        </.field>
        <.field
          :let={c}
          field={@form[:email]}
          label="Email"
          description="We use it to send your receipt."
        >
          <.input {c} type="email" autocomplete="email" />
        </.field>
        <.field :let={c} field={@form[:password]} label="Password">
          <.input {c} type="password" autocomplete="new-password" />
        </.field>
        <.field :let={c} field={@form[:country]} label="Country">
          <.native_select
            {c}
            options={@countries}
            prompt="Choose a country"
          />
        </.field>
        <.field
          :let={c}
          field={@form[:plan]}
          label="Plan"
          description="You can change it later."
        >
          <.radio_group {c} aria-labelledby={"#{c.id}-label"}>
            <:item value="free" label="Free" />
            <:item value="pro" label="Pro" />
          </.radio_group>
        </.field>
        <.field
          :let={c}
          field={@form[:terms]}
          orientation="horizontal"
          label="Accept terms and conditions"
          description="You can read them at any time."
        >
          <.checkbox {c} />
        </.field>
        <.button type="submit">
          Create account
        </.button>
        <p :if={@saved} id="signup-saved" role="status" class="text-sm text-muted-foreground">
          {gettext("Account created for %{name}.", name: @saved)}
        </p>
      </.form>
    </div>
    """
  end
end
```

## Matumizi

```heex
<.form for={@form} id="profile" phx-change="validate" phx-submit="save">
  <.field :let={c} field={@form[:name]} label="Jina">
    <.input {c} />
  </.field>
  <.button type="submit">Hifadhi</.button>
</.form>
```

Hakuna kijenzi cha fomu: tumia `Phoenix.Component.form/1` pamoja na `field` na vidhibiti.

## Ufikikaji

Kila kidhibiti kinahitaji lebo, na makosa yanaonekana baada ya kidhibiti kutumika.

## Mifano

### Mipangilio

Mipangilio inayohifadhiwa kwa aina kadhaa za vidhibiti.

```elixir
defmodule MyAppWeb.FormSettings do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Slider
  import MyAppWeb.Components.UI.Switch
  import MyAppWeb.Components.UI.Textarea

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> initial_form() end)
     |> assign_new(:saved, fn -> nil end)}
  end

  def handle_event("validate", %{"settings" => params}, socket) do
    {:noreply,
     assign(socket,
       form: to_form(params, as: "settings", errors: errors(params)),
       saved: nil
     )}
  end

  def handle_event("save", %{"settings" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply,
         assign(socket, form: to_form(params, as: "settings"), saved: params["username"])}

      errors ->
        {:noreply,
         assign(socket, form: to_form(params, as: "settings", errors: errors), saved: nil)}
    end
  end

  defp initial_form, do: to_form(%{"notifications" => "true", "volume" => "40"}, as: "settings")

  defp errors(params) do
    [
      username: blank(params["username"]) || short(params["username"]),
      bio: long(params["bio"])
    ]
    |> Enum.flat_map(fn
      {_field, nil} -> []
      {field, error} -> [{field, error}]
    end)
  end

  defp blank(value) when value in [nil, ""], do: {"can't be blank", []}
  defp blank(_value), do: nil

  defp short(value) do
    if String.length(value) >= 3,
      do: nil,
      else:
        {"should be at least %{count} character(s)", [count: 3, validation: :length, kind: :min]}
  end

  defp long(value) when value in [nil, ""], do: nil

  defp long(value) do
    if String.length(value) <= 160,
      do: nil,
      else: "Keep the bio under 160 characters."
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl">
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
          field={@form[:username]}
          label="Username"
          description="This is your public name. You can change it later."
        >
          <.input_group>
            <.input_group_addon>
              <.input_group_text>@</.input_group_text>
            </.input_group_addon>
            <.input_group_input {c} autocomplete="username" />
          </.input_group>
        </.field>
        <.field
          :let={c}
          field={@form[:bio]}
          label="Bio"
          description="A few words about you."
        >
          <.textarea {c} rows="4" placeholder="Tell us about yourself." />
        </.field>
        <.field
          :let={c}
          field={@form[:notifications]}
          orientation="horizontal"
          label="Notifications"
          description="Get an email when someone signs in."
        >
          <.switch {c} />
        </.field>
        <.field
          :let={c}
          field={@form[:volume]}
          label="Volume"
          description="How loud the alarm rings."
        >
          <div class="grid gap-2">
            <.slider {c} min={0} max={100} step={1} />
            <output for={c.id} class="text-sm text-muted-foreground tabular-nums">
              {@form[:volume].value}
            </output>
          </div>
        </.field>
        <.button type="submit">
          Save settings
        </.button>
        <p :if={@saved} id="settings-saved" role="status" class="text-sm text-muted-foreground">
          {gettext("Settings saved for %{name}.", name: @saved)}
        </p>
      </.form>
    </div>
    """
  end
end
```

### Fomu ya mawasiliano

Seva inakagua kila sehemu ikishatumika, kisha inathibitisha kutuma.

```elixir
defmodule MyAppWeb.FormContact do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Textarea
  import MyAppWeb.Components.UI.Button

  def mount(socket),
    do: {:ok, assign(socket, tick: 0, sent: false, form: to_form(%{}, as: "contact"))}

  def handle_event("validate", %{"contact" => params}, socket),
    do: {:noreply, assign(socket, form: build_form(params), sent: false)}

  def handle_event("send", %{"contact" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    if errors(params) == [] do
      {:noreply, assign(socket, form: to_form(%{}, as: "contact"), sent: true)}
    else
      {:noreply, assign(socket, form: build_form(params), sent: false)}
    end
  end

  defp build_form(params), do: to_form(params, as: "contact", errors: errors(params))

  defp errors(params) do
    for key <- ~w(name message)a, params[Atom.to_string(key)] in [nil, ""] do
      {key, {"can't be blank", []}}
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.form
        for={@form}
        id="form-contact"
        phx-change="validate"
        phx-submit="send"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field :let={c} field={@form[:name]} label="Name">
          <.input {c} autocomplete="name" />
        </.field>
        <.field :let={c} field={@form[:message]} label="Message">
          <.textarea {c} rows="4" />
        </.field>
        <.button type="submit">Send message</.button>
        <p :if={@sent} role="status" class="text-sm text-muted-foreground">
          Message sent.
        </p>
      </.form>
    </div>
    """
  end
end
```

## Kuhusu

`form` si kipengele cha kisakinishaji. Ukurasa huu wa marejeo unaonyesha jinsi vidhibiti vinavyoshiriki id, jina, thamani na hali ya kosa kutoka kwa uga wa fomu, na jinsi `<.field>` inavyounganisha lebo, maelezo na maandishi ya kosa.

## Kibodi

Mtindo: hakuna

Hakuna vitufe vya kipengele hiki. Vidhibiti vya fomu vinavyoonekana vina vitufe vyake vya asili.
