# Phone Input

Namba ya simu yenye orodha ya nchi inayotafutika, inayoonyeshwa kwa makundi na kutumwa kwa mfumo wa kimataifa wa E.164.

```elixir
defmodule MyAppWeb.PhoneInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PhoneInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-phone"}>Phone number</.label>
        <.phone_input id={"#{@id}-phone"} name="phone" value="+255712345678" />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-other"}>Another number</.label>
        <.phone_input id={"#{@id}-other"} name="other" placeholder="712 345 678" />
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add phone_input
```

## Matumizi

```heex
<.label for="phone">Namba ya simu</.label>
<.phone_input id="phone" name="phone" default_country="TZ" />
```

## Thamani

Fomu inapokea namba pamoja na msimbo wa nchi, kama `+255700000000`. Ikague kwenye seva; sehemu ya kuandika haiahidi kuwa namba ipo.

## Mifano

### Orodha fupi, nchi nyingine kwanza

Toa nchi unazohudumia tu.

```elixir
defmodule MyAppWeb.PhoneInputCountries do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PhoneInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label for={"#{@id}-mobile"}>Mobile money number</.label>
      <.phone_input
        id={"#{@id}-mobile"}
        name="mobile"
        default_country="KE"
        countries={~w(KE TZ UG RW)}
      />
    </div>
    """
  end
end
```

### Ndani ya fomu

Seva inakagua namba ndani ya fomu.

```elixir
defmodule MyAppWeb.PhoneInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PhoneInput

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"phone" => ""}, as: "booking") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  @impl true
  def handle_event("validate", %{"booking" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "booking", errors: errors(params)))}
  end

  def handle_event("save", %{"booking" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, saved: params["phone"], form: to_form(params, as: "booking"))}

      errors ->
        {:noreply,
         assign(socket, saved: nil, form: to_form(params, as: "booking", errors: errors))}
    end
  end

  defp errors(%{"phone" => ""}), do: [phone: {"can't be blank", []}]
  defp errors(_params), do: []

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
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
          field={@form[:phone]}
          label="Phone number"
          description="We send the receipt to it."
        >
          <.phone_input {c} />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Saved: <span dir="ltr">{@saved}</span>
        </p>
      </.form>
    </div>
    """
  end
end
```

### Thamani iliyowekwa na seva

Namba iliyowekwa na seva inachagua nchi yake.

```elixir
defmodule MyAppWeb.PhoneInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PhoneInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("set", %{"to" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # phx-change on the form: the person's typing.
  def handle_event("changed", %{"number" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label id={"#{@id}-number-label"} for={"#{@id}-number"}>
          Contact number
        </.label>
        <.phone_input id={"#{@id}-number"} name="number" value={@value} />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-to="+254712000111"
          phx-target={@myself}
        >
          Set a Kenyan number
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-to=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} dir="ltr" class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Mionekano

Mionekano ya sehemu ya kuandika.

```elixir
defmodule MyAppWeb.PhoneInputLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PhoneInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-outline"}>Outline</.label>
        <.phone_input
          id={"#{@id}-outline"}
          name="outline"
          variant="outline"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.phone_input
          id={"#{@id}-filled"}
          name="filled"
          variant="filled"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.phone_input
          id={"#{@id}-underline"}
          name="underline"
          variant="underline"
        />
      </div>
    </div>
    """
  end
end
```

## Kuhusu

Kimeundwa kwa `popover` yenye `command` kwa ajili ya nchi, na hook yetu (`.PhoneInput`) kwa ajili ya namba.

```heex
<.field :let={c} field={@form[:phone]} label="Namba ya simu">
  <.phone_input {c} />
</.field>
```

`default_country` (`"TZ"`, yaani `+255`) huchaguliwa uga ukiwa mtupu na huorodheshwa kwanza. `countries` hupunguza orodha kwa mpangilio wako. Orodha ni jedwali dogo ndani ya kijenzi, bila bendera.

Seva hupokea E.164 (`"+255712345678"`) kupitia `<input hidden>`. Namba inaweza kuanza na `0` ya ndani au na `+` na msimbo wa nchi. Namba yenye urefu usiowezekana hutumwa kama `""`; kijenzi hueleza tatizo na fomu haitumwi nayo. Kinachokaguliwa ni urefu, si kama namba ipo.

`value` hufika kupitia `data-moja-value` bila tukio, na alichoandika mtu hubaki seva inaposasisha ukurasa.

`variant` ni mwonekano wa umbo: `outline` (mpaka, wa kawaida), `filled` (usuli wa kijivu) au `underline` (mstari mmoja chini). `size` ni `sm`, `default` au `lg`. Majina ni yale yale kwenye `input`, `textarea`, `native_select`, `number_input`, `password_input` na `phone_input`, kwa hiyo sehemu za fomu moja zinaweza kufanana.

## Marejeo ya API

### `<.phone_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu ya namba. Inahitajika kama hakuna `field`. |
| `field` | `Phoenix.HTML.FormField` | `nil` | uga wa fomu, unatoa id, jina, thamani na makosa. |
| `name` | `string` | `nil` | jina ambalo namba hutumwa nalo. |
| `value` | `any` | `nil` | namba kwa mfumo wa E.164, au `nil`. |
| `default_country` | `string` | `"TZ"` | msimbo wa herufi mbili unaochaguliwa uga ukiwa mtupu. |
| `countries` | `list` | `nil` | misimbo ya nchi za kuorodhesha, kwa mpangilio. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` ni `h-9` (px 36), `sm` ni `h-8` na `lg` ni `h-10`. |
| `disabled` | `boolean` | `false` | huzima sehemu na kitufe. |
| `required` | `boolean` | `false` | namba lazima ijazwe. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya kisanduku. |
| `rest` | `global` | `—` | sifa zinazopelekwa kwenye sehemu ya namba. |

## Kibodi

Mtindo: Combobox

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Kwenye kitufe cha nchi: hufungua orodha, sehemu ya kutafuta ikiwa imechaguliwa |
| Printable characters | Kwenye sehemu ya kutafuta: huchuja nchi kwa jina au msimbo |
| `ArrowDown`, `ArrowUp` | Husogeza mwangaza kwa nchi inayofuata au iliyotangulia |
| `Enter` | Huchagua nchi na kuhamia kwenye namba |
| `Escape` | Hufunga orodha na kurudi kwenye kitufe |
