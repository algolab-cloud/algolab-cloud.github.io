# File Type

Ikoni ya aina ya faili, inayotambuliwa kwa jina lake au aina yake ya MIME, katika rangi za mandhari.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fileTypeBasic() {
	<ul id="example" class="grid w-full max-w-2xl grid-cols-3 gap-x-4 gap-y-6 sm:grid-cols-5">
		for _, file := range fileTypeAllFiles {
			<li class="flex min-w-0 flex-col items-center gap-2 text-center">
				@ui.FileType(ui.FileTypeProps{Name: file, Size: "lg"})
				<span class="w-full truncate text-sm">{ file }</span>
				<span class="-mt-2 text-xs text-muted-foreground">
					{ ui.FileTypeFamilyName(ctx, ui.FileTypeFamily(file, "")) }
				</span>
			</li>
		}
	</ul>
}

var fileTypeAllFiles = []string{
	"lease.pdf", "letter.docx", "notes.txt", "rent.xlsx", "plan.pptx", "roof.jpg", "logo.svg",
	"tour.mp4", "call.mp3", "photos.zip", "app.ex", "rooms.json", "title.woff2", "guide.epub",
	"hello.eml", "visit.ics", "setup.apk", "server.pem", "contracts/",
}
```

## Usakinishaji

```bash
mix moja_ui.add file_type
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Ipe jina la faili, aina ya MIME, au vyote viwili.

```heex
<div class="flex items-center gap-3">
  <.file_type name="lease.pdf" />
  <span>lease.pdf</span>
</div>
```

## Mionekano

```heex
<div class="flex items-center gap-3">
  <.file_type name="rent.xlsx" variant="tile" />
  <.file_type name="roof.jpg" variant="solid" size="lg" />
  <.file_type name="photos.zip" variant="label" />
</div>
```

## Kando ya jina au peke yake

Kando ya jina la faili ikoni haisemi chochote kwa kisoma skrini. Ikiwa peke yake, ipe `label`.

```heex
<.file_type type="image/png" label="Picha" />
```

## Inasoma jina, si faili

Aina inatoka kwenye kiendelezi cha jina, kisha kwenye aina ya MIME. Vyote vinaweza kuwa na makosa, kwa hiyo usiitumie kuamua faili gani inaweza kupakiwa.

## Mifano

### Aina, ukubwa na rangi

Aina tano katika ukubwa mitano, kwa rangi ya familia, kijivu au ya maandishi.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fileTypeLooks() {
	{{ files := []string{"lease.pdf", "rent.xlsx", "roof.jpg", "call.mp3", "rooms.json"} }}
	<div id="example" class="grid gap-6">
		<div class="grid gap-4">
			for _, variant := range []string{"page", "tile", "solid", "label", "plain"} {
				<div data-variant={ variant } class="flex flex-wrap items-center gap-3">
					<code class="w-14 text-xs text-muted-foreground">{ variant }</code>
					for _, file := range files {
						@ui.FileType(ui.FileTypeProps{Name: file, Variant: variant})
					}
				</div>
			}
		</div>
		<div class="flex flex-wrap items-end gap-4 border-t pt-6">
			for _, size := range []string{"xs", "sm", "default", "lg", "xl"} {
				@ui.FileType(ui.FileTypeProps{Name: "lease.pdf", Size: size})
			}
			for _, size := range []string{"xs", "sm", "default", "lg", "xl"} {
				@ui.FileType(ui.FileTypeProps{Name: "rent.xlsx", Variant: "tile", Size: size})
			}
		</div>
		<div class="flex flex-wrap items-center gap-4 border-t pt-6">
			@ui.FileType(ui.FileTypeProps{Name: "lease.pdf", Tone: "neutral", Extension: new(true)})
			@ui.FileType(ui.FileTypeProps{Name: "roof.jpg", Tone: "neutral", Variant: "tile"})
			<span class="flex items-center gap-2 text-sm text-link">
				@ui.FileType(ui.FileTypeProps{Name: "guide.epub", Tone: "current", Variant: "plain", Size: "xs"})
				Read the guide
			</span>
		</div>
	</div>
}
```

### Kwenye orodha ya faili

Ikoni haisemi chochote kwa kisoma skrini: jina na aina ni maandishi.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fileTypeList() {
	{{
		files := []struct{ name, size string }{
			{"contracts/", ""},
			{"lease-2026.pdf", "240 kB"},
			{"rent-by-month.xlsx", "38 kB"},
			{"roof-after-the-rain.jpg", "2.1 MB"},
			{"meeting.m4a", "11 MB"},
		}
	}}
	<ul id="example" class="w-full max-w-md divide-y rounded-lg border">
		for _, f := range files {
			<li class="flex items-center gap-3 p-3">
				@ui.FileType(ui.FileTypeProps{Name: f.name, Variant: "tile"})
				<span class="grid min-w-0 flex-1">
					<span class="truncate text-sm font-medium">{ f.name }</span>
					<span class="text-xs text-muted-foreground">
						{ ui.FileTypeFamilyName(ctx, ui.FileTypeFamily(f.name, "")) }
					</span>
				</span>
				if f.size != "" {
					<span class="text-sm text-muted-foreground tabular-nums">{ f.size }</span>
				}
			</li>
		}
	</ul>
}
```

### Aina za MIME na faili zisizojulikana

Jina lisilosema kitu linasaidiwa na aina ya MIME. Faili lisilojulikana bado linapata ukurasa.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fileTypeUnknown() {
	<dl id="example" class="grid gap-4 text-sm">
		<div class="flex items-center gap-4">
			<dt class="flex w-44 items-center gap-4">
				@ui.FileType(ui.FileTypeProps{Name: "scan", Type: "image/png", Size: "lg"})
				scan
			</dt>
			<dd class="text-muted-foreground"><code>image/png</code></dd>
		</div>
		<div class="flex items-center gap-4">
			<dt class="flex w-44 items-center gap-4">
				@ui.FileType(ui.FileTypeProps{
					Name: "report",
					Type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
					Size: "lg",
				})
				report
			</dt>
			<dd class="text-muted-foreground"><code>…spreadsheetml.sheet</code></dd>
		</div>
		<div class="flex items-center gap-4">
			<dt class="flex w-44 items-center gap-4">
				@ui.FileType(ui.FileTypeProps{Name: "backup.q3x", Size: "lg", Label: "Unknown file"})
				backup.q3x
			</dt>
			<dd class="text-muted-foreground">no type</dd>
		</div>
		<div class="flex items-center gap-4">
			<dt class="flex w-44 items-center gap-4">
				@ui.FileType(ui.FileTypeProps{Size: "lg"})
				no name
			</dt>
			<dd class="text-muted-foreground">no type</dd>
		</div>
	</dl>
}
```

### Kulia kwenda kushoto

Ikoni inasimama kabla ya jina upande wa pili.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ fileTypeRTL() {
	<ul id="example" dir="rtl" lang="ar" class="grid gap-3 text-sm">
		<li class="flex items-center gap-3">
			@ui.FileType(ui.FileTypeProps{Name: "lease.pdf"})
			عقد الإيجار
		</li>
		<li class="flex items-center gap-3">
			@ui.FileType(ui.FileTypeProps{Name: "rent.xlsx"})
			الإيجار الشهري
		</li>
		<li class="flex items-center gap-3">
			@ui.FileType(ui.FileTypeProps{Name: "roof.jpg"})
			صورة السقف
		</li>
	</ul>
}
```

## Kuhusu

Ni markup tu, bila JavaScript.

```heex
<.file_type name="lease.pdf" />
<.file_type type="image/png" variant="tile" />
```

Aina zimepangwa katika familia (PDF, hati, lahajedwali, picha, na kadhalika), na kila familia ina mchoro na rangi ya mandhari. Michoro ni yetu wenyewe na inaonyesha kilichomo kwenye faili, si programu iliyoitengeneza. Kiambishi cha mwisho kinaangaliwa kwanza, kisha aina ya MIME. Faili lisilojulikana linapata ukurasa wa kawaida wenye kiambishi chake.

`variant` ni `page` (karatasi), `tile` (mraba laini), `solid` (mraba uliojazwa), `label` (mraba wenye kiambishi) au `plain` (mchoro peke yake). Kuanzia ukubwa wa `lg`, ukurasa unaonyesha kiambishi pia; `extension` inakiwasha au kukizima.

### Kwa maandishi yako

`family/2` inatoa familia, `family_name/1` jina lake katika lugha ya ukurasa ("Lahajedwali"), na `extension/1` kiambishi:

```heex
<td>{family_name(family(file.name))}</td>
```

Ikoni haisemi chochote kwa kisoma skrini, kwa kuwa jina la faili huwa kando yake. Pale inaposimama peke yake, ipe `label`.

## Marejeo ya API

### `<.file_type>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `name` | `string` | `nil` | jina la faili: `lease.pdf`. Njia nzima inafanya kazi pia. |
| `type` | `string` | `nil` | aina yake ya MIME, kwa faili ambalo jina lake halisemi ni nini. |
| `family` | `nil \| "app" \| "archive" \| "audio" \| "book" \| "calendar" \| "code" \| "data" \| "document" \| "drawing" \| "folder" \| "font" \| "image" \| "key" \| "mail" \| "pdf" \| "sheet" \| "slides" \| "text" \| "unknown" \| "video"` | `nil` | familia yenyewe, ukiijua. |
| `variant` | `"page" \| "tile" \| "solid" \| "label" \| "plain"` | `"page"` | karatasi, mraba laini au uliojazwa, mraba wenye kiambishi, au bila kitu nyuma. |
| `size` | `"xs" \| "sm" \| "default" \| "lg" \| "xl"` | `"default"` | ukurasa una urefu wa pikseli 20, 24, 40, 56 au 80, mraba 20, 24, 40, 48 au 64. |
| `tone` | `"family" \| "neutral" \| "current"` | `"family"` | rangi ya familia, kijivu, au rangi ya maandishi yanayoizunguka. |
| `extension` | `boolean` | `nil` | huandika kiambishi kwenye ukurasa. Kawaida ni `true` kuanzia ukubwa wa `lg`. |
| `label` | `string` | `nil` | jina la kisoma skrini, pale jina la faili lisipokuwa kando yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

## Marejeo ya API (Go)

### `ui.FileType`

`FileType(p FileTypeProps)`

FileType renders a themed icon for a file name or MIME type.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Name` | `string` | jina la faili: `lease.pdf`. Njia nzima inafanya kazi pia. |
| `Type` | `string` | aina yake ya MIME, kwa faili ambalo jina lake halisemi ni nini. |
| `Family` | `string` | familia yenyewe, ukiijua. |
| `Variant` | `string` | karatasi, mraba laini au uliojazwa, mraba wenye kiambishi, au bila kitu nyuma. |
| `Size` | `string` | ukurasa una urefu wa pikseli 20, 24, 40, 56 au 80, mraba 20, 24, 40, 48 au 64. |
| `Tone` | `string` | rangi ya familia, kijivu, au rangi ya maandishi yanayoizunguka. |
| `Extension` | `*bool` | Extension controls whether a page shows the extension text. Nil defaults to true for sizes lg and xl. |
| `Label` | `string` | jina la kisoma skrini, pale jina la faili lisipokuwa kando yake. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.FileTypeFamily`

`FileTypeFamily(name, mimeType string) string`

FileTypeFamily returns the family of a file from its name and optional MIME type.

### `ui.FileTypeExtension`

`FileTypeExtension(name string) string`

FileTypeExtension returns the lowercase file extension without the dot, or "".

### `ui.FileTypeFamilyName`

`FileTypeFamilyName(ctx context.Context, family string) string`

FileTypeFamilyName returns the translated name of a file family.

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
