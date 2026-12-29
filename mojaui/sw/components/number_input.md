# Number Input

Sehemu ya namba yenye kitufe cha kushusha hatua moja na cha kupandisha hatua moja, yenye kikomo cha chini na cha juu, na vitufe vya mshale na vya ukurasa.

```elixir
defmodule MyAppWeb.NumberInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-quantity"}>Quantity</.label>
        <.number_input id={"#{@id}-quantity"} name="quantity" value={1} />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-name"}>Name</.label>
        <.input id={"#{@id}-name"} name="name" placeholder="Your name" />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Small</.label>
        <.number_input id={"#{@id}-small"} name="small" size="sm" value={3} />
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add number_input
```

## Matumizi

```heex
<.label for="quantity">Idadi</.label>
<.number_input id="quantity" name="quantity" value={1} min={1} max={10} />
```

## Ufikivu

Vitufe vya hatua vina majina yake, unayoweza kubadilisha kwa `decrease_label` na `increase_label`. Tumia `input/1` ya kawaida kwa misimbo na namba za simu: hizo si idadi.

## Mifano

### Kiwango cha chini na cha juu

Vitufe vinasimama kwenye thamani ya chini na ya juu kabisa.

```elixir
defmodule MyAppWeb.NumberInputMinMax do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-guests"}>Guests</.label>
        <.number_input id={"#{@id}-guests"} name="guests" value={5} min={0} max={10} step={1} />
        <p class="text-sm text-muted-foreground">From 0 to 10.</p>
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-rooms"}>Rooms</.label>
        <.number_input id={"#{@id}-rooms"} name="rooms" value={1} min={1} max={3} />
        <p class="text-sm text-muted-foreground">From 1 to 3.</p>
      </div>
    </div>
    """
  end
end
```

### Hatua ya desimali

Hatua ndogo kuliko moja kwa uzito na bei.

```elixir
defmodule MyAppWeb.NumberInputDecimal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-rating"}>Rating</.label>
      <.number_input id={"#{@id}-rating"} name="rating" value={2.5} min={0} max={5} step={0.5} />
      <p class="text-sm text-muted-foreground">
        Steps of 0.5, from 0 to 5.
      </p>
    </div>
    """
  end
end
```

### Ndani ya fomu

Seva inakagua namba unapotuma.

```elixir
defmodule MyAppWeb.NumberInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"quantity" => "2"}, as: "order") end)
     |> assign_new(:ordered, fn -> nil end)}
  end

  @impl true
  def handle_event("validate", %{"order" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "order", errors: errors(params)))}
  end

  def handle_event("save", %{"order" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply,
         assign(socket, ordered: params["quantity"], form: to_form(params, as: "order"))}

      errors ->
        {:noreply,
         assign(socket, ordered: nil, form: to_form(params, as: "order", errors: errors))}
    end
  end

  defp errors(%{"quantity" => ""}), do: [quantity: {"can't be blank", []}]
  defp errors(_params), do: []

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
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:quantity]}
          label="Quantity"
          description="How many to order, 1 to 10."
        >
          <.number_input {c} min={1} max={10} />
        </.field>
        <.button type="submit" class="w-fit">Order</.button>
        <p :if={@ordered} id={"#{@id}-ordered"} role="status" class="text-sm font-medium">
          Ordered: {@ordered}
        </p>
      </.form>
    </div>
    """
  end
end
```

### Thamani iliyowekwa na seva

Seva inaweza kuweka thamani na sehemu ya kuandika inafuata.

```elixir
defmodule MyAppWeb.NumberInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("set", %{"number" => number}, socket) do
    {:noreply, assign(socket, :value, if(number == "", do: nil, else: number))}
  end

  # phx-change on the form: the person's typing and stepping.
  def handle_event("changed", %{"quantity" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label for={"#{@id}-quantity"}>Quantity</.label>
        <.number_input
          id={"#{@id}-quantity"}
          name="quantity"
          value={@value}
          min={0}
          max={10}
          class="max-w-xs"
        />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-number="7"
          phx-target={@myself}
        >
          Set to 7
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-number=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Vitufe na mwendo

Vitufe vyote viwili mwishoni, au bila vitufe, na namba inayosogea inapobadilishwa kwa hatua.

```elixir
defmodule MyAppWeb.NumberInputControls do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-split"}>One at each end</.label>
        <.number_input id={"#{@id}-split"} name="split" value={2} animate />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-end"}>Both at the end</.label>
        <.number_input
          id={"#{@id}-end"}
          name="end"
          value={12}
          min={0}
          controls="end"
          variant="filled"
          animate
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-none"}>No buttons</.label>
        <.number_input
          id={"#{@id}-none"}
          name="none"
          value={5}
          controls="none"
          variant="underline"
        />
      </div>
    </div>
    """
  end
end
```

## Kuhusu

HTML pamoja na hook yetu (`.NumberInput`) iliyo ndani ya faili ya kijenzi, bila UI SDK. Inafuata mtindo wa APG wa Spin Button. Udhibiti mzima ni umbo la `input`: `h-9`, `rounded-md`, mpaka wa 1 px, kwa hiyo unalingana na sehemu ya kuandika na kitufe cha orodha ya kuchagua kwenye safu moja. `size="sm"` inatoa `h-8`.

```heex
<.field :let={c} field={@form[:quantity]} label="Idadi">
  <.number_input {c} min={1} max={10} />
</.field>
```

`variant` ni mwonekano wa umbo: `outline` (mpaka, wa kawaida), `filled` (usuli wa kijivu) au `underline` (mstari mmoja chini). `size` ni `sm`, `default` au `lg`. Majina ni yale yale kwenye `input`, `textarea`, `native_select`, `number_input`, `password_input` na `phone_input`, kwa hiyo sehemu za fomu moja zinaweza kufanana.

### Kwa nini sehemu ya maandishi

Sehemu ni `type="text"` yenye `inputmode="decimal"` na `role="spinbutton"`, si `type="number"`. Sehemu ya namba huchora kipanga chake, hubadilisha thamani kwa gurudumu la kipanya, hupokea herufi kwenye Firefox, huonyesha thamani kwa lugha ya kivinjari, na hurudisha thamani tupu mtu akiwa katikati ya kuandika `1.`. Hii huhifadhi maandishi kama yalivyoandikwa, huruhusu tu herufi za namba, hutuma thamani yenye `.` kama alama ya desimali, na hupiga hatua zake yenyewe, kwa hiyo hatua ya `0.1` haionyeshi kamwe `0.30000000000000004`. Simu bado inaonyesha kibodi ya desimali. `min`, `max` na `step` hupelekwa kwa teknolojia saidizi kama `aria-valuemin`, `aria-valuemax` na `aria-valuenow`.

### Kupiga hatua

`min` na `max` huweka mipaka; hatua itakayovuka mpaka husimama hapo, na kitufe kisichoweza kwenda mbali zaidi huzimwa. `step` (chaguo-msingi `1`) ni ukubwa wa hatua moja; `PageUp` na `PageDown` huchukua kumi. Thamani iliyoandikwa kwa mkono hubaki mtu anapoandika, na mtu akitoka kwenye sehemu hushikiliwa ndani ya `min` na `max`. Sehemu tupu huanza hatua kutoka `0`.

Kushikilia kitufe hurudia hatua baada ya kusimama kidogo.

Thamani hufika kwa seva kama ya sehemu yoyote ya maandishi: `phx-change` ya fomu huipokea baada ya kila hatua. Vitufe haviko kwenye mpangilio wa Tab (vitufe vya kibodi hufanya kazi hiyo hiyo), na vinapewa jina na `decrease_label` na `increase_label`.

`controls` ni mahali pa vitufe: `split` ni kimoja kila upande, `end` ni vyote viwili mwishoni na namba mwanzoni, na `none` inaviacha, kwa safu nyembamba ambapo vitufe vya kibodi vinatosha. `animate` inafanya namba isogee juu au chini kidogo inapobadilishwa kwa hatua, ili mwelekeo uonekane.

### Seva ndiyo inayomiliki thamani

`value` (au thamani ya uga wa fomu) hufika kwenye ukurasa kupitia `data-moja-value` na huandikwa kwenye sehemu ya kuandika bila tukio, kwa hiyo hakuna mrudisho. Baada ya kiraka maandishi ambayo mtu ameandika hubaki; hubadilishwa tu pale thamani ya seva inapobadilika tangu kiraka cha mwisho.

Sehemu ya kuandika haina maandishi yanayoonekana yenyewe. Ipe jina kwa `<.label for={id}>` au `<.field>`. Makosa kutoka kwa `field` huonekana tu baada ya sehemu kutumika.

## Marejeo ya API

### `<.number_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya sehemu ya kuandika, ili `<label for>` iipe jina. Kipengele cha hook ni `"#{id}-root"`. |
| `name` | `string` | `—` | jina ambalo namba hutumwa nalo. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | namba ambayo seva inayo: namba, `Decimal` au maandishi. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:quantity]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `min` | `any` | `nil` | thamani ya chini kabisa. Namba, au `nil` kama hakuna. |
| `max` | `any` | `nil` | thamani ya juu kabisa. Namba, au `nil` kama hakuna. |
| `step` | `any` | `1` | ukubwa wa hatua moja. `PageUp` na `PageDown` huchukua kumi. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` ni `h-9` (px 36), `sm` ni `h-8` na `lg` ni `h-10`. |
| `controls` | `"split" \| "end" \| "none"` | `"split"` | vitufe: `split` (kimoja kila upande), `end` (vyote viwili mwishoni) au `none`. |
| `animate` | `boolean` | `false` | namba inasogea kidogo juu au chini inapobadilishwa kwa hatua. |
| `disabled` | `boolean` | `false` | huzima sehemu na vitufe vyote viwili. |
| `decrease_label` | `string` | `nil` | jina la kitufe cha kushusha. Chaguo-msingi ni "Punguza" kwa lugha ya ukurasa. |
| `increase_label` | `string` | `nil` | jina la kitufe cha kupandisha. Chaguo-msingi ni "Ongeza" kwa lugha ya ukurasa. |
| `class` | `any` | `nil` | huunganishwa na madarasa ya kisanduku, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `input`: `placeholder`, `aria-*` (kama `aria-describedby`), `phx-*`. |

## Kibodi

Mtindo: Spin Button

| Kitufe | Kitendo |
| --- | --- |
| `ArrowUp` | Huongeza thamani kwa hatua moja |
| `ArrowDown` | Hupunguza thamani kwa hatua moja |
| `PageUp` | Huongeza thamani kwa hatua kumi |
| `PageDown` | Hupunguza thamani kwa hatua kumi |
| `Home` | Huweka thamani kuwa `min`, ikiwa ipo |
| `End` | Huweka thamani kuwa `max`, ikiwa ipo |
