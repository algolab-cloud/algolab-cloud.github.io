# Attachment

Faili, picha au kiungo kilichoambatishwa kwenye ujumbe au fomu, chenye saizi, mwelekeo na hali yake: tupu, inapakiwa, inachakatwa, hitilafu au imekamilika.

```elixir
defmodule MyAppWeb.AttachmentDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Spinner

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3 p-6">
      <.attachment class="w-full">
        <.attachment_media><.icon name="file-text" /></.attachment_media>
        <.attachment_content>
          <.attachment_title>{"site-survey.pdf"}</.attachment_title>
          <.attachment_description>{"2.4 MB"}</.attachment_description>
        </.attachment_content>
        <.attachment_actions>
          <.attachment_action label="Remove site-survey.pdf">
            <.icon name="x" />
          </.attachment_action>
        </.attachment_actions>
      </.attachment>
      <.attachment class="w-full">
        <.attachment_media><.icon name="image" /></.attachment_media>
        <.attachment_content>
          <.attachment_title>{"entrance-photo.jpg"}</.attachment_title>
          <.attachment_description>{"860 KB"}</.attachment_description>
        </.attachment_content>
        <.attachment_actions>
          <.attachment_action label="Remove entrance-photo.jpg">
            <.icon name="x" />
          </.attachment_action>
        </.attachment_actions>
      </.attachment>
      <.attachment state="uploading" class="w-full">
        <.attachment_media><.spinner /></.attachment_media>
        <.attachment_content>
          <.attachment_title>{"quote-march.xlsx"}</.attachment_title>
          <.attachment_description>Uploading, 64%</.attachment_description>
        </.attachment_content>
        <.attachment_actions>
          <.attachment_action label="Cancel the upload">
            <.icon name="x" />
          </.attachment_action>
        </.attachment_actions>
      </.attachment>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add attachment
```

## Matumizi

```heex
<.attachment>
  <.attachment_media><.icon name="file-text" /></.attachment_media>
  <.attachment_content>
    <.attachment_title>report.pdf</.attachment_title>
    <.attachment_description>1.2 MB</.attachment_description>
  </.attachment_content>
</.attachment>
```

`state` ni `idle`, `uploading`, `processing`, `error` au `done`.

## Muundo

```text
attachment_group
└─ attachment
   ├─ attachment_media
   ├─ attachment_content
   │  ├─ attachment_title
   │  └─ attachment_description
   ├─ attachment_actions
   │  └─ attachment_action
   └─ attachment_trigger
```

Weka sehemu unazohitaji tu.

## Ufikikaji

Ipe kila `attachment_action` yenye ikoni tu na kila `attachment_trigger` `label`. Ipe `attachment_group` jina kwa `aria-label`: inapokea kitovu cha kibodi ili isogezwe. Taja kosa kwa maneno, si kwa mpaka mwekundu peke yake.

## Mifano

### Picha

variant="image" huonyesha picha yenyewe, kama kigae juu ya jina lake.

```elixir
defmodule MyAppWeb.AttachmentImage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Attachment

  # A small landscape drawn here, so the example needs no network.
  defp scene(hue) do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 120">| <>
        ~s|<rect width="160" height="120" fill="hsl(#{hue} 40% 82%)"/>| <>
        ~s|<circle cx="118" cy="34" r="16" fill="hsl(#{hue} 60% 94%)"/>| <>
        ~s|<path d="M0 120 52 52l34 44 22-26 52 50z" fill="hsl(#{hue} 28% 42%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full min-w-0 p-6">
      <.attachment_group aria-label="Photos">
        <.attachment
          :for={{name, hue} <- [{"hill.jpg", 205}, {"farm.jpg", 140}, {"sunset.jpg", 30}]}
          orientation="vertical"
        >
          <.attachment_media variant="image"><img src={scene(hue)} alt="" /></.attachment_media>
          <.attachment_content>
            <.attachment_title>{name}</.attachment_title>
            <.attachment_description>{"JPG"}</.attachment_description>
          </.attachment_content>
          <.attachment_trigger label={gettext("Open %{name}", name: name)} />
        </.attachment>
      </.attachment_group>
    </div>
    """
  end
end
```

### Hali, saizi na mwelekeo

Kila hali ya faili, ukubwa wote mitatu na umbo la kigae kwenye skrini moja.

```elixir
defmodule MyAppWeb.AttachmentStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Spinner

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xl flex-col gap-6 p-6">
      <div class="flex flex-col items-start gap-3">
        <.attachment state="idle">
          <.attachment_media><.icon name="plus" /></.attachment_media>
          <.attachment_content>
            <.attachment_title>Add a file</.attachment_title>
            <.attachment_description>
              Drop it here
            </.attachment_description>
          </.attachment_content>
          <.attachment_trigger label="Add a file" />
        </.attachment>
        <.attachment state="uploading">
          <.attachment_media><.spinner /></.attachment_media>
          <.attachment_content>
            <.attachment_title>{"budget-2027.pdf"}</.attachment_title>
            <.attachment_description>{"42%"}</.attachment_description>
          </.attachment_content>
        </.attachment>
        <.attachment state="processing">
          <.attachment_media><.spinner /></.attachment_media>
          <.attachment_content>
            <.attachment_title>{"meeting-notes.txt"}</.attachment_title>
            <.attachment_description>
              Reading the file
            </.attachment_description>
          </.attachment_content>
        </.attachment>
        <.attachment state="error">
          <.attachment_media><.icon name="circle-alert" /></.attachment_media>
          <.attachment_content>
            <.attachment_title>{"holiday.exe"}</.attachment_title>
            <.attachment_description>
              This kind of file is not allowed
            </.attachment_description>
          </.attachment_content>
          <.attachment_actions>
            <.attachment_action label="Remove">
              <.icon name="x" />
            </.attachment_action>
          </.attachment_actions>
        </.attachment>
        <.attachment state="done">
          <.attachment_media><.icon name="scroll-text" /></.attachment_media>
          <.attachment_content>
            <.attachment_title>{"contract.pdf"}</.attachment_title>
            <.attachment_description>{"1.2 MB"}</.attachment_description>
          </.attachment_content>
          <.attachment_trigger label="Open contract.pdf" />
        </.attachment>
      </div>

      <div class="flex flex-col items-start gap-3">
        <.attachment size="sm">
          <.attachment_media><.icon name="scroll-text" /></.attachment_media>
          <.attachment_content>
            <.attachment_title>A small one</.attachment_title>
            <.attachment_description>{"96 KB"}</.attachment_description>
          </.attachment_content>
        </.attachment>
        <.attachment size="xs">
          <.attachment_media><.icon name="scroll-text" /></.attachment_media>
          <.attachment_content>
            <.attachment_title>An extra small one</.attachment_title>
          </.attachment_content>
        </.attachment>
      </div>

      <.attachment_group>
        <.attachment :for={n <- 1..4} orientation="vertical">
          <.attachment_media><.icon name="scroll-text" /></.attachment_media>
          <.attachment_content>
            <.attachment_title>{gettext("Page %{n}", n: n)}{".pdf"}</.attachment_title>
            <.attachment_description>{"#{n * 120} KB"}</.attachment_description>
          </.attachment_content>
        </.attachment>
      </.attachment_group>
    </div>
    """
  end
end
```

### Ukubwa

default, sm na xs.

```elixir
defmodule MyAppWeb.AttachmentSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-3 p-6">
      <.attachment class="w-full">
        <.attachment_media><.icon name="file-text" /></.attachment_media>
        <.attachment_content>
          <.attachment_title>Default size</.attachment_title>
          <.attachment_description>{"1.2 MB"}</.attachment_description>
        </.attachment_content>
      </.attachment>
      <.attachment size="sm" class="w-full">
        <.attachment_media><.icon name="file-text" /></.attachment_media>
        <.attachment_content>
          <.attachment_title>Small</.attachment_title>
          <.attachment_description>{"1.2 MB"}</.attachment_description>
        </.attachment_content>
      </.attachment>
      <.attachment size="xs" class="w-full">
        <.attachment_media><.icon name="file-text" /></.attachment_media>
        <.attachment_content>
          <.attachment_title>Extra small</.attachment_title>
          <.attachment_description>{"1.2 MB"}</.attachment_description>
        </.attachment_content>
      </.attachment>
    </div>
    """
  end
end
```

### Kikundi

Mstari unaosogea pembeni na unaopokea kitovu cha kibodi, kwa faili nyingi.

```elixir
defmodule MyAppWeb.AttachmentGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.attachment_group aria-label="Monthly reports">
        <.attachment :for={n <- 1..6} size="sm" class="w-52 shrink-0">
          <.attachment_media><.icon name="file-text" /></.attachment_media>
          <.attachment_content>
            <.attachment_title>{gettext("Report %{n}", n: n)}{".pdf"}</.attachment_title>
            <.attachment_description>{n * 140}{" KB"}</.attachment_description>
          </.attachment_content>
        </.attachment>
      </.attachment_group>
    </div>
    """
  end
end
```

### Kadi nzima kama kitufe

attachment_trigger hufanya faili lote kuwa kidhibiti kimoja huku kitufe cha kuondoa kikibaki peke yake.

```elixir
defmodule MyAppWeb.AttachmentTrigger do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, opened: false)}

  def handle_event("open", _params, socket), do: {:noreply, assign(socket, :opened, true)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-3 p-6">
      <.attachment class="w-full">
        <.attachment_media><.icon name="file-text" /></.attachment_media>
        <.attachment_content>
          <.attachment_title>{"contract.pdf"}</.attachment_title>
          <.attachment_description>Press to open</.attachment_description>
        </.attachment_content>
        <.attachment_actions>
          <.attachment_action label="Remove contract.pdf">
            <.icon name="x" />
          </.attachment_action>
        </.attachment_actions>
        <.attachment_trigger
          label="Open contract.pdf"
          phx-click="open"
          phx-target={@myself}
        />
      </.attachment>
      <p role="status" class="text-sm text-muted-foreground">
        {if @opened,
          do: "The server opened the file.",
          else: "Nothing opened yet."}
      </p>
    </div>
    """
  end
end
```

### Upakiaji wa LiveView

Upakiaji halisi wa LiveView: chagua faili na utazame maendeleo.

```elixir
defmodule MyAppWeb.AttachmentUpload do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Spinner

  @max_size 200_000

  def mount(socket) do
    {:ok,
     socket
     |> allow_upload(:files,
       accept: ~w(.png .jpg .jpeg .txt .pdf),
       max_entries: 3,
       max_file_size: @max_size,
       auto_upload: true
     )}
  end

  def handle_event("validate", _params, socket), do: {:noreply, socket}

  def handle_event("cancel", %{"ref" => ref}, socket),
    do: {:noreply, cancel_upload(socket, :files, ref)}

  defp describe(upload, entry) do
    case upload_errors(upload, entry) do
      [error | _] -> error_text(error)
      [] when entry.done? -> size(entry.client_size)
      [] -> "#{entry.progress}%"
    end
  end

  defp error_text(:too_large), do: "The file is larger than 200 KB"
  defp error_text(:not_accepted), do: "This kind of file is not allowed"
  defp error_text(:too_many_files), do: "Too many files"
  defp error_text(_), do: "The file could not be uploaded"

  defp state(upload, entry) do
    cond do
      upload_errors(upload, entry) != [] -> "error"
      entry.done? -> "done"
      true -> "uploading"
    end
  end

  defp size(bytes) when bytes < 1000, do: "#{bytes} B"
  defp size(bytes), do: "#{Float.round(bytes / 1000, 1)} KB"

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-4 p-6">
      <form id={"#{@id}-form"} phx-change="validate" phx-target={@myself} class="flex flex-col gap-3">
        <.live_file_input upload={@uploads.files} class="peer sr-only" />
        <label
          for={@uploads.files.ref}
          class={[
            button_variants(variant: "outline"),
            "peer-focus-visible:outline-2 peer-focus-visible:outline-offset-2 peer-focus-visible:outline-ring"
          ]}
          data-testid="pick-file"
        >
          <.icon name="plus" />
          Choose files
        </label>
        <p class="text-xs text-muted-foreground">
          Images, text or PDF, up to 200 KB each.
        </p>
      </form>

      <p
        :for={error <- upload_errors(@uploads.files)}
        class="text-sm text-destructive"
        role="alert"
        data-testid="upload-error"
      >
        {error_text(error)}
      </p>

      <div id={"#{@id}-list"} class="flex flex-col items-start gap-3">
        <.attachment
          :for={entry <- @uploads.files.entries}
          id={"#{@id}-#{entry.ref}"}
          state={state(@uploads.files, entry)}
        >
          <.attachment_media>
            <.spinner :if={state(@uploads.files, entry) == "uploading"} />
            <.icon :if={state(@uploads.files, entry) == "error"} name="circle-alert" />
            <.icon :if={state(@uploads.files, entry) == "done"} name="scroll-text" />
          </.attachment_media>
          <.attachment_content>
            <.attachment_title>{entry.client_name}</.attachment_title>
            <.attachment_description role={state(@uploads.files, entry) == "error" && "alert"}>
              {describe(@uploads.files, entry)}
            </.attachment_description>
          </.attachment_content>
          <.attachment_actions>
            <.attachment_action
              label={gettext("Remove %{name}", name: entry.client_name)}
              phx-click="cancel"
              phx-value-ref={entry.ref}
              phx-target={@myself}
            >
              <.icon name="x" />
            </.attachment_action>
          </.attachment_actions>
        </.attachment>
      </div>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Ikoni inahamia kulia na vitendo vinahamia kushoto.

```elixir
defmodule MyAppWeb.AttachmentRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.attachment class="w-full">
        <.attachment_media><.icon name="file-text" /></.attachment_media>
        <.attachment_content>
          <.attachment_title>{"contract.pdf"}</.attachment_title>
          <.attachment_description>{"1.2 MB"}</.attachment_description>
        </.attachment_content>
        <.attachment_actions>
          <.attachment_action label="Remove">
            <.icon name="x" />
          </.attachment_action>
        </.attachment_actions>
      </.attachment>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Sura ni ya `attachment` ya shadcn/ui new-york v4.

```heex
<.attachment state="uploading" id="a1">
  <.attachment_media><.spinner /></.attachment_media>
  <.attachment_content>
    <.attachment_title>report.pdf</.attachment_title>
    <.attachment_description>42%</.attachment_description>
  </.attachment_content>
</.attachment>
```

`state` ni `idle` (sanduku la kuangushia lenye mstari mkato), `uploading`, `processing`, `error` au `done`. Ikoni hupepesa wakati faili inapakiwa au inachakatwa; hali hizo mbili huweka `aria-busy="true"`. Hali ya `error` hufanya mpaka na maelezo kuwa mekundu. `attachment_trigger` hufanya kiambatisho kizima kuwa kitufe au kiungo; `label` yake ni lazima kwa sababu haina maandishi yake. `attachment_group` ni safu inayosogea upande; hupokea kitovu ili kibodi iweze kuisogeza. Ipe jina kwa `aria-label`.

## Marejeo ya API

### `<.attachment>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `state` | `"idle" \| "uploading" \| "processing" \| "error" \| "done"` | `"done"` | `idle` (a dashed drop target), `uploading`, `processing`, `error` or `done`. |
| `size` | `"default" \| "sm" \| "xs"` | `"default"` |  |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `attachment_media`, `attachment_content`, `attachment_actions`, `attachment_trigger`. |

### `<.attachment_media>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"icon" \| "image"` | `"icon"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | An icon, a `spinner`, or an `<img>` with `variant="image"`. |

### `<.attachment_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `attachment_title` and `attachment_description`. |

### `<.attachment_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.attachment_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.attachment_actions>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `attachment_action`s. |

### `<.attachment_action>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"default" \| "secondary" \| "outline" \| "ghost" \| "link" \| "destructive"` | `"ghost"` |  |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"icon-xs"` |  |
| `label` | `string` | `nil` | The accessible name. Required for the icon sizes, which show no text. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `button`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.attachment_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` (Inahitajika) | `string` | `—` | The accessible name. The trigger has no text of its own, so it is required. |
| `navigate` | `string` | `nil` |  |
| `patch` | `string` | `nil` |  |
| `href` | `string` | `nil` |  |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.attachment_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `attachment`s. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Kichocheo na vitendo ni vitufe au viungo vya kawaida: `Tab` huvifikia, `Enter` au `Space` huviamilisha. `Tab` pia hufikia `attachment_group`, ambayo husogea kwa vitufe vya mishale.
