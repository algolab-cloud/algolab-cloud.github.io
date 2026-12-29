# Password Input

Sehemu ya nenosiri yenye kuonyesha na kuficha, tahadhari ya Caps Lock na mstari wa hiari wa nguvu ambao kiwango chake kinatoka kwa seva.

```elixir
defmodule MyAppWeb.PasswordInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-current"}>Password</.label>
        <.password_input id={"#{@id}-current"} name="password" />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Door code word</.label>
        <.password_input
          id={"#{@id}-small"}
          name="code_word"
          size="sm"
          autocomplete="off"
          value="acacia"
        />
      </div>
      <span class="sr-only" id={"#{@id}-tick"}>{@tick}</span>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add password_input
```

## Matumizi

```heex
<.label for="password">Nenosiri</.label>
<.password_input id="password" name="password" autocomplete="current-password" />
```

## Nguvu

`strength` inachora upau. Ikokotoe kwenye seva, kutokana na thamani ambayo fomu yako inapokea.

## Ufikivu

Kitufe cha kuonyesha kinasema kitakachofanya. Weka `autocomplete` sahihi ili wasimamizi wa nenosiri wafanye kazi: `current-password` kuingia, `new-password` kuchagua jipya.

## Mifano

### Nguvu kutoka kwa seva

Seva inapima nenosiri na upau unaonyesha matokeo.

```elixir
defmodule MyAppWeb.PasswordInputStrength do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, form: to_form(%{"password" => ""}, as: "signup"))}
  end

  @impl true
  def handle_event("check", %{"signup" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "signup"))}
  end

  # A stand-in for the host's own judgement.
  defp strength(""), do: 0

  defp strength(password) do
    kinds = Enum.count([~r/\p{Ll}/u, ~r/\p{Lu}/u, ~r/\d/, ~r/[^\p{L}\d]/u], &(password =~ &1))

    cond do
      String.length(password) < 8 -> 1
      kinds < 2 -> 2
      String.length(password) < 12 or kinds < 3 -> 3
      true -> 4
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form for={@form} id={"#{@id}-form"} phx-change="check" phx-target={@myself}>
        <.field
          :let={c}
          field={@form[:password]}
          label="New password"
          description="At least 8 characters."
        >
          <.password_input
            {c}
            autocomplete="new-password"
            strength={strength(to_string(@form[:password].value))}
          />
        </.field>
      </.form>
      <span class="sr-only" id={"#{@id}-tick"}>{@tick}</span>
    </div>
    """
  end
end
```

### Ndani ya fomu

Ndani ya fomu yenye ukaguzi wa seva.

```elixir
defmodule MyAppWeb.PasswordInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, saved: false, form: empty())}

  @impl true
  def handle_event("validate", %{"account" => params}, socket) do
    {:noreply, assign(socket, saved: false, form: changed_form(params))}
  end

  def handle_event("save", %{"account" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] -> {:noreply, assign(socket, saved: true, form: empty())}
      _ -> {:noreply, assign(socket, saved: false, form: changed_form(params))}
    end
  end

  defp empty, do: to_form(%{"password" => ""}, as: "account")
  defp changed_form(params), do: to_form(params, as: "account", errors: errors(params))

  defp errors(%{"password" => password}) do
    if String.length(password) < 8,
      do: [password: {"should be at least %{count} character(s)", [count: 8]}],
      else: []
  end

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
        class="grid gap-4"
      >
        <.field :let={c} field={@form[:password]} label="New password">
          <.password_input {c} autocomplete="new-password" />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Password changed.
        </p>
      </.form>
    </div>
    """
  end
end
```

### Imezimwa

Sehemu isiyoweza kutumika.

```elixir
defmodule MyAppWeb.PasswordInputDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-password"}>Password</.label>
      <.password_input id={"#{@id}-password"} name="password" value="acacia" disabled />
    </div>
    """
  end
end
```

### Masharti

Seva inasema yapi yametimizwa, na tiki inachorwa kwa kila moja.

```elixir
defmodule MyAppWeb.PasswordInputRequirements do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket) do
    {:ok, assign(socket, :form, to_form(%{"password" => ""}, as: "join"))}
  end

  @impl true
  def handle_event("check", %{"join" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "join"))}
  end

  # A stand-in for the host's own rules.
  defp requirements(form) do
    password = to_string(form[:password].value)

    [
      %{
        text: "At least 8 characters",
        met: String.length(password) >= 8
      },
      %{text: "A small letter", met: password =~ ~r/\p{Ll}/u},
      %{text: "A capital letter", met: password =~ ~r/\p{Lu}/u},
      %{text: "A number", met: password =~ ~r/\d/}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form for={@form} id={"#{@id}-form"} phx-change="check" phx-target={@myself}>
        <.field :let={c} field={@form[:password]} label="New password">
          <.password_input
            {c}
            autocomplete="new-password"
            meter="line"
            strength={Enum.count(requirements(@form), & &1.met)}
            requirements={requirements(@form)}
          />
        </.field>
      </.form>
    </div>
    """
  end
end
```

## Kuhusu

HTML pamoja na hook yetu (`.PasswordInput`) iliyo ndani ya faili ya kijenzi, bila UI SDK. Hakuna mtindo wa APG kwa hiki. Umbo ni la `input`: `h-9`, `rounded-md`, mpaka wa 1 px. `size="sm"` inatoa `h-8`.

```heex
<.field :let={c} field={@form[:password]} label="Nenosiri">
  <.password_input {c} autocomplete="new-password" strength={@strength} />
</.field>
```

`autocomplete` ni `current-password` usipotoa nyingine.

`variant` ni mwonekano wa umbo: `outline` (mpaka, wa kawaida), `filled` (usuli wa kijivu) au `underline` (mstari mmoja chini). `size` ni `sm`, `default` au `lg`. Majina ni yale yale kwenye `input`, `textarea`, `native_select`, `number_input`, `password_input` na `phone_input`, kwa hiyo sehemu za fomu moja zinaweza kufanana.

### Kuonyesha nenosiri

Kitufe cha mwisho hubadilisha sehemu kati ya kuficha na kuonyesha. Ni kitufe cha kuwasha na kuzima kiitwacho "Onyesha nenosiri", kikibaki kimebonyezwa nenosiri linapoonekana. Sehemu hufichwa tena fomu inapotumwa.

### Nguvu

Seva huhukumu nenosiri na kupitisha `strength`: `0` (hakuna cha kusema), `1` dhaifu, `2` wastani, `3` nzuri au `4` imara. `nil`, ambayo ni chaguo-msingi, haichori mstari. Kiwango huandikwa kwa maneno kando ya mstari, husomwa kinapobadilika na ni sehemu ya maelezo ya sehemu ya kuandika.

`meter` inachora kiwango kama `bars` nne au kama `line` moja inayokua hatua kwa hatua.

### Masharti

`requirements` inaorodhesha kile ambacho nenosiri linapaswa kuwa nacho, na kama kila kimoja kimetimizwa, kama seva ilivyoona: `%{text: "Angalau herufi 8", met: true}`. Lililotimizwa linapata tiki, ambayo inachorwa linapotimizwa. Kila moja linasomwa kama "Limetimizwa" au "Halijatimizwa", na idadi ya yaliyotimizwa inasomwa inapobadilika.

### Caps Lock

Tahadhari huonekana chini ya sehemu inapokuwa na mkazo na Caps Lock imewashwa.

### Seva ndiyo inayomiliki thamani

`value` (au thamani ya uga wa fomu) huandikwa kwenye sehemu kama kwa `input`. Baada ya kiraka nenosiri lililoandikwa hubaki; hubadilishwa tu thamani ya seva inapobadilika.

## Marejeo ya API

### `<.password_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu ya kuandika, ili `<label for>` iipe jina. Kipengele cha hook ni `"#{id}-root"`. |
| `name` | `string` | `—` | jina ambalo nenosiri hutumwa nalo. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | nenosiri ambalo seva inalo. Ukiweka `field`, linatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:password]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `strength` | `nil \| 0 \| 1 \| 2 \| 3 \| 4` | `nil` | kiwango ambacho seva inatoa, `0` hadi `4`. `nil` haichori mstari wa nguvu. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `meter` | `"bars" \| "line"` | `"bars"` | jinsi `strength` inavyochorwa: `bars` (nne) au `line` (mstari mmoja unaokua). |
| `requirements` | `list` | `[]` | kile ambacho nenosiri linapaswa kuwa nacho: `%{text: "…", met: true}` kwa kila kimoja. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` ni `h-9` (px 36), `sm` ni `h-8` na `lg` ni `h-10`. |
| `disabled` | `boolean` | `false` | huzima sehemu na kitufe. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya kisanduku, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `placeholder`, `autocomplete`, `aria-*`, `phx-*`. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhamia kutoka kwenye sehemu hadi kitufe cha kuonyesha |
| `Enter`, `Space` | Kwenye kitufe, huonyesha au huficha nenosiri |
