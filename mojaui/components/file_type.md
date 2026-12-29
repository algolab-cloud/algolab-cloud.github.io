# File Type

An icon for a kind of file, found from its name or its MIME type, in the colours of the theme.

```elixir
defmodule MyAppWeb.FileTypeBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileType

  @files ~w(lease.pdf letter.docx notes.txt rent.xlsx plan.pptx roof.jpg logo.svg tour.mp4
            call.mp3 photos.zip app.ex rooms.json title.woff2 guide.epub hello.eml visit.ics
            setup.apk server.pem contracts/)

  @impl true
  def render(assigns) do
    assigns = assign(assigns, files: @files)

    ~H"""
    <ul id={@id} class="grid w-full max-w-2xl grid-cols-3 gap-x-4 gap-y-6 sm:grid-cols-5">
      <li :for={file <- @files} class="flex min-w-0 flex-col items-center gap-2 text-center">
        <.file_type name={file} size="lg" />
        <span class="w-full truncate text-sm">{file}</span>
        <span class="-mt-2 text-xs text-muted-foreground">{family_name(family(file))}</span>
      </li>
    </ul>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add file_type
```

## Usage

Give it the name of the file, the MIME type, or both.

```heex
<div class="flex items-center gap-3">
  <.file_type name="lease.pdf" />
  <span>lease.pdf</span>
</div>
```

## Looks

```heex
<div class="flex items-center gap-3">
  <.file_type name="rent.xlsx" variant="tile" />
  <.file_type name="roof.jpg" variant="solid" size="lg" />
  <.file_type name="photos.zip" variant="label" />
</div>
```

## Beside the name or alone

Beside the name of the file the icon says nothing to a screen reader. Where it stands alone, give it a `label`.

```heex
<.file_type type="image/png" label="Image" />
```

## It reads the name, not the file

The kind comes from the extension, then from the MIME type. Both can be wrong, so do not use it to decide what may be uploaded.

## Examples

### Variants, sizes and tones

Five variants in five sizes, in the family's colour, grey or the text's.

```elixir
defmodule MyAppWeb.FileTypeLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileType

  @files ~w(lease.pdf rent.xlsx roof.jpg call.mp3 rooms.json)

  @impl true
  def render(assigns) do
    assigns = assign(assigns, files: @files)

    ~H"""
    <div id={@id} class="grid gap-6">
      <div class="grid gap-4">
        <div
          :for={variant <- ~w(page tile solid label plain)}
          data-variant={variant}
          class="flex flex-wrap items-center gap-3"
        >
          <code class="w-14 text-xs text-muted-foreground">{variant}</code>
          <.file_type :for={file <- @files} name={file} variant={variant} />
        </div>
      </div>
      <div class="flex flex-wrap items-end gap-4 border-t pt-6">
        <.file_type :for={size <- ~w(xs sm default lg xl)} name="lease.pdf" size={size} />
        <.file_type
          :for={size <- ~w(xs sm default lg xl)}
          name="rent.xlsx"
          variant="tile"
          size={size}
        />
      </div>
      <div class="flex flex-wrap items-center gap-4 border-t pt-6">
        <.file_type name="lease.pdf" tone="neutral" extension />
        <.file_type name="roof.jpg" tone="neutral" variant="tile" />
        <span class="flex items-center gap-2 text-sm text-link">
          <.file_type name="guide.epub" tone="current" variant="plain" size="xs" />
          Read the guide
        </span>
      </div>
    </div>
    """
  end
end
```

### In a list of files

The icon says nothing to a screen reader: the name and the kind are text.

```elixir
defmodule MyAppWeb.FileTypeList do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileType

  @files [
    {"contracts/", nil},
    {"lease-2026.pdf", "240 kB"},
    {"rent-by-month.xlsx", "38 kB"},
    {"roof-after-the-rain.jpg", "2.1 MB"},
    {"meeting.m4a", "11 MB"}
  ]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, files: @files)

    ~H"""
    <ul id={@id} class="w-full max-w-md divide-y rounded-lg border">
      <li :for={{file, size} <- @files} class="flex items-center gap-3 p-3">
        <.file_type name={file} variant="tile" />
        <span class="grid min-w-0 flex-1">
          <span class="truncate text-sm font-medium">{file}</span>
          <span class="text-xs text-muted-foreground">{family_name(family(file))}</span>
        </span>
        <span :if={size} class="text-sm text-muted-foreground tabular-nums">{size}</span>
      </li>
    </ul>
    """
  end
end
```

### MIME types and unknown files

A name that says nothing is helped by the MIME type. A file nobody knows still gets a page.

```elixir
defmodule MyAppWeb.FileTypeUnknown do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileType

  @impl true
  def render(assigns) do
    ~H"""
    <dl id={@id} class="grid gap-4 text-sm">
      <div class="flex items-center gap-4">
        <dt class="flex w-44 items-center gap-4">
          <.file_type name="scan" type="image/png" size="lg" />
          scan
        </dt>
        <dd class="text-muted-foreground"><code>{"image/png"}</code></dd>
      </div>
      <div class="flex items-center gap-4">
        <dt class="flex w-44 items-center gap-4">
          <.file_type
            name="report"
            type="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
            size="lg"
          />
          report
        </dt>
        <dd class="text-muted-foreground"><code>{"…spreadsheetml.sheet"}</code></dd>
      </div>
      <div class="flex items-center gap-4">
        <dt class="flex w-44 items-center gap-4">
          <.file_type name="backup.q3x" size="lg" label="Unknown file" />
          {"backup.q3x"}
        </dt>
        <dd class="text-muted-foreground">no type</dd>
      </div>
      <div class="flex items-center gap-4">
        <dt class="flex w-44 items-center gap-4">
          <.file_type size="lg" />
          no name
        </dt>
        <dd class="text-muted-foreground">no type</dd>
      </div>
    </dl>
    """
  end
end
```

### Right to left

The icon stands before the name on the other side.

```elixir
defmodule MyAppWeb.FileTypeRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileType

  @impl true
  def render(assigns) do
    ~H"""
    <ul id={@id} dir="rtl" lang="ar" class="grid gap-3 text-sm">
      <li class="flex items-center gap-3"><.file_type name="lease.pdf" />{"عقد الإيجار"}</li>
      <li class="flex items-center gap-3"><.file_type name="rent.xlsx" />{"الإيجار الشهري"}</li>
      <li class="flex items-center gap-3"><.file_type name="roof.jpg" />{"صورة السقف"}</li>
    </ul>
    """
  end
end
```

## About

Markup only, no JavaScript.

    <.file_type name="lease.pdf" />
    <.file_type type="image/png" variant="tile" />

The kinds are grouped in families (a PDF, a text document, a spreadsheet, an image, and so
on), and each family has a drawing and a colour of the theme. The drawings are our own and show what is
in the file, not the program that made it. The extension counts first, then the MIME type.
A file that is not known gets a plain page with its extension.

`variant` is `page` (a sheet of paper), `tile` (a soft square), `solid` (a filled square),
`label` (a square with the extension) or `plain` (the drawing alone). From size `lg` on, a page
shows the extension too; `extension` turns that on or off.

### For your own text

`family/2` gives the family, `family_name/1` its name in the language of the page
("Spreadsheet"), and `extension/1` the extension:

    <td>{family_name(family(file.name))}</td>

The icon says nothing to a screen reader, since the name of the file stands beside it as a rule.
Where it stands alone, give it a `label`.

## API Reference

### `<.file_type>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `string` | `nil` | The name of the file: `lease.pdf`. A path works too. |
| `type` | `string` | `nil` | Its MIME type, for a file whose name does not say what it is. |
| `family` | `nil \| "app" \| "archive" \| "audio" \| "book" \| "calendar" \| "code" \| "data" \| "document" \| "drawing" \| "folder" \| "font" \| "image" \| "key" \| "mail" \| "pdf" \| "sheet" \| "slides" \| "text" \| "unknown" \| "video"` | `nil` | The family itself, when you know it. |
| `variant` | `"page" \| "tile" \| "solid" \| "label" \| "plain"` | `"page"` | A sheet of paper, a soft or a filled square, a square with the extension, or no ground. |
| `size` | `"xs" \| "sm" \| "default" \| "lg" \| "xl"` | `"default"` | A page is 20, 24, 40, 56 or 80 px high, a square 20, 24, 40, 48 or 64 px. |
| `tone` | `"family" \| "neutral" \| "current"` | `"family"` | The colour of the family, grey, or the colour of the text around it. |
| `extension` | `boolean` | `nil` | Writes the extension on a page. Defaults to `true` from size `lg` on. |
| `label` | `string` | `nil` | Its accessible name, where the name of the file does not stand beside it. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
