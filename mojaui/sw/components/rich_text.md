# Rich Text

Kihariri cha maandishi chenye vichwa, orodha, viungo, picha, jedwali, menyu ya / na kutaja watu, na sehemu inayoonyesha kilichoandikwa.

```elixir
defmodule MyAppWeb.RichTextBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.RichText

  alias MojaUI.RichText

  def mount(socket), do: {:ok, assign(socket, form: note(body()), saved: nil)}

  def handle_event("validate", %{"note" => params}, socket),
    do: {:noreply, assign(socket, :form, note(RichText.cast(params["body"])))}

  def handle_event("save", %{"note" => params}, socket) do
    body = RichText.cast(params["body"])
    {:noreply, assign(socket, form: note(body), saved: body)}
  end

  defp note(body), do: to_form(%{"body" => body}, as: "note", id: "rich-basic")

  defp body do
    %{
      "type" => "doc",
      "content" => [
        heading("Before we open"),
        line([
          text("The doors open at eight." <> " "),
          text("Everyone comes at half past seven.", ["bold"])
        ]),
        %{
          "type" => "taskList",
          "content" => [
            task("Turn on the lights", true),
            task("Count the cash", false)
          ]
        }
      ]
    }
  end

  defp heading(words),
    do: %{"type" => "heading", "attrs" => %{"level" => 2}, "content" => [text(words)]}

  defp line(content), do: %{"type" => "paragraph", "content" => content}

  defp task(words, done),
    do: %{
      "type" => "taskItem",
      "attrs" => %{"checked" => done},
      "content" => [line([text(words)])]
    }

  defp text(words, marks \\ []),
    do: %{"type" => "text", "text" => words, "marks" => for(mark <- marks, do: %{"type" => mark})}

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-6">
      <.form
        for={@form}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.field :let={c} field={@form[:body]} label="Note for the team">
          <.rich_text
            {c}
            placeholder="Write something, or type / for the parts…"
            content_class="min-h-48"
          />
        </.field>
        <.button type="submit" class="justify-self-start">Save</.button>
      </.form>
      <section
        :if={@saved}
        id={"#{@id}-saved"}
        aria-label="Saved"
        class="rounded-md border p-4"
      >
        <.rich_text_content value={@saved} />
      </section>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add rich_text
```

## Matumizi

```heex
<.rich_text id="note" name="note" label="Ujumbe" />
```

Fomu inatuma maandishi kama hati. Isome kwa `MojaUI.RichText.cast/1`, inayobakiza kinachoruhusiwa tu, na uhifadhi jibu lake. Kisha ionyeshe popote, bila JavaScript:

```heex
<.rich_text_content value={%{"type" => "doc", "content" => []}}>Bado hakuna kitu</.rich_text_content>
```

Chagua zana kulingana na mahali. Maoni yanahitaji chache, na kisichokuwa kwenye orodha hakiwezi kuandikwa wala kubandikwa:

```heex
<.rich_text id="comment" name="comment" label="Maoni" tools={~w(bold italic link)} limit={500} counter />
```

## Ufikivu

Upau wa zana ni kituo kimoja cha `Tab`, na `Alt+F10` inakupeleka hapo kutoka kwenye maandishi. Kwenye orodha au jedwali `Tab` ina kazi yake: bonyeza `Escape` kwanza ili itoke kwenye kihariri.

## Mifano

### Kutaja watu

Andika @ na jina. Seva inatafuta watu unapoandika.

```elixir
defmodule MyAppWeb.RichTextMentions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RichText

  alias MojaUI.RichText

  @people [
    {"amina", "Amina Said"},
    {"baraka", "Baraka John"},
    {"chausiku", "Chausiku Ally"},
    {"daudi", "Daudi Peter"},
    {"eshe", "Eshe Omari"},
    {"faraji", "Faraji Musa"},
    {"goma", "Goma Hassan"},
    {"hadija", "Hadija Rajabu"}
  ]

  def mount(socket), do: {:ok, assign(socket, people: [], told: [])}

  def handle_event("people", %{"query" => query}, socket) do
    query = String.downcase(query)

    found =
      for {id, name} <- @people, String.contains?(String.downcase(name), query) do
        %{id: id, label: name, description: role(id)}
      end

    {:noreply, assign(socket, :people, Enum.take(found, 5))}
  end

  def handle_event("change", %{"message" => message}, socket) do
    names = Map.new(@people)
    told = for id <- RichText.mentions(message), name = names[id], do: name
    {:noreply, assign(socket, :told, told)}
  end

  defp role(id) when id in ~w(amina daudi hadija), do: "Shop"
  defp role(_id), do: "Office"

  def render(assigns) do
    ~H"""
    <form id={@id} phx-change="change" phx-target={@myself} class="grid w-full max-w-lg gap-3">
      <.rich_text
        id={"#{@id}-message"}
        name="message"
        label="Message"
        placeholder="Type @ to tell someone…"
        tools={~w(bold italic | bullets tasks)}
        mentions={@people}
        on_mention="people"
        target={@myself}
        debounce="100"
      />
      <p id={"#{@id}-told"} role="status" class="text-sm text-muted-foreground">
        {if @told == [],
          do: "Nobody is told yet.",
          else: gettext("Will be told: %{names}", names: Enum.join(@told, ", "))}
      </p>
    </form>
    """
  end
end
```

### Zana juu ya ulichochagua

Maandishi tu. Chagua maneno na zana zitaonekana.

```elixir
defmodule MyAppWeb.RichTextFloating do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RichText

  def render(assigns) do
    assigns =
      assign(
        assigns,
        :value,
        MojaUI.RichText.from_text(
          "The market is busiest on Saturday morning. Come early, bring a basket, and ask for the price twice."
        )
      )

    ~H"""
    <div id={@id} class="w-full max-w-lg pt-12">
      <.rich_text
        id={"#{@id}-story"}
        name="story"
        label="Story"
        value={@value}
        variant="plain"
        toolbar="floating"
        tools={~w(block | bold italic underline highlight link)}
      />
    </div>
    """
  end
end
```

### Picha

Chagua picha, ibandike au iburute hapa. Ukurasa huu hauhifadhi faili, kwa hiyo unaonyesha picha ya mfano badala ya yako.

```elixir
defmodule MyAppWeb.RichTextPictures do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RichText

  # The site keeps no file of a visitor: this one stands in its place.
  @sample "/images/blocks/dashboard_simple-light.webp"

  def mount(socket) do
    {:ok,
     allow_upload(socket, :pictures,
       accept: ~w(.png .jpg .jpeg .webp),
       max_file_size: 5_000_000,
       auto_upload: true,
       progress: &stored/3
     )}
  end

  def handle_event("change", _params, socket), do: {:noreply, socket}

  defp stored(:pictures, entry, socket) do
    if entry.done? do
      # An app copies the file to its storage here, and gives the address of the copy.
      url = consume_uploaded_entry(socket, entry, fn _file -> {:ok, @sample} end)

      {:noreply,
       MojaUI.RichText.put_image(socket, "#{socket.assigns.id}-report", url, entry.client_name)}
    else
      {:noreply, socket}
    end
  end

  def render(assigns) do
    ~H"""
    <form id={@id} phx-change="change" phx-target={@myself} class="w-full max-w-lg">
      <.rich_text
        id={"#{@id}-report"}
        name="report"
        label="Report"
        placeholder="Write the report, and drop a picture in…"
        tools={~w(bold italic | bullets image)}
        upload={@uploads.pictures}
        variant="filled"
        content_class="min-h-40"
      />
    </form>
    """
  end
end
```

### Maoni moja

Zana chache na kikomo. Kisichokuwa kwenye upau wa zana hakiwezi kuandikwa wala kubandikwa.

```elixir
defmodule MyAppWeb.RichTextComment do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.RichText

  alias MojaUI.RichText

  def mount(socket) do
    first = RichText.from_text("The new shelves came this morning.")
    {:ok, assign(socket, comments: [{1, first}])}
  end

  def handle_event("send", %{"body" => body}, socket) do
    if RichText.empty?(body) do
      {:noreply, socket}
    else
      comments = socket.assigns.comments
      comments = comments ++ [{length(comments) + 1, RichText.cast(body)}]

      {:noreply,
       socket |> assign(:comments, comments) |> RichText.put("#{socket.assigns.id}-body", nil)}
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-4">
      <ul id={"#{@id}-list"} aria-label="Comments" class="grid gap-2">
        <li :for={{n, body} <- @comments} id={"#{@id}-#{n}"} class="rounded-md bg-muted px-3 py-2">
          <.rich_text_content value={body} />
        </li>
      </ul>
      <form id={"#{@id}-form"} phx-submit="send" phx-target={@myself}>
        <.rich_text
          id={"#{@id}-body"}
          name="body"
          label="Comment"
          placeholder="Write a comment…"
          tools={~w(bold italic link | bullets)}
          slash={false}
          limit={200}
          counter
          content_class="min-h-20"
        >
          <:actions>
            <.button type="submit" size="sm">Send</.button>
          </:actions>
        </.rich_text>
      </form>
    </div>
    """
  end
end
```

### Mionekano

`variant` ni `outline`, `filled` au `plain`, na `tools` ni chaguo lako.

```elixir
defmodule MyAppWeb.RichTextLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RichText

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-6">
      <.rich_text
        :for={
          {variant, label, tools} <- [
            {"outline", "Outline", ~w(block | bold italic | bullets numbers)},
            {"filled", "Filled", ~w(bold italic strike | quote code)},
            {"plain", "Plain", ~w(bold italic | start center end)}
          ]
        }
        id={"#{@id}-#{variant}"}
        name={variant}
        label={label}
        placeholder={label}
        variant={variant}
        tools={tools}
        content_class="min-h-20"
      />
      <.rich_text
        id={"#{@id}-disabled"}
        name="disabled"
        label="Disabled"
        value={MojaUI.RichText.from_text("This text cannot be changed.")}
        tools={~w(bold italic link)}
        content_class="min-h-0"
        disabled
      />
    </div>
    """
  end
end
```

### Kuonyesha tu

`rich_text_content` huandika lebo kwenye seva: haihitaji JavaScript na hulinda kila maandishi.

```elixir
defmodule MyAppWeb.RichTextShow do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.RichText

  defp body do
    %{
      "type" => "doc",
      "content" => [
        node("heading", [text("Delivery")], %{"level" => 2}),
        node("paragraph", [
          text("The lorry leaves at noon." <> " "),
          text("Load it before.", [%{"type" => "highlight"}])
        ]),
        node("orderedList", [
          item("Check the list"),
          item("Weigh the sacks"),
          item("Close the doors")
        ]),
        node("blockquote", [
          node("paragraph", [text("A sack that is open does not travel.")])
        ]),
        node("table", [
          node("tableRow", [
            cell("tableHeader", "Item"),
            cell("tableHeader", "Quantity")
          ]),
          node("tableRow", [
            cell("tableCell", "Rice"),
            cell("tableCell", "24")
          ]),
          node("tableRow", [
            cell("tableCell", "Beans"),
            cell("tableCell", "12")
          ])
        ])
      ]
    }
  end

  defp node(type, content, attrs \\ %{}),
    do: %{"type" => type, "attrs" => attrs, "content" => content}

  defp item(words), do: node("listItem", [node("paragraph", [text(words)])])
  defp cell(type, words), do: node(type, [node("paragraph", [text(words)])])
  defp text(words, marks \\ []), do: %{"type" => "text", "text" => words, "marks" => marks}

  def render(assigns) do
    assigns = assign(assigns, :body, body())

    ~H"""
    <article id={@id} class="w-full max-w-lg">
      <.rich_text_content value={@body} />
    </article>
    """
  end
end
```

## Kuhusu

Thamani ni hati ambayo `MojaUI.RichText` inaisoma, si HTML. Ndani ya fomu kihariri ni sehemu kama nyingine yoyote na kinatuma hati kama JSON:

```heex
<.form for={@form} phx-change="validate" phx-submit="save">
  <.rich_text field={@form[:body]} label="Ujumbe" />
</.form>

<.rich_text_content value={@note.body} />
```

```elixir
def handle_event("save", %{"note" => params}, socket) do
  body = MojaUI.RichText.cast(params["body"])
  …
end
```

`cast/1` inabakiza tu sehemu ambazo kihariri kinazo, kwa hiyo hifadhi jibu lake na si maandishi ya kivinjari. Safu wima ya aina `:map` inatosha. Kihariri kitupu kinatuma maandishi matupu.

Ndani yake kuna Tiptap (MIT), karibu kB 160 ikibanwa. `mix moja_ui.add` inaandika import yake. Acha esbuild igawe faili yako (`--splitting --format=esm`), na itapakuliwa kihariri cha kwanza kinapokuwa kwenye ukurasa. Kabla ya hapo, na bila JavaScript, maandishi yanaonekana lakini hayabadiliki.

### Zana

`tools` ni orodha ya kilichomo kwenye upau wa zana, kwa mpangilio wako, na `"|"` kati ya makundi:

```heex
<.rich_text … tools={~w(bold italic link | bullets numbers)} />
```

Majina: `undo`, `redo`, `block` (maandishi au kichwa), `bold`, `italic`, `underline`, `strike`, `highlight`, `code`, `link`, `image`, `table`, `bullets`, `numbers`, `tasks`, `quote`, `code_block`, `rule`, `start`, `center` na `end`. Kisichokuwa kwenye orodha hakiwezi kuandikwa wala kubandikwa.

`toolbar` ni `top`, `floating` (juu ya ulichochagua) au `none`. Kuandika kunafanya kazi kwa zote tatu: `# ` huanza kichwa, `- ` orodha, `[] ` kazi, `> ` nukuu, na `**nzito**` ni nzito. `/` mwanzoni mwa mstari hufungua orodha ya sehemu, isipokuwa `slash={false}`.

### Watu

Ukiwa na `mentions`, orodha ya `%{id: …, label: …}` (na `description` ukipenda), `@` hufungua orodha yao. Kwa watu wengi jibu `on_mention`: inatuma `query`, nawe unaweka waliopatikana. `MojaUI.RichText.mentions/1` inatoa id za waliotajwa.

### Picha

`image` inauliza anwani. Ukiwa na `upload` ya LiveView, mtu anaweza pia kuchagua faili, kubandika picha au kuiburuta. Unahifadhi faili na kusema ilipo:

```elixir
{:noreply, MojaUI.RichText.put_image(socket, "note_body", url, entry.client_name)}
```

### Thamani

Kile seva inachoweka baadaye kinachukua nafasi ya kilichomo. Jibu la `phx-change` linalorudia kilichoandikwa halibadilishi kitu, kwa hiyo hakuna kinachoruka mtu anapoandika. Kuweka maandishi kwa hali yoyote, kama kwenye fomu isiyofuata mabadiliko:

```elixir
{:noreply, MojaUI.RichText.put(socket, "comment_body", nil)}
```

## Marejeo ya API

### `<.rich_text>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `—` | inahitajika bila `field`. Maandishi yenyewe yana id `ID-text`. |
| `name` | `string` | `—` | jina kwenye fomu. Kwa `field`, linatoka kwake. |
| `value` | `any` | `—` | hati: map, au maandishi ya JSON. Kwa `field`, inatoka kwake. |
| `field` | `Phoenix.HTML.FormField` | `—` | sehemu ya fomu, kama `@form[:body]`. Inatoa id, jina, thamani na `aria-invalid`. |
| `label` | `string` | `nil` | jina la kisoma skrini. Ndani ya `<.field>` lebo inayoonekana inatosha: iache. |
| `placeholder` | `string` | `nil` | huonekana kabla ya kitu kuandikwa. |
| `tools` | `list` | `["undo", "redo", "\|", "block", "\|", "bold", "italic", "underline", "strike", "highlight", "code", "\|", "link", "image", "table", "\|", "bullets", "numbers", "tasks", "quote", "code_block", "rule", "\|", "start", "center", "end"]` | kilichomo kwenye upau wa zana na maandishi yanachoweza kuwa nacho, kwa mpangilio huu; `"\|"` huanza kundi. |
| `toolbar` | `"top" \| "floating" \| "none"` | `"top"` | `top`, `floating` au `none`. |
| `slash` | `boolean` | `true` | `/` mwanzoni mwa mstari hufungua orodha ya sehemu. |
| `mentions` | `list` | `nil` | watu ambao `@` inawatoa: map zenye `id`, `label` na, ukipenda, `description`. |
| `on_mention` | `any` | `nil` | jina la tukio au `%JS{}`. Inatuma `query` mtu anapoandika baada ya `@`; weka `mentions`. |
| `upload` | `any` | `nil` | `@uploads.name`, kwa picha kutoka kwenye faili, ubao wa kunakili au kuburuta. |
| `limit` | `integer` | `nil` | maandishi yanaweza kuwa na herufi ngapi. |
| `counter` | `boolean` | `false` | inaonyesha idadi ya herufi chini ya maandishi. |
| `variant` | `"outline" \| "filled" \| "plain"` | `"outline"` | mwonekano: `outline`, `filled` au `plain`. |
| `disabled` | `boolean` | `false` | imezimwa. |
| `debounce` | `any` | `"300"` | `phx-debounce` ya sehemu. |
| `target` | `any` | `nil` | `phx-target` ya `on_mention`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `content_class` | `any` | `nil` | kwa maandishi: `min-h-60`, au `max-h-80 overflow-y-auto` ili yasogee ndani. |
| `rest` | `global` | `—` | `aria-describedby` inaenda kwenye maandishi, na nyingine zote kwenye mzizi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `actions` |  | vitufe mwishoni mwa mstari wa chini, kama "Tuma". |

### `<.rich_text_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `any` | `—` | hati: map, au maandishi ya JSON. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine za HTML. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | badala ya maandishi matupu. |

## Kibodi

Mtindo: Toolbar

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhama kutoka upau wa zana hadi kwenye maandishi na sehemu inayofuata. Kwenye orodha husogeza kipengee ndani, kwenye jedwali huenda kisanduku kinachofuata |
| `ArrowLeft`, `ArrowRight` | Kwenye upau wa zana, huhama kati ya zana |
| `Home`, `End` | Kwenye upau wa zana, huenda zana ya kwanza au ya mwisho |
| `Control+B`, `Control+I`, `Control+U` | Nzito, mlazo, mstari chini |
| `Control+K` | Hufungua sehemu ya kiungo |
| `Control+Z`, `Control+Shift+Z` | Tendua na tenda tena |
| `Alt+F10` | Huhama kutoka maandishi hadi upau wa zana |
| `/`, `@` | Hufungua orodha ya sehemu, na ya watu |
| `ArrowUp`, `ArrowDown`, `Enter` | Kwenye orodha hiyo, huhama na kuchagua |
| `Escape` | Hufunga orodha au sehemu ya kiungo; kwenye upau wa zana hurudi kwenye maandishi. Kwenye orodha au jedwali, `Tab` inayofuata hutoka kwenye kihariri |
