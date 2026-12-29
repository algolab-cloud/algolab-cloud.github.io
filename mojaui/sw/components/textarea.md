# Textarea

Sehemu ya kuandika ya mistari mingi katika umbo la shadcn, yenye id, jina, thamani na hali ya kosa kutoka kwa uga wa fomu.

```elixir
defmodule MyAppWeb.TextareaWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["Write at least a sentence."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-bio"}
        label="Bio"
        description="A few words about you."
      >
        <.textarea {c} name="bio" placeholder="Tell us about yourself." />
      </.field>

      <.field :let={c} id={"#{@id}-reason"} label="Reason" errors={@errors}>
        <.textarea {c} name="reason" value="Hi" />
      </.field>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add textarea
```

## Matumizi

```heex
<.label for="note">Ujumbe</.label>
<.textarea id="note" name="note" />
```

Sehemu inakua pamoja na maandishi kwenye vivinjari vinavyounga mkono `field-sizing`. Weka urefu wa mwanzo kwa `rows` au darasa la `min-h-*`.

## Mifano

### Eneo la maandishi

Uga wa mistari kadhaa.

```elixir
defmodule MyAppWeb.TextareaBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-message"}>Your message</.label>
        <.textarea
          id={"#{@id}-message"}
          name="message"
          placeholder="Type your message here."
        />
      </div>
      <.textarea
        id={"#{@id}-bare"}
        name="bare"
        rows="3"
        aria-label="Notes"
        placeholder="Notes"
      />
    </div>
    """
  end
end
```

### Pamoja na kihesabu

Seva inahesabu herufi unapoandika.

```elixir
defmodule MyAppWeb.TextareaCounter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Textarea

  @limit 120

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"note" => ""}, as: "post") end)}
  end

  # The browser stops typing at `maxlength`; the server counts what was typed,
  # because a counter has to be rendered from something.
  @impl true
  def handle_event("change", %{"post" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "post"))}
  end

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        limit: @limit,
        count: String.length(to_string(assigns.form[:note].value || ""))
      )

    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="change"
        phx-target={@myself}
        class="grid gap-2"
      >
        <.field
          :let={c}
          field={@form[:note]}
          label="Note"
          description="A short note for your team."
        >
          <.textarea {c} maxlength={@limit} placeholder="Write a note." />
        </.field>
        <p id={"#{@id}-count"} class="text-end text-sm text-muted-foreground tabular-nums">
          {gettext("%{count} of %{limit} characters", count: @count, limit: @limit)}
        </p>
      </.form>
    </div>
    """
  end
end
```

### Pamoja na kitufe

Kisanduku cha ujumbe na kitufe cha kutuma chini yake.

```elixir
defmodule MyAppWeb.TextareaButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def render(assigns) do
    ~H"""
    <form id={@id} class="grid w-full max-w-sm gap-2" onsubmit="return false">
      <.textarea
        name="message"
        aria-label="Message"
        placeholder="Write your message…"
      />
      <.button type="submit">Send message</.button>
    </form>
    """
  end
end
```

### Si sahihi

Kosa linabadilisha mpaka na kusema kinachokosekana.

```elixir
defmodule MyAppWeb.TextareaInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn -> ["Tell us what happened."] end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-report"}
        label="What happened?"
        errors={@errors}
      >
        <.textarea {c} name="report" />
      </.field>
    </div>
    """
  end
end
```

### Imezimwa

Sehemu isiyobadilishwa.

```elixir
defmodule MyAppWeb.TextareaDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.textarea
        id={"#{@id}-bare"}
        disabled
        aria-label="Message"
        placeholder="Type your message here."
      />
      <div class="group grid gap-2" data-disabled="true">
        <.label for={"#{@id}-labelled"}>
          Message, dimmed with its textarea
        </.label>
        <.textarea
          id={"#{@id}-labelled"}
          disabled
          value="This note is locked."
        />
      </div>
    </div>
    """
  end
end
```

### Mionekano

Mionekano ya sehemu ya kuandika, kihesabu, na kile ambacho mtu anaweza kuburuta.

```elixir
defmodule MyAppWeb.TextareaLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def update(assigns, socket) do
    {:ok, socket |> assign(assigns) |> assign_new(:note, fn -> "" end)}
  end

  @impl true
  def handle_event("type", params, socket) do
    {:noreply, assign(socket, :note, params["note"] || socket.assigns.note)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <form
      id={@id}
      class="grid w-full max-w-sm gap-6"
      phx-change="type"
      phx-target={@myself}
      phx-submit="type"
    >
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.textarea
          id={"#{@id}-filled"}
          name="note"
          value={@note}
          variant="filled"
          resize="none"
          maxlength="80"
          counter
          class="max-h-40"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.textarea
          id={"#{@id}-underline"}
          name="more"
          size="sm"
          variant="underline"
          resize="vertical"
          placeholder="Write a note."
        />
      </div>
    </form>
    """
  end
end
```

### Kulia kwenda kushoto

Uandishi unaanzia kulia.

```elixir
defmodule MyAppWeb.TextareaRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Textarea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-note"}>{"ملاحظة"}</.label>
      <.textarea id={"#{@id}-note"} name="note_ar" placeholder="اكتب ملاحظتك" />
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Inatoa `<textarea>` asilia, kwa hiyo uhariri wa maandishi, ukaguzi wa tahajia, kubadilisha ukubwa na vitufe vya kivinjari vyote vinafanya kazi. Haitaji mtindo wa APG.

Umbo ni la shadcn: `min-h-16 w-full rounded-md border border-input bg-transparent px-3 py-2 shadow-xs`, lenye mpaka, pembe na nafasi sawa na `input`. Inakua pamoja na maandishi yake (`field-sizing-content`) kwenye vivinjari vinavyoliunga mkono (Chrome na Edge 123 na baadaye) na inabaki na `rows` zake kwingineko.

Ukiweka `field={@form[:bio]}`, id, jina na thamani vinatoka kwenye uga wa fomu. Uga ukiwa umetumika na una makosa, sehemu ya kuandika inapata `aria-invalid="true"` na mpaka wa rangi ya hatari. Ndani ya `<.field>` lebo, maelezo na maandishi ya kosa vinaunganishwa kwa ajili yako:

```heex
<.field :let={c} field={@form[:bio]} label="Wasifu">
  <.textarea {c} rows="4" />
</.field>
```

Sehemu ya kuandika peke yake inahitaji jina kwa teknolojia saidizi: `<.label for={id}>`, au `aria-label` kwenye sifa.

`variant` ni mwonekano wa umbo: `outline` (mpaka, wa kawaida), `filled` (usuli wa kijivu) au `underline` (mstari mmoja chini). `size` ni `sm`, `default` au `lg`. Majina ni yale yale kwenye `input`, `textarea`, `native_select`, `number_input`, `password_input` na `phone_input`, kwa hiyo sehemu za fomu moja zinaweza kufanana.

`counter` inaonyesha herufi ngapi zimetumika, chini ya umbo, kama "12 / 200" ukiweka `maxlength` na kama "12" bila hiyo. Seva ndiyo inayohesabu, kwa hiyo fomu inahitaji `phx-change`. Kuanzia sehemu tisa ya kumi za kikomo namba inakuwa nzito na iliyokolea zaidi. Maneno "herufi 12 kati ya 200" ni sehemu ya maelezo ya sehemu ya kuandika ikiwa ina `id`.

`resize` ni kile ambacho mtu anaweza kuburuta: `auto` inakiachia kivinjari, `vertical` ni urefu tu, `none` ni hakuna. Umbo linakua pamoja na maandishi yake hadi `max-h-*` unayoweka kwenye `class`.

Kitovu cha kibodi: uga wa maandishi unabaki na `outline-none` na unachora duara la ndani la 1.5 px kwa rangi kamili ya `--ring`, kama `input`, badala ya duara la shadcn la 3 px lenye uwazi wa nusu, ambalo halifikii utofautishaji wa 3:1 ambao WCAG inataka kwa kiashiria cha kitovu.

## Marejeo ya API

### `<.textarea>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | id ya kidhibiti. Ukiweka `field`, inachukuliwa kutoka kwenye uga. |
| `name` | `string` | `—` | jina ambalo kivinjari kinatuma. Ukiweka `field`, linatoka kwenye uga. |
| `value` | `any` | `—` | maandishi ya sasa. Ukiweka `field`, inatoka kwenye uga. |
| `field` | `Phoenix.HTML.FormField` | `—` | uga wa fomu, kama `@form[:bio]`. Unatoa id, jina, thamani na `aria-invalid`. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | mwonekano wa umbo: `outline` ina mpaka, `filled` ina usuli wa kijivu na `underline` ina mstari mmoja chini. Majina ni yale yale kwenye kila sehemu ya maandishi. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | urefu wa chini kabisa na nafasi ya ndani: `default`, `sm` au `lg`. |
| `resize` | `"auto" \| "vertical" \| "none"` | `"auto"` | kile ambacho mtu anaweza kuburuta: `auto` (kama kivinjari), `vertical` (urefu tu) au `none`. |
| `counter` | `boolean` | `false` | inaonyesha idadi ya herufi chini ya umbo, pamoja na `maxlength` ikiwepo. |
| `disabled` | `boolean` | `false` | inazima sehemu ya kuandika. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa baada ya madarasa ya msingi, kwa hiyo yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `textarea`: `rows`, `maxlength`, `placeholder`, `aria-*` (kama `aria-describedby`), `phx-*`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Vitufe vya kuhariri maandishi vya kivinjari vinatumika.
