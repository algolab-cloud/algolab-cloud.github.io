# Attachment

A file, image or link attached to a message or a form, with its size, orientation and state: idle, uploading, processing, error or done.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ attachmentDemo() {
	<div id="example" class="flex w-full max-w-md flex-col gap-3 p-6">
		@ui.Attachment(ui.AttachmentProps{Class: "w-full"}) {
			@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "file-text"})
			}
			@ui.AttachmentContent(ui.PartProps{}) {
				@ui.AttachmentTitle(ui.PartProps{}) {
					site-survey.pdf
				}
				@ui.AttachmentDescription(ui.PartProps{}) {
					2.4 MB
				}
			}
			@ui.AttachmentActions(ui.PartProps{}) {
				@ui.AttachmentAction(ui.AttachmentActionProps{Label: "Remove site-survey.pdf"}) {
					@ui.Icon(ui.IconProps{Name: "x"})
				}
			}
		}
		@ui.Attachment(ui.AttachmentProps{Class: "w-full"}) {
			@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "image"})
			}
			@ui.AttachmentContent(ui.PartProps{}) {
				@ui.AttachmentTitle(ui.PartProps{}) {
					entrance-photo.jpg
				}
				@ui.AttachmentDescription(ui.PartProps{}) {
					860 KB
				}
			}
			@ui.AttachmentActions(ui.PartProps{}) {
				@ui.AttachmentAction(ui.AttachmentActionProps{Label: "Remove entrance-photo.jpg"}) {
					@ui.Icon(ui.IconProps{Name: "x"})
				}
			}
		}
		@ui.Attachment(ui.AttachmentProps{State: "uploading", Class: "w-full"}) {
			@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
				@ui.Spinner(ui.SpinnerProps{})
			}
			@ui.AttachmentContent(ui.PartProps{}) {
				@ui.AttachmentTitle(ui.PartProps{}) {
					quote-march.xlsx
				}
				@ui.AttachmentDescription(ui.PartProps{}) {
					Uploading, 64%
				}
			}
			@ui.AttachmentActions(ui.PartProps{}) {
				@ui.AttachmentAction(ui.AttachmentActionProps{Label: "Cancel the upload"}) {
					@ui.Icon(ui.IconProps{Name: "x"})
				}
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add attachment
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.attachment>
  <.attachment_media><.icon name="file-text" /></.attachment_media>
  <.attachment_content>
    <.attachment_title>report.pdf</.attachment_title>
    <.attachment_description>1.2 MB</.attachment_description>
  </.attachment_content>
</.attachment>
```

`state` is `idle`, `uploading`, `processing`, `error` or `done`.

## Composition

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

Only the parts you need are required.

## Accessibility

Give every icon-only `attachment_action` and every `attachment_trigger` a `label`. Name an `attachment_group` with `aria-label`: it takes keyboard focus so it can be scrolled. Say the error in words, not only with a red border.

## Examples

### Images

variant="image" shows the picture itself, as a tile above its name.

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

```templ
package main

import (
	"fmt"
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ attachmentImage() {
	{{
		photos := []struct {
			name string
			hue  int
		}{
			{"hill.jpg", 205},
			{"farm.jpg", 140},
			{"sunset.jpg", 30},
		}
	}}
	<div id="example" class="w-full min-w-0 p-6">
		@ui.AttachmentGroup(ui.PartProps{Attrs: templ.Attributes{"aria-label": "Photos"}}) {
			for _, photo := range photos {
				@ui.Attachment(ui.AttachmentProps{Orientation: "vertical"}) {
					@ui.AttachmentMedia(ui.AttachmentMediaProps{Variant: "image"}) {
						<img src={ attachmentScene(photo.hue) } alt=""/>
					}
					@ui.AttachmentContent(ui.PartProps{}) {
						@ui.AttachmentTitle(ui.PartProps{}) {
							{ photo.name }
						}
						@ui.AttachmentDescription(ui.PartProps{}) {
							JPG
						}
					}
					@ui.AttachmentTrigger(ui.AttachmentTriggerProps{Label: fmt.Sprintf("Open %v", photo.name)})
				}
			}
		}
	</div>
}

func attachmentScene(hue int) templ.SafeURL {
	svg := fmt.Sprintf(
		`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 120">`+
			`<rect width="160" height="120" fill="hsl(%d 40%% 82%%)"/>`+
			`<circle cx="118" cy="34" r="16" fill="hsl(%d 60%% 94%%)"/>`+
			`<path d="M0 120 52 52l34 44 22-26 52 50z" fill="hsl(%d 28%% 42%%)"/></svg>`,
		hue, hue, hue,
	)
	return templ.SafeURL(drawing(svg))
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

### States, sizes and orientation

Every state of a file, the three sizes and the tile shape on one screen.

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

```templ
package main

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ attachmentStates() {
	<div id="example" class="flex w-full max-w-xl flex-col gap-6 p-6">
		<div class="flex flex-col items-start gap-3">
			@ui.Attachment(ui.AttachmentProps{State: "idle"}) {
				@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
					@ui.Icon(ui.IconProps{Name: "plus"})
				}
				@ui.AttachmentContent(ui.PartProps{}) {
					@ui.AttachmentTitle(ui.PartProps{}) {
						Add a file
					}
					@ui.AttachmentDescription(ui.PartProps{}) {
						Drop it here
					}
				}
				@ui.AttachmentTrigger(ui.AttachmentTriggerProps{Label: "Add a file"})
			}
			@ui.Attachment(ui.AttachmentProps{State: "uploading"}) {
				@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
					@ui.Spinner(ui.SpinnerProps{})
				}
				@ui.AttachmentContent(ui.PartProps{}) {
					@ui.AttachmentTitle(ui.PartProps{}) {
						budget-2027.pdf
					}
					@ui.AttachmentDescription(ui.PartProps{}) {
						42%
					}
				}
			}
			@ui.Attachment(ui.AttachmentProps{State: "processing"}) {
				@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
					@ui.Spinner(ui.SpinnerProps{})
				}
				@ui.AttachmentContent(ui.PartProps{}) {
					@ui.AttachmentTitle(ui.PartProps{}) {
						meeting-notes.txt
					}
					@ui.AttachmentDescription(ui.PartProps{}) {
						Reading the file
					}
				}
			}
			@ui.Attachment(ui.AttachmentProps{State: "error"}) {
				@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
					@ui.Icon(ui.IconProps{Name: "circle-alert"})
				}
				@ui.AttachmentContent(ui.PartProps{}) {
					@ui.AttachmentTitle(ui.PartProps{}) {
						holiday.exe
					}
					@ui.AttachmentDescription(ui.PartProps{}) {
						This kind of file is not allowed
					}
				}
				@ui.AttachmentActions(ui.PartProps{}) {
					@ui.AttachmentAction(ui.AttachmentActionProps{Label: "Remove"}) {
						@ui.Icon(ui.IconProps{Name: "x"})
					}
				}
			}
			@ui.Attachment(ui.AttachmentProps{State: "done"}) {
				@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
					@ui.Icon(ui.IconProps{Name: "scroll-text"})
				}
				@ui.AttachmentContent(ui.PartProps{}) {
					@ui.AttachmentTitle(ui.PartProps{}) {
						contract.pdf
					}
					@ui.AttachmentDescription(ui.PartProps{}) {
						1.2 MB
					}
				}
				@ui.AttachmentTrigger(ui.AttachmentTriggerProps{Label: "Open contract.pdf"})
			}
		</div>
		<div class="flex flex-col items-start gap-3">
			@ui.Attachment(ui.AttachmentProps{Size: "sm"}) {
				@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
					@ui.Icon(ui.IconProps{Name: "scroll-text"})
				}
				@ui.AttachmentContent(ui.PartProps{}) {
					@ui.AttachmentTitle(ui.PartProps{}) {
						A small one
					}
					@ui.AttachmentDescription(ui.PartProps{}) {
						96 KB
					}
				}
			}
			@ui.Attachment(ui.AttachmentProps{Size: "xs"}) {
				@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
					@ui.Icon(ui.IconProps{Name: "scroll-text"})
				}
				@ui.AttachmentContent(ui.PartProps{}) {
					@ui.AttachmentTitle(ui.PartProps{}) {
						An extra small one
					}
				}
			}
		</div>
		@ui.AttachmentGroup(ui.PartProps{}) {
			for n := 1; n <= 4; n++ {
				@ui.Attachment(ui.AttachmentProps{Orientation: "vertical"}) {
					@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
						@ui.Icon(ui.IconProps{Name: "scroll-text"})
					}
					@ui.AttachmentContent(ui.PartProps{}) {
						@ui.AttachmentTitle(ui.PartProps{}) {
							{ fmt.Sprintf("Page %v", n) + ".pdf" }
						}
						@ui.AttachmentDescription(ui.PartProps{}) {
							{ strconv.Itoa(n*120) + " KB" }
						}
					}
				}
			}
		}
	</div>
}
```

### Sizes

default, sm and xs.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ attachmentSizes() {
	<div id="example" class="flex w-full max-w-sm flex-col gap-3 p-6">
		@ui.Attachment(ui.AttachmentProps{Class: "w-full"}) {
			@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "file-text"})
			}
			@ui.AttachmentContent(ui.PartProps{}) {
				@ui.AttachmentTitle(ui.PartProps{}) {
					Default size
				}
				@ui.AttachmentDescription(ui.PartProps{}) {
					1.2 MB
				}
			}
		}
		@ui.Attachment(ui.AttachmentProps{Size: "sm", Class: "w-full"}) {
			@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "file-text"})
			}
			@ui.AttachmentContent(ui.PartProps{}) {
				@ui.AttachmentTitle(ui.PartProps{}) {
					Small
				}
				@ui.AttachmentDescription(ui.PartProps{}) {
					1.2 MB
				}
			}
		}
		@ui.Attachment(ui.AttachmentProps{Size: "xs", Class: "w-full"}) {
			@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "file-text"})
			}
			@ui.AttachmentContent(ui.PartProps{}) {
				@ui.AttachmentTitle(ui.PartProps{}) {
					Extra small
				}
				@ui.AttachmentDescription(ui.PartProps{}) {
					1.2 MB
				}
			}
		}
	</div>
}
```

### Group

A row that scrolls sideways and takes keyboard focus, for many files.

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

```templ
package main

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ attachmentGroup() {
	<div id="example" class="w-full max-w-sm p-6">
		@ui.AttachmentGroup(ui.PartProps{Attrs: templ.Attributes{"aria-label": "Monthly reports"}}) {
			for n := 1; n <= 6; n++ {
				@ui.Attachment(ui.AttachmentProps{Size: "sm", Class: "w-52 shrink-0"}) {
					@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
						@ui.Icon(ui.IconProps{Name: "file-text"})
					}
					@ui.AttachmentContent(ui.PartProps{}) {
						@ui.AttachmentTitle(ui.PartProps{}) {
							{ fmt.Sprintf("Report %v", n) + ".pdf" }
						}
						@ui.AttachmentDescription(ui.PartProps{}) {
							{ strconv.Itoa(n*140) + " KB" }
						}
					}
				}
			}
		}
	</div>
}
```

### Whole card as a button

attachment_trigger makes the whole file one control while its remove button stays separate.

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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openAttachmentTrigger() Example { return &attachmentTrigger{} }

type attachmentTrigger struct {
	opened bool
}

func (a *attachmentTrigger) handle(e *Event) {
	if e.Name == "open" {
		a.opened = true
	}
}

templ (a *attachmentTrigger) view() {
	<div id="example" class="flex w-full max-w-sm flex-col gap-3 p-6">
		@ui.Attachment(ui.AttachmentProps{Class: "w-full"}) {
			@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "file-text"})
			}
			@ui.AttachmentContent(ui.PartProps{}) {
				@ui.AttachmentTitle(ui.PartProps{}) {
					contract.pdf
				}
				@ui.AttachmentDescription(ui.PartProps{}) {
					Press to open
				}
			}
			@ui.AttachmentActions(ui.PartProps{}) {
				@ui.AttachmentAction(ui.AttachmentActionProps{Label: "Remove contract.pdf"}) {
					@ui.Icon(ui.IconProps{Name: "x"})
				}
			}
			@ui.AttachmentTrigger(ui.AttachmentTriggerProps{
				Label: "Open contract.pdf",
				Attrs: moja.OnClick(moja.Post("open")),
			})
		}
		<p role="status" class="text-sm text-muted-foreground">
			if a.opened {
				The server opened the file.
			} else {
				Nothing opened yet.
			}
		</p>
	</div>
}
```

### A LiveView upload

A real LiveView upload: choose files and watch the progress.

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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"errors"
	"fmt"
	"math"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openAttachmentUpload() Example {
	return &attachmentUpload{
		files: moja.NewUpload(moja.UploadOptions{
			Name:        "files",
			Accept:      []string{".png", ".jpg", ".jpeg", ".txt", ".pdf"},
			MaxEntries:  3,
			MaxFileSize: 200_000,
			Auto:        true,
		}),
	}
}

type attachmentUpload struct {
	files *moja.Upload
}

func (u *attachmentUpload) uploads() []*moja.Upload { return []*moja.Upload{u.files} }

func (u *attachmentUpload) handle(e *Event) {
	if e.Name == "cancel" {
		u.files.Cancel(e.get("ref"))
	}
}

templ (u *attachmentUpload) view() {
	{{ btnCls, _ := ui.ButtonClasses("outline", "") }}
	<div id="example" class="flex w-full max-w-md flex-col gap-4 p-6">
		<form id="example-form" { moja.On("change", moja.Post("validate"))... } class="flex flex-col gap-3">
			@moja.FileInput(u.files, templ.Attributes{"class": "peer sr-only"})
			<label
				for={ u.files.ID }
				class={ moja.CN(btnCls, "peer-focus-visible:outline-2 peer-focus-visible:outline-offset-2 peer-focus-visible:outline-ring") }
				data-testid="pick-file"
			>
				@ui.Icon(ui.IconProps{Name: "plus"})
				Choose files
			</label>
			<p class="text-xs text-muted-foreground">
				Images, text or PDF, up to 200 KB each.
			</p>
		</form>
		if u.files.Err() != nil {
			<p class="text-sm text-destructive" role="alert" data-testid="upload-error">
				{ attachmentUploadErrorText(ctx, u.files.Err()) }
			</p>
		}
		<div id="example-list" class="flex flex-col items-start gap-3">
			for _, entry := range u.files.Entries {
				{{ state := attachmentUploadState(entry) }}
				@ui.Attachment(ui.AttachmentProps{ID: "example-" + entry.Ref, State: state}) {
					@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
						if state == "uploading" {
							@ui.Spinner(ui.SpinnerProps{})
						}
						if state == "error" {
							@ui.Icon(ui.IconProps{Name: "circle-alert"})
						}
						if state == "done" {
							@ui.Icon(ui.IconProps{Name: "scroll-text"})
						}
					}
					@ui.AttachmentContent(ui.PartProps{}) {
						@ui.AttachmentTitle(ui.PartProps{}) {
							{ entry.Name }
						}
						@ui.AttachmentDescription(ui.PartProps{Attrs: attachmentUploadRoleAttrs(state)}) {
							{ attachmentUploadDescribe(ctx, entry) }
						}
					}
					@ui.AttachmentActions(ui.PartProps{}) {
						@ui.AttachmentAction(ui.AttachmentActionProps{
							Label: fmt.Sprintf("Remove %v", entry.Name),
							Attrs: moja.Attrs(moja.OnClick(moja.Post("cancel")), templ.Attributes{"phx-value-ref": entry.Ref}),
						}) {
							@ui.Icon(ui.IconProps{Name: "x"})
						}
					}
				}
			}
		</div>
	</div>
}

func attachmentUploadErrorText(ctx context.Context, err error) string {
	switch {
	case errors.Is(err, moja.ErrTooLarge):
		return "The file is larger than 200 KB"
	case errors.Is(err, moja.ErrNotAccepted):
		return "This kind of file is not allowed"
	case errors.Is(err, moja.ErrTooManyFiles):
		return "Too many files"
	default:
		return "The file could not be uploaded"
	}
}

func attachmentUploadState(e *moja.UploadEntry) string {
	switch {
	case e.Err != nil:
		return "error"
	case e.Done:
		return "done"
	default:
		return "uploading"
	}
}

func attachmentUploadDescribe(ctx context.Context, e *moja.UploadEntry) string {
	if e.Err != nil {
		return attachmentUploadErrorText(ctx, e.Err)
	}
	if e.Done {
		if e.Size < 1000 {
			return fmt.Sprintf("%d B", e.Size)
		}
		return fmt.Sprintf("%.1f KB", math.Round(float64(e.Size)/100.0)/10.0)
	}
	return fmt.Sprintf("%d%%", e.Progress())
}

func attachmentUploadRoleAttrs(state string) templ.Attributes {
	if state == "error" {
		return templ.Attributes{"role": "alert"}
	}
	return nil
}
```

### Right to left

The media moves to the right and the actions to the left.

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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ attachmentRTL() {
	<div id="example" dir="rtl" class="w-full max-w-sm p-6">
		@ui.Attachment(ui.AttachmentProps{Class: "w-full"}) {
			@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "file-text"})
			}
			@ui.AttachmentContent(ui.PartProps{}) {
				@ui.AttachmentTitle(ui.PartProps{}) {
					contract.pdf
				}
				@ui.AttachmentDescription(ui.PartProps{}) {
					1.2 MB
				}
			}
			@ui.AttachmentActions(ui.PartProps{}) {
				@ui.AttachmentAction(ui.AttachmentActionProps{Label: "Remove"}) {
					@ui.Icon(ui.IconProps{Name: "x"})
				}
			}
		}
	</div>
}
```

## About

Markup only, no JavaScript. The look is shadcn/ui new-york v4's `attachment`
and its parts:

    <.attachment state="uploading" id="a1">
      <.attachment_media><.spinner /></.attachment_media>
      <.attachment_content>
        <.attachment_title>report.pdf</.attachment_title>
        <.attachment_description>42%</.attachment_description>
      </.attachment_content>
      <.attachment_actions>
        <.attachment_action label="Remove" phx-click="remove"><.icon name="x" /></.attachment_action>
      </.attachment_actions>
    </.attachment>

`state` is `idle` (a dashed drop target), `uploading`, `processing`, `error`
or `done`. The media pulses while a file is `uploading` or `processing`, and
those two states set `aria-busy="true"`. An `error` state reddens the border,
the media and the description. `size` is `default`, `sm` or `xs`;
`orientation` is `horizontal` or `vertical` (a small tile, for images).

`attachment_media` holds an icon, a spinner or an `<img>` (`variant="image"`,
dimmed until the file is done). `attachment_trigger` makes the whole
attachment one button or link, laid over the content; its `label` is required
because the trigger has no text of its own. `attachment_actions` and
`attachment_action` (a ghost `icon-xs` `button`) sit above the trigger, so
they stay clickable. `attachment_group` is a row that scrolls sideways; it is a
tab stop, so a keyboard can scroll it. Name it with `aria-label`.

In place of shadcn's `shimmer` on the title, the media has `animate-pulse`, which
stops under `prefers-reduced-motion`: a pulsing title fades below 4.5:1 contrast. It also uses `scroll-fade-x`, which is not a
Tailwind utility; the group scrolls without a fade.

## API Reference

### `<.attachment>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `state` | `"idle" \| "uploading" \| "processing" \| "error" \| "done"` | `"done"` | `idle` (a dashed drop target), `uploading`, `processing`, `error` or `done`. |
| `size` | `"default" \| "sm" \| "xs"` | `"default"` |  |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `attachment_media`, `attachment_content`, `attachment_actions`, `attachment_trigger`. |

### `<.attachment_media>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"icon" \| "image"` | `"icon"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An icon, a `spinner`, or an `<img>` with `variant="image"`. |

### `<.attachment_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `attachment_title` and `attachment_description`. |

### `<.attachment_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.attachment_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.attachment_actions>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `attachment_action`s. |

### `<.attachment_action>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "secondary" \| "outline" \| "ghost" \| "link" \| "destructive"` | `"ghost"` |  |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"icon-xs"` |  |
| `label` | `string` | `nil` | The accessible name. Required for the icon sizes, which show no text. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `button`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.attachment_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` (Required) | `string` | `—` | The accessible name. The trigger has no text of its own, so it is required. |
| `navigate` | `string` | `nil` |  |
| `patch` | `string` | `nil` |  |
| `href` | `string` | `nil` |  |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.attachment_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `attachment`s. |

## API Reference (Go)

### `ui.Attachment`

`Attachment(p AttachmentProps)`

Attachment renders the outer frame carrying state, size and orientation for its parts.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `State` | `string` | idle, uploading, processing, error or done (default). |
| `Size` | `string` | default, sm or xs. |
| `Orientation` | `string` | horizontal (default) or vertical. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AttachmentMedia`

`AttachmentMedia(p AttachmentMediaProps)`

AttachmentMedia holds an icon, spinner or thumbnail.

| Field | Type | Description |
| --- | --- | --- |
| `Variant` | `string` | icon (default) or image. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AttachmentContent`

`AttachmentContent(p PartProps)`

AttachmentContent holds AttachmentTitle and AttachmentDescription.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AttachmentTitle`

`AttachmentTitle(p PartProps)`

AttachmentTitle renders the file name, truncated when it does not fit.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AttachmentDescription`

`AttachmentDescription(p PartProps)`

AttachmentDescription renders the secondary line under AttachmentTitle.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AttachmentActions`

`AttachmentActions(p PartProps)`

AttachmentActions holds AttachmentAction buttons above any AttachmentTrigger.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AttachmentAction`

`AttachmentAction(p AttachmentActionProps)`

AttachmentAction renders a small ghost Button for removing, retrying or downloading.

| Field | Type | Description |
| --- | --- | --- |
| `Variant` | `string` | Variant of the underlying Button. Defaults to "ghost". |
| `Size` | `string` | Size of the underlying Button. Defaults to "icon-xs". |
| `Label` | `string` | The accessible name. Required for the icon sizes, which show no text. |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AttachmentTrigger`

`AttachmentTrigger(p AttachmentTriggerProps)`

AttachmentTrigger lays a button or link over the whole Attachment.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | Label is the required accessible name. |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |
| `Type` | `string` | button (default), submit or reset. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AttachmentGroup`

`AttachmentGroup(p PartProps)`

AttachmentGroup renders a horizontally scrollable row of Attachments.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. The trigger and the actions are ordinary buttons or
