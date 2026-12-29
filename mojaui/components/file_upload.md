# File Upload

A drop area and button for a LiveView upload, listing the files with progress, cancel, retry, sizes, refusals and picture previews.

```elixir
defmodule MyAppWeb.FileUploadSingle do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileUpload

  def mount(socket) do
    {:ok,
     allow_upload(socket, :files,
       accept: ~w(.pdf),
       max_entries: 1,
       max_file_size: 500_000,
       auto_upload: true
     )}
  end

  def handle_event("validate", _params, socket), do: {:noreply, socket}

  def handle_event("cancel", %{"ref" => ref}, socket),
    do: {:noreply, cancel_upload(socket, :files, ref)}

  def render(assigns) do
    ~H"""
    <form id={"#{@id}-form"} class="w-full max-w-md p-6" phx-change="validate" phx-target={@myself}>
      <.file_upload
        id={"#{@id}-files"}
        upload={@uploads.files}
        on_cancel="cancel"
        target={@myself}
      />
    </form>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add file_upload
```

## Usage

```heex
<.file_upload id="files" upload={@uploads.files} on_cancel="cancel" />
```

Call `allow_upload/3` in your LiveView and put the component inside a form with `phx-change`.

## Accessibility

The drop area is also a button for keyboard users, and errors are written out.

## Examples

### Several files, with picture previews

Several files with picture previews.

```elixir
defmodule MyAppWeb.FileUploadSeveral do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileUpload

  def mount(socket) do
    {:ok,
     allow_upload(socket, :files,
       accept: ~w(.png .jpg .jpeg .pdf .txt),
       max_entries: 3,
       max_file_size: 2_000_000,
       auto_upload: true
     )}
  end

  def handle_event("validate", _params, socket), do: {:noreply, socket}

  def handle_event("cancel", %{"ref" => ref}, socket),
    do: {:noreply, cancel_upload(socket, :files, ref)}

  def render(assigns) do
    ~H"""
    <form id={"#{@id}-form"} class="w-full max-w-md p-6" phx-change="validate" phx-target={@myself}>
      <.file_upload
        id={"#{@id}-files"}
        upload={@uploads.files}
        on_cancel="cancel"
        target={@myself}
        description="Pictures, PDF or text. Up to 3 files of 2 MB."
      />
    </form>
    """
  end
end
```

### A compact form

A small version for a row in a form.

```elixir
defmodule MyAppWeb.FileUploadCompact do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileUpload

  def mount(socket) do
    {:ok,
     allow_upload(socket, :files,
       accept: :any,
       max_entries: 4,
       max_file_size: 2_000_000,
       auto_upload: true
     )}
  end

  def handle_event("validate", _params, socket), do: {:noreply, socket}

  def handle_event("cancel", %{"ref" => ref}, socket),
    do: {:noreply, cancel_upload(socket, :files, ref)}

  def render(assigns) do
    ~H"""
    <form id={"#{@id}-form"} class="w-full max-w-md p-6" phx-change="validate" phx-target={@myself}>
      <.file_upload
        id={"#{@id}-files"}
        upload={@uploads.files}
        on_cancel="cancel"
        target={@myself}
        compact
        label="Attach"
      />
    </form>
    """
  end
end
```

### In a form, sent on submit

Files are sent when the form is submitted.

```elixir
defmodule MyAppWeb.FileUploadForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.FileUpload
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  def mount(socket) do
    {:ok,
     socket
     |> assign(subject: "", errors: [], sent: nil)
     |> allow_upload(:receipts,
       accept: ~w(.png .jpg .jpeg .pdf),
       max_entries: 2,
       max_file_size: 2_000_000
     )}
  end

  def handle_event("validate", %{"subject" => subject}, socket),
    do: {:noreply, assign(socket, subject: subject, errors: [], sent: nil)}

  def handle_event("cancel", %{"ref" => ref}, socket),
    do: {:noreply, cancel_upload(socket, :receipts, ref)}

  def handle_event("save", %{"subject" => subject}, socket) do
    case consume_uploaded_entries(socket, :receipts, fn _meta, entry ->
           {:ok, entry.client_name}
         end) do
      [] ->
        errors = ["Attach the receipt"]
        {:noreply, assign(socket, subject: subject, errors: errors)}

      names ->
        {:noreply, assign(socket, subject: "", errors: [], sent: length(names))}
    end
  end

  def render(assigns) do
    ~H"""
    <form
      id={"#{@id}-form"}
      class="flex w-full max-w-md flex-col gap-4 p-6"
      phx-change="validate"
      phx-submit="save"
      phx-target={@myself}
    >
      <div class="flex flex-col gap-2">
        <.label for={"#{@id}-subject"}>What it was for</.label>
        <.input type="text" id={"#{@id}-subject"} name="subject" value={@subject} />
      </div>
      <.file_upload
        id={"#{@id}-receipts"}
        upload={@uploads.receipts}
        on_cancel="cancel"
        target={@myself}
        errors={@errors}
      />
      <div class="flex items-center gap-3">
        <.button type="submit" class="max-sm:h-10">Send</.button>
        <p :if={@sent} class="text-sm text-muted-foreground" role="status">
          {ngettext("Sent with %{count} file", "Sent with %{count} files", @sent,
            count: @sent
          )}
        </p>
      </div>
    </form>
    """
  end
end
```

### A slow upload that fails once

A slow upload that fails once and can be tried again.

```elixir
defmodule MyAppWeb.FileUploadRetry.Writer do
  # Takes a while over each piece, and loses the connection on every first try.
  @behaviour Phoenix.LiveView.UploadWriter

  def init(tries), do: {:ok, %{try: :atomics.add_get(tries, 1, 1), pieces: 0}}

  def meta(state), do: state

  def write_chunk(_data, state) do
    Process.sleep(150)

    if rem(state.try, 2) == 1 and state.pieces == 3,
      do: {:error, :connection_lost, state},
      else: {:ok, %{state | pieces: state.pieces + 1}}
  end

  def close(state, _reason), do: {:ok, state}
end

defmodule MyAppWeb.FileUploadRetry do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileUpload

  alias MyAppWeb.FileUploadRetry.Writer

  def mount(socket) do
    tries = :atomics.new(1, [])

    {:ok,
     allow_upload(socket, :files,
       accept: :any,
       max_entries: 1,
       max_file_size: 2_000_000,
       chunk_size: 16_000,
       auto_upload: true,
       writer: fn _name, _entry, _socket -> {Writer, tries} end
     )}
  end

  def handle_event("validate", _params, socket), do: {:noreply, socket}

  def handle_event("cancel", %{"ref" => ref}, socket),
    do: {:noreply, cancel_upload(socket, :files, ref)}

  def render(assigns) do
    ~H"""
    <form id={"#{@id}-form"} class="w-full max-w-md p-6" phx-change="validate" phx-target={@myself}>
      <.file_upload id={"#{@id}-files"} upload={@uploads.files} on_cancel="cancel" target={@myself} />
    </form>
    """
  end
end
```

### Files that move in

A chosen file rises into the list, and the icon lifts while a file is held over the area.

```elixir
defmodule MyAppWeb.FileUploadAnimated do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileUpload

  @impl true
  def mount(socket) do
    {:ok,
     allow_upload(socket, :files,
       accept: ~w(.png .jpg .jpeg .pdf .txt),
       max_entries: 3,
       max_file_size: 2_000_000,
       auto_upload: true
     )}
  end

  @impl true
  def handle_event("validate", _params, socket), do: {:noreply, socket}

  def handle_event("cancel", %{"ref" => ref}, socket),
    do: {:noreply, cancel_upload(socket, :files, ref)}

  @impl true
  def render(assigns) do
    ~H"""
    <form id={"#{@id}-form"} class="w-full max-w-md p-6" phx-change="validate" phx-target={@myself}>
      <.file_upload
        id={"#{@id}-files"}
        upload={@uploads.files}
        on_cancel="cancel"
        target={@myself}
        icon="image"
        animate
      />
    </form>
    """
  end
end
```

### Right to left

The drop area reads from the right.

```elixir
defmodule MyAppWeb.FileUploadRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FileUpload

  def mount(socket),
    do:
      {:ok,
       socket
       |> assign(:tick, 0)
       |> allow_upload(:files, accept: ~w(.jpg .png .pdf), max_entries: 3)}

  def handle_event("validate", _params, socket), do: {:noreply, socket}

  def handle_event("cancel", %{"ref" => ref}, socket),
    do: {:noreply, cancel_upload(socket, :files, ref)}

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-md p-6">
      <form id="upload-rtl-form" phx-change="validate" phx-target={@myself}>
        <.file_upload id="upload-rtl" upload={@uploads.files} on_cancel="cancel" target={@myself} />
      </form>
    </div>
    """
  end
end
```

## About

Markup plus a colocated hook (`.FileUpload`), no UI SDK. It draws an
`allow_upload` of your LiveView: the files, their sizes, progress, refusals
and a picture preview. The upload itself is LiveView's, so it goes in a form
with `phx-change`, and you cancel and consume the entries as always:

    <form id="docs-form" phx-change="validate" phx-submit="save">
      <.file_upload id="docs" upload={@uploads.docs} label="Documents" on_cancel="cancel" />
    </form>

    def handle_event("cancel", %{"ref" => ref}, socket),
      do: {:noreply, cancel_upload(socket, :docs, ref)}

Several files or one, and what is accepted, come from `allow_upload`
(`max_entries`, `accept`, `max_file_size`). A file that is too large, of the
wrong kind or one too many is listed with the reason. A file whose upload
failed has a retry button: it cancels the entry and uploads the same file
again. If the browser no longer has the file, the file chooser opens.

`compact` leaves out the drop area: a button and the list, still a drop target.
A picture gets a small preview unless `preview={false}`; one the browser cannot
show, such as a HEIC photo in most browsers, gets the icon of its kind.

With `animate` a chosen file rises into the list, and the icon of the drop area lifts
while a file is held over it. `icon` is another icon for that area.

Entries live in the LiveView process. After a reconnect the list is empty; if
files were listed, a message says the connection was lost and to choose them
again.

## API Reference

### `<.file_upload>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The element's id; the hook needs it. |
| `upload` (Required) | `Phoenix.LiveView.UploadConfig` | `—` | The upload from `allow_upload`, such as `@uploads.docs`. |
| `on_cancel` (Required) | `any` | `—` | An event name or `JS`, sent with `phx-value-ref`: call `cancel_upload/3` with it. Retry uses it too. |
| `target` | `any` | `nil` | `phx-target` of `on_cancel`. |
| `label` | `string` | `nil` | The button's text. Defaults to "Choose a file" or "Choose files". |
| `description` | `string` | `nil` | The line that says what is allowed. Defaults to the size limit, and the count. |
| `compact` | `boolean` | `false` | A button and the list, with no drop area. |
| `preview` | `boolean` | `true` | A small preview of a picture. |
| `icon` | `string` | `"upload"` | The icon of the drop area. |
| `animate` | `boolean` | `false` | A chosen file rises into the list, and the area answers a file held over it. |
| `disabled` | `boolean` | `false` |  |
| `errors` | `list` | `[]` | Messages of your own, such as "Attach the receipt" after a submit. |
| `error_text` | `any` | `nil` | A function from an upload error to text, for the errors of your own `validator`. `nil` from it keeps the built-in text. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. `Tab` reaches the file input, whose button shows the
