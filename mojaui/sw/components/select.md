# Select

Kitufe kinachofungua orodha ya machaguo ili uchague moja.

```elixir
defmodule MyAppWeb.SelectBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Pineapple", "pineapple"}
      ])

    ~H"""
    <div id={@id} class="p-6">
      <.select
        id="basic-fruit"
        name="fruit"
        label="Fruit"
        placeholder="Select a fruit"
        options={@fruits}
        class="w-[180px]"
      />
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add select
```

## Matumizi

```heex
<.select id="branch" name="branch" label="Tawi" placeholder="Chagua tawi" options={[{"Katikati ya mji", "centre"}]} />
```

Au andika vipengee mwenyewe kwa `select_item/1`, `select_group/1`, `select_label/1` na `select_separator/1`.

## Muundo

```text
select
├── select_group
│   ├── select_label
│   └── select_item
└── select_separator
```

## Majaribio

`form/3` ya LiveViewTest haioni kidhibiti hiki; tuma thamani kwa `render_change/2`.

## Mifano

### Makundi

Chaguo chini ya vichwa.

```elixir
defmodule MyAppWeb.SelectGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.select
        id="groups-food"
        name="food"
        label="Food"
        placeholder="Select a food"
        class="w-[200px]"
      >
        <.select_group>
          <.select_label>Fruits</.select_label>
          <.select_item value="apple">Apple</.select_item>
          <.select_item value="banana">Banana</.select_item>
          <.select_item value="mango" disabled>Mango</.select_item>
        </.select_group>
        <.select_separator />
        <.select_group>
          <.select_label>Vegetables</.select_label>
          <.select_item value="carrot">Carrot</.select_item>
          <.select_item value="spinach">Spinach</.select_item>
          <.select_item value="tomato">Tomato</.select_item>
        </.select_group>
      </.select>
    </div>
    """
  end
end
```

### Machaguo mengi

Orodha ndefu inasogea ndani ya kisanduku chake.

```elixir
defmodule MyAppWeb.SelectManyOptions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  @impl true
  def render(assigns) do
    assigns =
      assign(
        assigns,
        :options,
        for(n <- 1..200, do: {gettext("Item %{number}", number: n), "item-#{n}"})
      )

    ~H"""
    <div id={@id} class="p-6">
      <.select
        id="many-item"
        name="item"
        label="Item"
        placeholder="Select an item"
        options={@options}
        class="w-[200px]"
      />
    </div>
    """
  end
end
```

### Imezimwa

Orodha nzima au chaguo moja inaweza kuzimwa.

```elixir
defmodule MyAppWeb.SelectDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-4">
      <.select
        id={"#{@id}-off"}
        name="off"
        label="Branch"
        placeholder="Branch"
        options={[]}
        disabled
        class="w-44"
      />
      <.select
        id={"#{@id}-one"}
        name="one"
        label="Delivery"
        placeholder="Delivery"
        class="w-44"
      >
        <.select_item value="standard">Standard</.select_item>
        <.select_item value="express" disabled>
          Express, not available
        </.select_item>
      </.select>
    </div>
    """
  end
end
```

### Si sahihi

Chaguo lisilofanywa linapata mpaka wa hatari na ujumbe.

```elixir
defmodule MyAppWeb.SelectInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Select

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn -> ["Choose a branch."] end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.field :let={c} id={"#{@id}-branch"} label="Branch" errors={@errors}>
        <.select
          {c}
          name="branch"
          placeholder="Choose a branch"
          options={["Kariakoo", "Mlimani", "Posta"]}
          class="w-full"
        />
      </.field>
    </div>
    """
  end
end
```

### Orodha inapofunguka

Ukingo mwingine, au mwisho wake mwingine. Hugeuka nafasi ikikosekana.

```elixir
defmodule MyAppWeb.SelectPosition do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  def render(assigns) do
    assigns =
      assign(assigns, :zones, [
        {"Dar es Salaam", "dar"},
        {"Nairobi", "nairobi"},
        {"Kampala", "kampala"}
      ])

    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-4 p-6 py-40">
      <.select
        id="select-end"
        label="Ends together"
        placeholder="Ends together"
        options={@zones}
        align="end"
        class="w-[180px]"
        content_class="min-w-64"
      />
      <.select
        id="select-top"
        label="Opens upwards"
        placeholder="Opens upwards"
        options={@zones}
        side="top"
        class="w-[180px]"
      />
    </div>
    """
  end
end
```

### Ndani ya fomu

Ndani ya fomu, pamoja na ukaguzi wa seva.

```elixir
defmodule MyAppWeb.SelectForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Select

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, form: to_form(%{"name" => "", "fruit" => nil}))}
  end

  @impl true
  def handle_event("validate", params, socket) do
    {:noreply, assign(socket, :form, to_form(Map.take(params, ["name", "fruit"])))}
  end

  def handle_event("save", params, socket) do
    {:noreply, assign(socket, :form, to_form(Map.take(params, ["name", "fruit"])))}
  end

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Pineapple", "pineapple"}
      ])

    # The labels carry their own ids: UI SDK names the select's trigger with
    # aria-labelledby, and an id it had to generate would be removed by the
    # next patch.
    ~H"""
    <div id={@id} class="p-6">
      <.form
        for={@form}
        id="fruit-form"
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid w-full max-w-sm gap-6"
      >
        <div class="grid gap-2">
          <.label id="form-name-label" for="form-name">Name</.label>
          <.input
            id="form-name"
            field={@form[:name]}
            placeholder="Your name"
          />
        </div>
        <div class="grid gap-2">
          <.label id="form-fruit-label" for="form-fruit">
            Favourite fruit
          </.label>
          <.select
            id="form-fruit"
            field={@form[:fruit]}
            placeholder="Select a fruit"
            options={@fruits}
          />
        </div>
        <p class="text-sm text-muted-foreground">
          Chosen on the server:
          <span id="form-chosen" class="font-medium text-foreground">{@form[:fruit].value}</span>
        </p>
      </.form>
    </div>
    """
  end
end
```

### Thamani iliyowekwa na seva

Seva inaweka thamani iliyochaguliwa.

```elixir
defmodule MyAppWeb.SelectServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("set", %{"fruit" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # on_change: the user's choice.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :fruits, [
        {"Apple", "apple"},
        {"Banana", "banana"},
        {"Mango", "mango"},
        {"Orange", "orange"},
        {"Pineapple", "pineapple"}
      ])

    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.select
        id="server-fruit"
        name="fruit"
        value={@value}
        label="Fruit"
        placeholder="Select a fruit"
        options={@fruits}
        on_change="changed"
        target={@myself}
        class="w-[180px]"
      />
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id="server-set-mango"
          phx-click="set"
          phx-value-fruit="mango"
          phx-target={@myself}
        >
          Choose mango
        </.button>
        <.button
          variant="outline"
          size="sm"
          id="server-clear"
          phx-click="set"
          phx-value-fruit=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="server-value" class="font-medium text-foreground">{@value}</span>
        <span id="server-changes" class="sr-only">{@changes}</span>
        <span id="server-tick" class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Chaguo la Zote, na kosa

Orodha inayochuja vitu kwenye ukurasa.

```elixir
defmodule MyAppWeb.SelectFilter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Select

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, form: to_form(%{"status" => "paid", "method" => nil}))}
  end

  @impl true
  def handle_event("change", params, socket) do
    params = Map.merge(socket.assigns.form.params, Map.take(params, ["status", "method"]))
    {:noreply, assign(socket, :form, with_errors(params))}
  end

  def handle_event("reset", _params, socket) do
    params = Map.put(socket.assigns.form.params, "status", "")
    {:noreply, assign(socket, :form, with_errors(params))}
  end

  # Cash needs a paid order: an error that comes and goes with the values.
  defp with_errors(%{"method" => "cash", "status" => status} = params) when status != "paid" do
    to_form(params, errors: [method: {"Cash is only for paid orders", []}])
  end

  defp with_errors(params), do: to_form(params)

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.form
        for={@form}
        id="filter-form"
        phx-change="change"
        phx-auto-recover="ignore"
        phx-target={@myself}
        class="grid w-full max-w-sm gap-6"
      >
        <.field :let={f} field={@form[:status]} label="Status">
          <.select
            {f}
            options={[
              {"All", ""},
              {"Paid", "paid"},
              {"Not paid", "unpaid"}
            ]}
          />
        </.field>
        <.field :let={f} field={@form[:method]} label="Payment">
          <.select
            {f}
            options={[
              {"Cash", "cash"},
              {"Card", "card"}
            ]}
          />
        </.field>
        <p class="text-sm text-muted-foreground">
          Chosen on the server:
          <span id="filter-chosen" class="font-medium text-foreground">{inspect(
            @form.params["status"]
          )}</span>
        </p>
        <.button id="filter-reset" phx-click="reset" phx-target={@myself} variant="outline">
          Show all
        </.button>
      </.form>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Orodha inafunguka ikijipanga kulia.

```elixir
defmodule MyAppWeb.SelectRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Select

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.select
        id={"#{@id}-city"}
        name="city_ar"
        label="المدينة"
        placeholder="اختر المدينة"
        options={[{"دار السلام", "dar"}, {"أروشا", "arusha"}, {"دودوما", "dodoma"}]}
        class="w-48"
      />
    </div>
    """
  end
end
```

## Kuhusu

Tabia yake (kufungua, kibodi, kutafuta kwa kuandika, kukaa juu ya ukurasa, thamani inayotumwa na fomu) inatoka kwa `ui-select` ya UI SDK; muundo na madarasa ni ya `select` ya shadcn/ui.

Muunganisho ukikatika na kurudi, `select` hutuma thamani yake tena. Urejeshaji wa fomu wa LiveView hutangulia na hauwezi kuisoma, kwa hiyo fomu isiyo na aina nyingine ya uga hutuma `phx-change` bila jina la fomu: weka `phx-auto-recover="ignore"` kwenye fomu kama hiyo.

Toa machaguo kama data au kama sehemu:

```heex
<.select id="fruit" name="fruit" label="Tunda"
  options={[{"Tufaha", "apple"}, {"Ndizi", "banana"}]} />

<.select id="food" name="food" label="Chakula">
  <.select_group>
    <.select_label>Matunda</.select_label>
    <.select_item value="apple">Tufaha</.select_item>
  </.select_group>
  <.select_separator />
  <.select_item value="carrot">Karoti</.select_item>
</.select>
```

`options` hupokea kile ambacho `Phoenix.HTML.Form.options_for_select/2` hupokea: jozi `{label, value}`, orodha ya keyword, maandishi au atomu peke yake, orodha za keyword au ramani zenye `:key`, `:value` na `:disabled`, na makundi yaliyoandikwa `{"Kundi", [machaguo]}`. Thamani hulinganishwa kama maandishi. Chaguo lenye thamani `""` (`{"Zote", ""}`) ni chaguo kama mengine: jina lake huonyeshwa wakati thamani ni `nil` au `""`, na fomu hutuma `""`. Bila chaguo kama hilo, `select` isiyo na thamani huonyesha kishikilia nafasi na fomu haitumi jina lake.

Ndani ya fomu, tumia `field={@form[:fruit]}`: jina, thamani na makosa hutoka hapo. Kidhibiti hiki ni kipengele kinachoshiriki katika fomu, kwa hiyo `phx-change` na kutuma fomu hupokea thamani yake bila hook. Ukiweka `on_change`, seva pia hupokea `%{"id" => id, "value" => value}` (`value` ni `nil` uchaguzi ukifutwa).

Seva ndiyo inayomiliki thamani. `value` mpya hufika kwenye ukurasa ulio wazi kupitia `data-moja-value` na hairudishwi kwa seva. Sehemu ya ndani huchorwa mara moja kisha huachiwa UI SDK (`phx-update="ignore"`): `options`, maandishi ya kishikilia nafasi au `label` ikibadilika, kitambulisho cha kifuniko hubadilika pamoja nayo na kidhibiti huchorwa upya. Makosa na maelezo hufika kwenye kitufe kupitia `data-moja-invalid` na `data-moja-describedby`, kwa hiyo ukaguzi wa fomu hauondoi kitovu. Vipengee vilivyoandikwa kama sehemu ndani ya kizuizi cha ndani havifanyi hivyo; badilisha `id` ya kidhibiti ili kuonyesha vipya.

`form/3` ya `Phoenix.LiveViewTest` haikioni kidhibiti hiki, kwa sababu ni kipengele maalum (custom element). Tuma thamani yake kwa `MojaUI.Test.change_value/4`:

```elixir
change_value(view, "#order-form", "order[fruit]", "apple")
```

## Marejeo ya API

### `<.select>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kipengele cha select. `<label for>` yenye kitambulisho hiki huipa jina. Kitambulisho cha kifuniko hutokana nacho. |
| `field` | `Phoenix.HTML.FormField` | `nil` | Sehemu ya fomu (`@form[:fruit]`): hutoa jina, thamani na makosa. |
| `name` | `string` | `nil` | Jina ambalo thamani hutumwa nalo. |
| `value` | `any` | `nil` | Thamani iliyochaguliwa. Maandishi au atomu; `nil` kama hakuna. |
| `options` | `list` | `[]` | Machaguo, kama `Phoenix.HTML.Form.options_for_select/2` inavyoyapokea. |
| `placeholder` | `string` | `nil` | Huonyeshwa wakati hakuna kilichochaguliwa. Chaguo-msingi ni "Chagua chaguo" kwa lugha ya ukurasa. |
| `label` | `string` | `nil` | Jina linalosomwa na visoma skrini, halionyeshwi. Liache ikiwa `<label for>` inayoonekana tayari inaipa jina. |
| `size` | `"default" \| "sm"` | `"default"` | `default` (urefu wa 36 px) au `sm` (32 px). |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | ukingo ambapo orodha hufunguka: `top`, `right`, `bottom` (kawaida) au `left`. Hugeuka upande wa pili nafasi ikikosekana. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | jinsi inavyojipanga kwenye ukingo huo: `start` (kawaida), `center` au `end`. |
| `disabled` | `boolean` | `false` | Huzima kidhibiti: hakipati kitovu wala hakibadiliki, na thamani yake haitumwi. |
| `required` | `boolean` | `false` | Fomu haitumwi mpaka kitu kichaguliwe. |
| `aria-describedby` | `string` | `nil` | Vitambulisho vya maandishi yanayokieleza kidhibiti (`<.field>` huvitoa). |
| `aria-invalid` | `any` | `nil` | `"true"` wakati kosa linaonyeshwa (`<.field>` huitoa). |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `class` | `any` | `nil` | Huunganishwa na madarasa ya kitufe cha kufungua. |
| `content_class` | `any` | `nil` | Huunganishwa na madarasa ya orodha. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | Sehemu (`select_item`, `select_group`, `select_label`, `select_separator`), baada ya `options`. |

### `<.select_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `any` | `—` | Thamani ya kidhibiti inakuwa hii. Hulinganishwa kama maandishi. |
| `label` | `string` | `nil` | Maandishi ya kitufe na ya kutafuta kwa kuandika, pale maudhui si maandishi matupu. |
| `disabled` | `boolean` | `false` | Chaguo hili haliwezi kuchaguliwa; kibodi na kipanya hukiruka. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-select-item`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maandishi ya chaguo. |

### `<.select_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-select-group`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `select_label` na machaguo ya kundi. |

### `<.select_label>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-select-group-label`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Jina la kundi. |

### `<.select_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-select-separator`. |

## Kibodi

Mtindo: Select-Only Combobox

| Kitufe | Kitendo |
| --- | --- |
| `Space`, `Enter` | Kwenye kitufe: hufungua orodha na kuweka kitovu kwenye chaguo lililochaguliwa, au la kwanza. Ndani ya orodha: huchagua chaguo lenye kitovu, hufunga orodha na kurudisha kitovu kwenye kitufe |
| `ArrowDown`, `ArrowUp` | Kwenye kitufe: hufungua orodha. Ndani ya orodha: huenda kwenye chaguo linalofuata au lililotangulia, ikiruka yaliyozimwa |
| `Home`, `End` | Ndani ya orodha: huenda kwenye chaguo la kwanza au la mwisho |
| Herufi | Kutafuta kwa kuandika: huenda kwenye chaguo linalofuata linaloanza na maandishi uliyoandika. Kitufe kikiwa kimefungwa, hulichagua |
| `Escape` | Hufunga orodha bila kuchagua na kurudisha kitovu kwenye kitufe |
| `Tab` | Hufunga orodha bila kuchagua na kupeleka kitovu mbele |
