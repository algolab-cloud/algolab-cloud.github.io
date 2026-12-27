# Prompt Input

Sehemu ya kumwandikia msaidizi: Enter hutuma, hukua pamoja na maandishi, na kitufe cha kutuma husimamisha jibu.

```elixir
defmodule MyAppWeb.PromptInputDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, busy: false, turn: 0, said: nil, web: false)}

  # The answer is there, unless it was stopped or another one is on its way.
  @impl true
  def update(%{answered: turn}, %{assigns: %{turn: turn, busy: true}} = socket),
    do: {:ok, assign(socket, busy: false, said: "The answer is ready.")}

  def update(%{answered: _late}, socket), do: {:ok, socket}
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("ask", %{"prompt" => text}, socket) do
    turn = socket.assigns.turn + 1
    send_update_after(socket.assigns.myself, [answered: turn], 4000)
    said = gettext("Sent: %{text}", text: text)
    {:noreply, assign(socket, busy: true, turn: turn, said: said)}
  end

  def handle_event("web", _params, socket), do: {:noreply, update(socket, :web, &(!&1))}

  def handle_event("stop", _params, socket),
    do:
      {:noreply,
       assign(socket, busy: false, said: "The answer was stopped.")}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-3">
      <.prompt_input
        id={"#{@id}-ask"}
        on_submit="ask"
        on_stop="stop"
        target={@myself}
        busy={@busy}
        placeholder="Ask for a report, a letter, a list…"
      >
        <:tools>
          <.input_group_button
            size="sm"
            class="aria-pressed:bg-accent aria-pressed:text-accent-foreground"
            aria-pressed={to_string(@web)}
            phx-click="web"
            phx-target={@myself}
          >
            <.icon name="globe" />Search the web
          </.input_group_button>
        </:tools>
      </.prompt_input>
      <p role="status" class="min-h-5 text-sm wrap-break-word text-muted-foreground">{@said}</p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add prompt_input
```

## Matumizi

```heex
<.prompt_input id="ask" on_submit="ask" on_stop="stop" busy={@answering}>
  <:tools>
    <.input_group_button aria-label="Ongeza faili" size="icon-sm">
      <.icon name="paperclip" />
    </.input_group_button>
  </:tools>
</.prompt_input>
```

```elixir
def handle_event("ask", %{"prompt" => text}, socket) do
  # Anzisha jibu, kisha rudi mara moja.
  {:noreply, assign(socket, answering: true)}
end
```

Ondoa `busy` jibu likiwa tayari. Kagua urefu wa maandishi kwenye seva: sehemu yenyewe haina kikomo.

## Muundo

```text
prompt_input
├── header (faili, maelezo)
├── maandishi
└── tools pamoja na kitufe
```

## Ufikikaji

Sehemu na kitufe vina majina kwa lugha ya ukurasa. Kitufe cha kutuma kikigeuka kuwa cha kusimamisha bado ni kitufe kile kile, kwa hiyo kitovu hubaki hapo. Kinachokuja na kuondoka kabla tu ya sehemu, kama mapendekezo, kifichwe badala ya kuondolewa: la sivyo kivinjari huihamisha sehemu, na kitovu hupotea. Sema katika `role="status"` yako mwenyewe jibu likiwa tayari.

## Mifano

### Pamoja na faili

Upakiaji halisi wa LiveView: chagua faili au zidondoshe kwenye sehemu ya kuandikia. Zinaweza kutumwa bila maandishi.

```elixir
defmodule MyAppWeb.PromptInputFiles do
  use MyAppWeb, :live_component
  import MojaUI.CN

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket) do
    {:ok,
     socket
     |> assign(sent: nil)
     |> allow_upload(:files,
       accept: ~w(.png .jpg .jpeg .txt .pdf),
       max_entries: 3,
       max_file_size: 200_000,
       auto_upload: true
     )}
  end

  @impl true
  def handle_event("change", _params, socket), do: {:noreply, socket}

  def handle_event("remove", %{"ref" => ref}, socket),
    do: {:noreply, cancel_upload(socket, :files, ref)}

  def handle_event("ask", _params, socket) do
    # Keep the files where your app keeps them; the example drops them.
    names =
      consume_uploaded_entries(socket, :files, fn _file, entry -> {:ok, entry.client_name} end)

    sent =
      if names == [],
        do: "Sent without files.",
        else: gettext("Sent with %{files}.", files: Enum.join(names, ", "))

    {:noreply, assign(socket, sent: sent)}
  end

  defp note(upload, entry) do
    case upload_errors(upload, entry) do
      [] when entry.done? -> "Ready"
      [] -> "#{entry.progress}%"
      [:too_large | _] -> "The file is larger than 200 KB"
      _ -> "This kind of file is not allowed"
    end
  end

  defp state(upload, entry) do
    cond do
      upload_errors(upload, entry) != [] -> "error"
      entry.done? -> "done"
      true -> "uploading"
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-3">
      <.prompt_input
        id={"#{@id}-ask"}
        on_submit="ask"
        on_change="change"
        target={@myself}
        allow_empty={@uploads.files.entries != []}
        phx-drop-target={@uploads.files.ref}
      >
        <:header :if={@uploads.files.entries != []}>
          <.attachment
            :for={entry <- @uploads.files.entries}
            id={"#{@id}-file-#{entry.ref}"}
            size="xs"
            state={state(@uploads.files, entry)}
          >
            <.attachment_media><.icon name="file-text" /></.attachment_media>
            <.attachment_content>
              <.attachment_title>{entry.client_name}</.attachment_title>
              <.attachment_description>{note(@uploads.files, entry)}</.attachment_description>
            </.attachment_content>
            <.attachment_actions>
              <.attachment_action
                label={gettext("Remove %{name}", name: entry.client_name)}
                phx-click="remove"
                phx-value-ref={entry.ref}
                phx-target={@myself}
              >
                <.icon name="x" />
              </.attachment_action>
            </.attachment_actions>
          </.attachment>
        </:header>
        <:tools>
          <.live_file_input upload={@uploads.files} class="peer sr-only" />
          <label
            for={@uploads.files.ref}
            class={
              cn([
                button_variants(variant: "ghost", size: "icon-sm"),
                "cursor-pointer peer-focus-visible:outline-2 peer-focus-visible:outline-offset-2 peer-focus-visible:outline-ring"
              ])
            }
          >
            <.icon name="paperclip" />
            <span class="sr-only">Add files</span>
          </label>
        </:tools>
      </.prompt_input>
      <p role="status" class="min-h-5 text-sm wrap-break-word text-muted-foreground">
        {if upload_errors(@uploads.files) == [],
          do: @sent,
          else: "Three files at most."}
      </p>
    </div>
    """
  end
end
```

### Kubadilisha ujumbe

`value` hurudisha ujumbe wa awali kwenye sehemu ya kuandikia.

```elixir
defmodule MyAppWeb.PromptInputEdit do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket) do
    {:ok, assign(socket, message: "Order 20 bags of cement", editing: nil)}
  end

  @impl true
  def handle_event("edit", _params, socket),
    do: {:noreply, assign(socket, editing: socket.assigns.message)}

  def handle_event("ask", %{"prompt" => text}, socket),
    do: {:noreply, assign(socket, message: text, editing: nil)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-4">
      <.message align="end">
        <.message_content>
          <.bubble variant="muted">
            <.bubble_content id={"#{@id}-message"}>{@message}</.bubble_content>
          </.bubble>
          <.message_footer class="px-0">
            <.button
              variant="ghost"
              size="icon-sm"
              label="Change this message"
              phx-click={JS.push("edit") |> JS.focus(to: "##{@id}-ask-text")}
              phx-target={@myself}
            >
              <.icon name="pencil" />
            </.button>
          </.message_footer>
        </.message_content>
      </.message>
      <.prompt_input id={"#{@id}-ask"} on_submit="ask" target={@myself} value={@editing} />
    </div>
    """
  end
end
```

### Sehemu ya fomu yenye kikomo

`field` hutoa jina na makosa. Seva huhesabu unapoandika.

```elixir
defmodule MyAppWeb.PromptInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.PromptInput

  @limit 80

  @impl true
  def mount(socket), do: {:ok, assign(socket, form: ask_form(%{}), sent: false)}

  defp ask_form(params) do
    errors =
      if String.length(params["question"] || "") > @limit,
        do: [question: {"too long", []}],
        else: []

    to_form(params, as: :chat, errors: errors)
  end

  @impl true
  def handle_event("change", %{"chat" => params}, socket),
    do: {:noreply, assign(socket, form: ask_form(params), sent: false)}

  def handle_event("ask", %{"chat" => params}, socket) do
    case ask_form(params) do
      %{errors: []} -> {:noreply, assign(socket, form: ask_form(%{}), sent: true)}
      form -> {:noreply, assign(socket, form: form)}
    end
  end

  @impl true
  def render(assigns) do
    text = assigns.form[:question].value || ""
    assigns = assign(assigns, left: @limit - String.length(text))

    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-2">
      <.prompt_input
        id={"#{@id}-ask"}
        field={@form[:question]}
        on_submit="ask"
        on_change="change"
        target={@myself}
        placeholder="A short question"
      />
      <p
        id={"#{@id}-left"}
        role="status"
        class={["text-sm", if(@left < 0, do: "text-destructive", else: "text-muted-foreground")]}
      >
        {cond do
          @sent -> "Sent."
          @left < 0 -> gettext("Too long by %{count}", count: -@left)
          @left <= 20 -> gettext("%{count} left", count: @left)
          true -> "Up to 80 characters"
        end}
      </p>
    </div>
    """
  end
end
```

### Ina kazi, na imefungwa

Yenye kazi na kitufe cha kusimamisha, yenye kazi bila kitufe hicho, na iliyofungwa.

```elixir
defmodule MyAppWeb.PromptInputStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def handle_event(_event, _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-4">
      <.prompt_input
        id={"#{@id}-stop"}
        on_submit="ask"
        on_stop="stop"
        target={@myself}
        busy
        label="Message, can be stopped"
      />
      <.prompt_input
        id={"#{@id}-wait"}
        on_submit="ask"
        target={@myself}
        busy
        label="Message, must wait"
      />
      <.prompt_input
        id={"#{@id}-closed"}
        on_submit="ask"
        target={@myself}
        disabled
        label="Message, closed"
        placeholder="This conversation is closed"
      />
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Zana na kitufe hubadilisha upande pamoja na ukurasa.

```elixir
defmodule MyAppWeb.PromptInputRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def handle_event("ask", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-lg">
      <.prompt_input
        id={"#{@id}-ask"}
        on_submit="ask"
        target={@myself}
        label="رسالة"
        placeholder="اكتب رسالة…"
        send_label="إرسال"
      >
        <:tools>
          <.input_group_button size="icon-sm" label="إضافة ملف"><.icon name="paperclip" /></.input_group_button>
        </:tools>
      </.prompt_input>
    </div>
    """
  end
end
```

## Kuhusu

HTML pamoja na hook iliyo ndani ya kijenzi (`phx-hook=".PromptInput"`), bila UI SDK. Ni fomu
inayozunguka `input_group`: maandishi, safu ya zana chini yake, na kitufe.

```heex
<.prompt_input id="ask" on_submit="ask" on_stop="stop" busy={@answering} />
```

`on_submit` hupokea fomu: `%{"prompt" => text}`, chini ya `name` ukiiweka. Maandishi ya nafasi
tupu hayatumwi.

Jibu likiwa njiani, weka `busy`. Pamoja na `on_stop`, kitufe cha kutuma huwa cha kusimamisha;
bila hiyo huzimwa. Mtu anaweza kuendelea kuandika: `Enter` haitumi kitu hadi `busy` iishe, na
maandishi hubaki.

Maandishi ni ya kivinjari. Sehemu husafishwa seva ikishayapokea, si kabla: muunganisho
ukikatika njiani, bado yapo. Sasisho la seva au muunganisho mpya haubadilishi kinachoandikwa.
`value` huweka maandishi kwenye sehemu, kama ujumbe wa awali wa kubadilisha, pale `value`
inapobadilika.

`tools` ni safu iliyo kando ya kitufe: kitufe cha kuongeza faili, menyu ya modeli. `header`
iko juu ya maandishi, kwa faili zilizoongezwa. Zote ziko ndani ya fomu, kwa hiyo
`live_file_input` hufanya kazi hapo; inahitaji `on_change`. Weka `allow_empty` kukiwa na faili,
ili zitumwe bila maandishi.

## Marejeo ya API

### `<.prompt_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Lazima usipoweka `field`. Ni id ya fomu; sehemu ya kuandika ni `<id>-text`. |
| `field` | `Phoenix.HTML.FormField` | `—` | Uga wa fomu. Hutoa jina, thamani na hali ya makosa. |
| `name` | `string` | `—` | Jina ambalo maandishi hutumwa nalo. `prompt`, au la uga. |
| `value` | `string` | `—` | Huweka maandishi haya kwenye sehemu yanapobadilika. Baada ya hapo ni ya kivinjari. |
| `placeholder` | `string` | `nil` | Huonekana sehemu ikiwa tupu. Kwa kawaida ni "Andika ujumbe…". |
| `label` | `string` | `nil` | Jina la sehemu kwa kisoma skrini. Kwa kawaida ni "Ujumbe". |
| `on_submit` (Inahitajika) | `any` | `—` | Jina la tukio au `%JS{}`, kama `phx-submit`; hupokea fomu. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`, kama `phx-change`. `live_file_input` iliyo ndani inaihitaji. |
| `on_stop` | `any` | `nil` | Jina la tukio au `%JS{}` la kusimamisha jibu. Bila hiyo hakuna kitufe cha kusimamisha. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `busy` | `boolean` | `false` | Msaidizi anafanya kazi: hakuna kinachoweza kutumwa. |
| `disabled` | `boolean` | `false` | Hakuna kinachoweza kuandikwa wala kutumwa. |
| `allow_empty` | `boolean` | `false` | Huruhusu kutuma bila maandishi, kama kukiwa na faili. |
| `rows` | `integer` | `2` | Mistari ya kuanzia. Hukua pamoja na maandishi. |
| `send_label` | `string` | `nil` | Jina la kitufe cha kutuma. Kwa kawaida ni "Tuma". |
| `stop_label` | `string` | `nil` | Jina la kitufe cha kusimamisha. Kwa kawaida ni "Simamisha". |
| `class` | `any` | `nil` | Huunganishwa kwenye fremu, yaani `input_group`. |
| `rest` | `global` | `—` | Huwekwa kwenye `<form>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `header` |  | Juu ya maandishi, kama faili zilizoongezwa. |
| `tools` |  | Kando ya kitufe: `input_group_button` na menyu. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Enter` | Hutuma maandishi. Kwenye kibodi ya skrini ya kugusa ni mstari mpya |
| `Shift+Enter` | Mstari mpya |
| `Tab` | Husogea hadi kwenye zana na kitufe |
