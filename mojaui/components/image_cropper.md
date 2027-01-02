# Image Cropper

A picture that is cut to size before it is uploaded: moved, zoomed, straightened, turned and flipped behind a frame.

```elixir
defmodule MyAppWeb.ImageCropperAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ImageCropper

  def mount(socket) do
    {:ok,
     allow_upload(socket, :photo,
       accept: ~w(.jpg .jpeg .png),
       max_entries: 1,
       auto_upload: true,
       progress: &stored/3
     )}
  end

  def handle_event("change", _params, socket), do: {:noreply, socket}

  # An app copies the file to its storage here. This page keeps none.
  defp stored(:photo, entry, socket) do
    if entry.done?, do: consume_uploaded_entry(socket, entry, fn _file -> {:ok, nil} end)
    {:noreply, socket}
  end

  def render(assigns) do
    ~H"""
    <form id={@id} phx-change="change" phx-target={@myself} class="w-full max-w-lg">
      <.image_cropper
        id={"#{@id}-photo"}
        label="Your photo"
        upload={@uploads.photo}
        src="/images/photo.webp"
        aspect="1:1"
        shape="circle"
        width={512}
      />
    </form>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openImageCropperAvatar() Example {
	return &imageCropperAvatar{
		photo: moja.NewUpload(moja.UploadOptions{
			Name:       "photo",
			Accept:     []string{".jpg", ".jpeg", ".png"},
			MaxEntries: 1,
			Auto:       true,
		}),
	}
}

type imageCropperAvatar struct {
	photo *moja.Upload
}

func (a *imageCropperAvatar) uploads() []*moja.Upload { return []*moja.Upload{a.photo} }

func (a *imageCropperAvatar) handle(e *Event) {}

func (a *imageCropperAvatar) view() templ.Component { return imageCropperAvatarView(a) }

templ imageCropperAvatarView(a *imageCropperAvatar) {
	<form id="example" { moja.On("change", moja.Post("change"))... } class="w-full max-w-lg">
		@ui.ImageCropper(ui.ImageCropperProps{
			Control: ui.Control{ID: "example-photo"},
			Label:   "Your photo",
			Upload:  a.photo,
			Src:     "/images/photo.webp",
			Aspect:  "1:1",
			Shape:   "circle",
			Width:   512,
		})
	</form>
}
```

## Installation

```bash
mix moja_ui.add image_cropper
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<form id="profile" phx-change="validate" phx-submit="save">
  <.image_cropper
    id="photo"
    label="Your photo"
    upload={@uploads.photo}
    aspect="1:1"
    shape="circle"
    width={512}
  />
</form>
```

The browser cuts the picture and uploads only that part, as any LiveView upload:

```elixir
def mount(_params, _session, socket) do
  {:ok,
   allow_upload(socket, :photo,
     accept: ~w(.jpg .jpeg .png),
     max_entries: 1,
     auto_upload: true
   )}
end

def handle_event("validate", _params, socket), do: {:noreply, socket}

def handle_event("save", _params, socket) do
  consume_uploaded_entries(socket, :photo, fn %{path: path}, _entry ->
    {:ok, File.cp!(path, "priv/static/uploads/photo.jpg")}
  end)

  {:noreply, socket}
end
```

To begin with a picture that you have, give its address as `src` too.

## Only the numbers

Without `upload` nothing is sent but where the frame is. Keep the whole picture, and show the part or cut it on the server:

```heex
<.image_cropper
  id="cover"
  label="Cover"
  src={@photo.url}
  name="crop"
  value={@photo.crop}
  aspect="16:9"
/>

<.cropped_image src={@photo.url} crop={@photo.crop} alt="Cover" />
```

```elixir
def handle_event("save", %{"crop" => crop}, socket) do
  case MojaUI.Components.ImageCropper.read(crop) do
    {:ok, crop} -> {:noreply, assign(socket, :crop, crop)}
    :error -> {:noreply, socket}
  end
end
```

## Examples

### Any shape

Choose a picture of your own. The sides and corners of the frame can be dragged, or pick a shape. It stays on this page.

```elixir
defmodule MyAppWeb.ImageCropperFree do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ImageCropper

  def mount(socket),
    do: {:ok, allow_upload(socket, :cover, accept: ~w(.jpg .jpeg .png .webp), max_entries: 1)}

  def handle_event("change", _params, socket), do: {:noreply, socket}

  def render(assigns) do
    ~H"""
    <form id={@id} phx-change="change" phx-target={@myself} class="w-full max-w-lg">
      <.image_cropper
        id={"#{@id}-cover"}
        label="Cover"
        upload={@uploads.cover}
        name="part"
        aspects={~w(free original 1:1 4:5 16:9)}
        min_width={200}
        min_height={200}
        hint="At least 200 by 200 pixels"
      />
    </form>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openImageCropperFree() Example {
	return &imageCropperFree{
		cover: moja.NewUpload(moja.UploadOptions{
			Name:       "cover",
			Accept:     []string{".jpg", ".jpeg", ".png", ".webp"},
			MaxEntries: 1,
		}),
	}
}

type imageCropperFree struct {
	cover *moja.Upload
}

func (f *imageCropperFree) uploads() []*moja.Upload { return []*moja.Upload{f.cover} }

func (f *imageCropperFree) handle(e *Event) {}

func (f *imageCropperFree) view() templ.Component { return imageCropperFreeView(f) }

templ imageCropperFreeView(f *imageCropperFree) {
	<form id="example" { moja.On("change", moja.Post("change"))... } class="w-full max-w-lg">
		@ui.ImageCropper(ui.ImageCropperProps{
			Control: ui.Control{ID: "example-cover", Name: "part"},
			Label:   "Cover",
			Upload:  f.cover,
			Aspects: []ui.ImageCropperAspect{
				{Value: "free"},
				{Value: "original"},
				{Value: "1:1"},
				{Value: "4:5"},
				{Value: "16:9"},
			},
			MinWidth:  200,
			MinHeight: 200,
			Hint:      "At least 200 by 200 pixels",
		})
	</form>
}
```

### In a dialog

The whole picture is kept, with the part that shows. Save writes the numbers.

```elixir
defmodule MyAppWeb.ImageCropperDialog do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.ImageCropper

  @photo "/images/photo.webp"
  @crop %{x: 640, y: 240, width: 420, height: 420, source_width: 1600, source_height: 1067}

  def mount(socket), do: {:ok, assign(socket, crop: @crop, photo: @photo, open: false)}

  def handle_event("open", %{"open" => open}, socket),
    do: {:noreply, assign(socket, :open, open)}

  def handle_event("save", %{"crop" => crop}, socket) do
    case read(crop) do
      {:ok, crop} -> {:noreply, assign(socket, crop: crop, open: false)}
      :error -> {:noreply, socket}
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-4">
      <.cropped_image
        src={@photo}
        crop={@crop}
        alt="Your photo"
        class="size-20 rounded-full"
      />
      <.dialog id={"#{@id}-dialog"} open={@open} on_open_change="open" target={@myself}>
        <.dialog_trigger for={"#{@id}-dialog"} variant="outline">
          Edit photo
        </.dialog_trigger>
        <.dialog_content for={"#{@id}-dialog"} class="sm:max-w-lg">
          <form id={"#{@id}-form"} phx-submit="save" phx-target={@myself} class="grid gap-4">
            <.dialog_header>
              <.dialog_title for={"#{@id}-dialog"}>
                Edit photo
              </.dialog_title>
            </.dialog_header>
            <.image_cropper
              id={"#{@id}-crop"}
              label="Your photo"
              src={@photo}
              name="crop"
              value={@crop}
              aspect="1:1"
              shape="circle"
            />
            <.dialog_footer>
              <.button type="submit">Save</.button>
            </.dialog_footer>
          </form>
        </.dialog_content>
      </.dialog>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openImageCropperDialog() Example {
	return &imageCropperDialog{
		photo: "/images/photo.webp",
		crop: ui.ImageCrop{
			X: 640, Y: 240, Width: 420, Height: 420,
			SourceWidth: 1600, SourceHeight: 1067,
		},
	}
}

type imageCropperDialog struct {
	crop  ui.ImageCrop
	photo string
	open  bool
}

func (d *imageCropperDialog) handle(e *Event) {
	switch e.Name {
	case "open":
		d.open = e.get("open") == "true"
	case "save":
		if crop, ok := ui.ImageCropperRead(e.get("crop")); ok {
			d.crop = crop
			d.open = false
		}
	}
}

func (d *imageCropperDialog) view() templ.Component { return imageCropperDialogView(d) }

templ imageCropperDialogView(d *imageCropperDialog) {
	<div id="example" class="flex items-center gap-4">
		@ui.CroppedImage(ui.CroppedImageProps{
			Src:   d.photo,
			Crop:  &d.crop,
			Alt:   "Your photo",
			Class: "size-20 rounded-full",
		})
		@ui.Dialog(ui.DialogProps{
			ID:           "example-dialog",
			Open:         d.open,
			OnOpenChange: moja.Post("open"),
		}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "example-dialog", Variant: "outline"}) {
				Edit photo
			}
			@ui.DialogContent(ui.DialogContentProps{For: "example-dialog", Class: "sm:max-w-lg"}) {
				<form id="example-form" { moja.On("submit", moja.Post("save"))... } class="grid gap-4">
					@ui.DialogHeader(ui.PartProps{}) {
						@ui.DialogTitle(ui.DialogPartProps{For: "example-dialog"}) {
							Edit photo
						}
					}
					@ui.ImageCropper(ui.ImageCropperProps{
						Control: ui.Control{ID: "example-crop", Name: "crop"},
						Crop:    &d.crop,
						Label:   "Your photo",
						Src:     d.photo,
						Aspect:  "1:1",
						Shape:   "circle",
					})
					@ui.DialogFooter(ui.PartProps{}) {
						@ui.Button(ui.ButtonProps{Type: "submit"}) {
							Save
						}
					}
				</form>
			}
		}
	</div>
}
```

### Only the numbers

Nothing is uploaded. The form gets where the frame is, and the server shows that part.

```elixir
defmodule MyAppWeb.ImageCropperNumbers do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ImageCropper

  @photo "/images/photo.webp"

  def mount(socket), do: {:ok, assign(socket, crop: nil, photo: @photo)}

  def handle_event("change", %{"cover" => cover}, socket) do
    case read(cover) do
      {:ok, crop} -> {:noreply, assign(socket, :crop, crop)}
      :error -> {:noreply, socket}
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-3xl items-start gap-6 md:grid-cols-[2fr_1fr]">
      <form id={"#{@id}-form"} phx-change="change" phx-target={@myself}>
        <.image_cropper
          id={"#{@id}-cover"}
          label="Cover"
          src={@photo}
          name="cover"
          aspect="16:9"
          aspects={~w(16:9 1:1 free)}
        />
      </form>
      <div class="grid gap-3">
        <.cropped_image
          src={@photo}
          crop={@crop}
          alt="The part you chose"
          class="rounded-lg border"
        />
        <dl
          :if={@crop}
          class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-1 text-sm text-muted-foreground tabular-nums"
        >
          <dt>{"x, y"}</dt>
          <dd>{@crop.x}, {@crop.y}</dd>
          <dt>Size</dt>
          <dd>{@crop.width} × {@crop.height}</dd>
          <dt>Turned</dt>
          <dd>{@crop.rotate}°</dd>
        </dl>
      </div>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openImageCropperNumbers() Example {
	return &imageCropperNumbers{photo: "/images/photo.webp"}
}

type imageCropperNumbers struct {
	crop  *ui.ImageCrop
	photo string
}

func (n *imageCropperNumbers) handle(e *Event) {
	if e.Name == "change" {
		if crop, ok := ui.ImageCropperRead(e.get("cover")); ok {
			n.crop = &crop
		}
	}
}

func (n *imageCropperNumbers) view() templ.Component { return imageCropperNumbersView(n) }

func imageCropperRotateText(f float64) string {
	s := strconv.FormatFloat(f, 'f', -1, 64)
	if !strings.Contains(s, ".") {
		s += ".0"
	}
	return s + "°"
}

templ imageCropperNumbersView(n *imageCropperNumbers) {
	<div id="example" class="grid w-full max-w-3xl items-start gap-6 md:grid-cols-[2fr_1fr]">
		<form id="example-form" { moja.On("change", moja.Post("change"))... }>
			@ui.ImageCropper(ui.ImageCropperProps{
				Control: ui.Control{ID: "example-cover", Name: "cover"},
				Label:   "Cover",
				Src:     n.photo,
				Aspect:  "16:9",
				Aspects: []ui.ImageCropperAspect{
					{Value: "16:9"},
					{Value: "1:1"},
					{Value: "free"},
				},
			})
		</form>
		<div class="grid gap-3">
			@ui.CroppedImage(ui.CroppedImageProps{
				Src:   n.photo,
				Crop:  n.crop,
				Alt:   "The part you chose",
				Class: "rounded-lg border",
			})
			if n.crop != nil {
				<dl class="grid grid-cols-[auto_1fr] gap-x-4 gap-y-1 text-sm text-muted-foreground tabular-nums">
					<dt>x, y</dt>
					<dd>{ strconv.Itoa(n.crop.X) }, { strconv.Itoa(n.crop.Y) }</dd>
					<dt>Size</dt>
					<dd>{ strconv.Itoa(n.crop.Width) } × { strconv.Itoa(n.crop.Height) }</dd>
					<dt>Turned</dt>
					<dd>{ imageCropperRotateText(n.crop.Rotate) }</dd>
				</dl>
			}
		</div>
	</div>
}
```

### Tools, lines and height

`tools` says which tools there are, `guides` when the lines show, and `stage_class` how high it is.

```elixir
defmodule MyAppWeb.ImageCropperLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ImageCropper

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-3xl gap-8 md:grid-cols-2">
      <.image_cropper
        id={"#{@id}-lines"}
        label="With lines"
        src="/images/photo.webp"
        aspect="4:5"
        guides="always"
        tools={~w(zoom)}
      />
      <.image_cropper
        id={"#{@id}-bare"}
        label="Without tools"
        src="/images/photo.webp"
        aspect="21:9"
        tools={[]}
        stage_class="h-48 rounded-none"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ imageCropperLooks() {
	<div id="example" class="grid w-full max-w-3xl gap-8 md:grid-cols-2">
		@ui.ImageCropper(ui.ImageCropperProps{
			Control: ui.Control{ID: "example-lines"},
			Label:   "With lines",
			Src:     "/images/photo.webp",
			Aspect:  "4:5",
			Guides:  "always",
			Tools:   []string{"zoom"},
		})
		@ui.ImageCropper(ui.ImageCropperProps{
			Control:    ui.Control{ID: "example-bare"},
			Label:      "Without tools",
			Src:        "/images/photo.webp",
			Aspect:     "21:9",
			Tools:      []string{},
			StageClass: "h-48 rounded-none",
		})
	</div>
}
```

### Shown again

`cropped_image` shows a part of one picture, from its numbers. There is no second file.

```elixir
defmodule MyAppWeb.ImageCropperShow do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ImageCropper

  defp parts do
    size = %{source_width: 1600, source_height: 1067}

    [
      {"A round part", %{x: 640, y: 240, width: 420, height: 420},
       "rounded-full"},
      {"A wide part", %{x: 0, y: 560, width: 1200, height: 500},
       "rounded-lg"},
      {"Flipped and tilted",
       %{x: 520, y: 420, width: 700, height: 560, rotate: 8, flip: true}, "rounded-lg"}
    ]
    |> Enum.map(fn {label, crop, class} -> {label, Map.merge(crop, size), class} end)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl items-center gap-6 sm:grid-cols-3">
      <.cropped_image
        :for={{label, crop, class} <- parts()}
        src="/images/photo.webp"
        crop={crop}
        alt={label}
        class={class}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ imageCropperShow() {
	{{
		parts := []imageCropperPart{
			{
				label: "A round part",
				crop:  ui.ImageCrop{X: 640, Y: 240, Width: 420, Height: 420, SourceWidth: 1600, SourceHeight: 1067},
				class: "rounded-full",
			},
			{
				label: "A wide part",
				crop:  ui.ImageCrop{X: 0, Y: 560, Width: 1200, Height: 500, SourceWidth: 1600, SourceHeight: 1067},
				class: "rounded-lg",
			},
			{
				label: "Flipped and tilted",
				crop:  ui.ImageCrop{X: 520, Y: 420, Width: 700, Height: 560, Rotate: 8, Flip: true, SourceWidth: 1600, SourceHeight: 1067},
				class: "rounded-lg",
			},
		}
	}}
	<div id="example" class="grid w-full max-w-2xl items-center gap-6 sm:grid-cols-3">
		for _, part := range parts {
			@ui.CroppedImage(ui.CroppedImageProps{
				Src:   "/images/photo.webp",
				Crop:  &part.crop,
				Alt:   part.label,
				Class: part.class,
			})
		}
	</div>
}

type imageCropperPart struct {
	label string
	crop  ui.ImageCrop
	class string
}
```

## About

The frame stays in the middle, and the picture is moved, zoomed, straightened, turned and
flipped behind it. Markup and a colocated hook, with no other package.

    <form id="profile" phx-change="validate" phx-submit="save">
      <.image_cropper id="photo" label="Your photo" upload={@uploads.photo} aspect="1:1"
        shape="circle" width={512} />
    </form>

The browser cuts the picture, and only that part goes up, through the `allow_upload` of your
LiveView. Consume it as always. The upload takes one file, and its form needs `phx-change`:

    allow_upload(socket, :photo, accept: ~w(.jpg .jpeg .png), max_entries: 1, auto_upload: true)

### What goes up

`format` is `jpeg`, `png` (keeps what is see-through) or `webp`; a browser that cannot write WebP
sends a JPEG, so accept both. `width` is the greatest width of the result, in pixels. A
small picture is not blown up. `min_width` and `min_height` say how much of the picture must
be left, and a picture that is smaller than that is refused.

With `shape="circle"` the frame is round, and the result is the square around it.

### Only the numbers

To keep the whole picture and cut it on the server, or only when it is shown, leave out `upload`
and give `src` and a `field` (or `name` and `value`). The value is a short JSON text, which
`read/1` checks and reads:

    <.image_cropper field={@form[:crop]} label="Cover" src={@photo.url} aspect="16:9" />

    {:ok, crop} = MojaUI.Components.ImageCropper.read(params["crop"])
    #=> %{x: 120, y: 80, width: 1600, height: 900, rotate: 0.0, flip: false,
    #     source_width: 2400, source_height: 1600}

All of it is in pixels of the picture. Do it in this order: flip it from left to right, turn it by
`rotate` degrees with the clock (the canvas grows with it), then cut `width` by `height` at `x`
and `y`. `cropped_image/1` shows a picture cut that way, without making a file.

With `upload` and a `name` both are sent.

## API Reference

### `<.image_cropper>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required unless `field` is given. |
| `label` (Required) | `string` | `—` | What the picture is for, such as "Your photo". The name for a screen reader. |
| `upload` | `Phoenix.LiveView.UploadConfig` | `nil` | The upload from `allow_upload`, with `max_entries: 1`. Without it only the numbers are sent. |
| `src` | `string` | `nil` | A picture to begin with. To upload a part of it, it must come from your own site. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field for the numbers. Gives id, name and value. |
| `name` | `string` | `nil` | The name the numbers are sent under. |
| `value` | `any` | `nil` | The numbers to begin with, as text or as from `read/1`. |
| `aspect` | `string` | `"free"` | How wide to how high: `free`, `original`, or two numbers, such as `16:9`. |
| `aspects` | `list` | `[]` | Shapes to choose from, such as `~w(free 1:1 16:9)`, or maps with `value` and `label`. |
| `shape` | `"rectangle" \| "circle"` | `"rectangle"` |  |
| `width` | `integer` | `2048` | The greatest width of the result, in pixels. |
| `format` | `"jpeg" \| "png" \| "webp"` | `"jpeg"` |  |
| `quality` | `integer` | `85` | Of a JPEG or a WebP, from 1 to 100. |
| `min_width` | `integer` | `1` | How many pixels of the picture must be left. |
| `min_height` | `integer` | `1` |  |
| `max_zoom` | `integer` | `8` | How near the picture can come. |
| `tools` | `list` | `["zoom", "straighten", "turn", "flip", "reset"]` | Which tools there are: `zoom`, `straighten`, `turn`, `flip` and `reset`. |
| `guides` | `"active" \| "always" \| "none"` | `"active"` | Lines at the thirds: while something moves, always, or never. |
| `stage_class` | `any` | `nil` | On the ground. `h-96` makes it higher; it is `h-72`. |
| `hint` | `string` | `nil` | Under the button that chooses a picture. |
| `apply_label` | `string` | `nil` | The button that takes the part in the frame. |
| `on_done` | `any` | `nil` | Event name or `%JS{}` when the part is taken, such as one that closes a dialog. |
| `target` | `any` | `nil` | `phx-target` for `on_done`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.cropped_image>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `src` (Required) | `string` | `—` |  |
| `crop` (Required) | `any` | `—` | The value of the field, or the map from `read/1`. |
| `alt` (Required) | `string` | `—` | Empty for a picture that says nothing new. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.ImageCropper`

`ImageCropper(p ImageCropperProps)`

ImageCropper renders an interactive picture cropper with optional upload and hidden JSON crop numbers.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Crop` | `*ImageCrop` | Crop sets the initial crop numbers from a struct; takes precedence over Control.Value. |
| `Label` | `string` | Label names the cropper for screen readers. Required. |
| `Upload` | `*moja.Upload` | Upload is a single-file moja.Upload (MaxEntries == 1). Without it only numbers are sent. |
| `Src` | `string` | Src is an initial image URL. |
| `Aspect` | `string` | Aspect is "free" (default), "original", or "W:H" (e.g. "16:9"). |
| `Aspects` | `[]ImageCropperAspect` | Aspects lists aspect ratio choices shown as buttons. |
| `Shape` | `string` | Shape is "rectangle" (default) or "circle". |
| `Width` | `int` | Width is the maximum output width in pixels (default 2048). |
| `Format` | `string` | Format is "jpeg" (default), "png" or "webp". |
| `Quality` | `int` | Quality is JPEG/WebP quality 1..100 (default 85). |
| `MinWidth` | `int` | MinWidth and MinHeight are the minimum crop dimensions in pixels (default 1). |
| `MinHeight` | `int` |  |
| `MaxZoom` | `int` | MaxZoom is the maximum zoom factor (default 8). |
| `Tools` | `[]string` | Tools lists enabled tools: zoom, straighten, turn, flip, reset. Nil enables all five; an empty non-nil slice disables all tools. |
| `Guides` | `string` | Guides controls rule-of-thirds lines: "active" (default), "always" or "none". |
| `StageClass` | `string` | On the ground. `h-96` makes it higher; it is `h-72`. |
| `Hint` | `string` | Under the button that chooses a picture. |
| `ApplyLabel` | `string` | The button that takes the part in the frame. |
| `OnDone` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CroppedImage`

`CroppedImage(p CroppedImageProps)`

CroppedImage displays a non-destructive cropped view of an image using its crop numbers, falling back to the full image when no valid crop is given.

| Field | Type | Description |
| --- | --- | --- |
| `Src` | `string` |  |
| `Crop` | `*ImageCrop` |  |
| `CropJSON` | `string` |  |
| `Alt` | `string` | Empty for a picture that says nothing new. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ImageCrop`

ImageCrop holds the validated crop rectangle and transforms in source pixels.

| Field | Type | Description |
| --- | --- | --- |
| `X` | `int` |  |
| `Y` | `int` |  |
| `Width` | `int` |  |
| `Height` | `int` |  |
| `Rotate` | `float64` |  |
| `Flip` | `bool` |  |
| `SourceWidth` | `int` |  |
| `SourceHeight` | `int` |  |

### `ui.ImageCropperAspect`

ImageCropperAspect is one aspect ratio button shown below the stage. Label defaults to "Free", "Original", or Value when empty.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |

### `ui.ImageCropperRead`

`ImageCropperRead(text string) (ImageCrop, bool)`

ImageCropperRead parses and validates a JSON crop string from the browser.

### `ui.ImageCropperValid`

`ImageCropperValid(c ImageCrop) (ImageCrop, bool)`

ImageCropperValid checks that a crop rectangle lies on the rotated source canvas.

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Tab` | Moves to the picture, then to the tools |
| `ArrowLeft`, `ArrowRight`, `ArrowUp`, `ArrowDown` | Moves the picture behind the frame |
| `+`, `-` | Brings the picture nearer or farther |
| `Shift + ArrowLeft`, `Shift + ArrowRight` | Makes the frame narrower or wider, when its size is free |
| `Shift + ArrowUp`, `Shift + ArrowDown` | Makes the frame lower or higher, when its size is free |
| `0` | Starts again with the whole picture |
