# File Upload

Eneo la kuangushia na kitufe cha upakiaji wa LiveView, chenye orodha ya faili, maendeleo, kusitisha, kujaribu tena, saizi, kukataliwa na picha ndogo.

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

## Usakinishaji

```bash
mix moja_ui.add file_upload
```

## Matumizi

```heex
<.file_upload id="files" upload={@uploads.files} on_cancel="cancel" />
```

Ita `allow_upload/3` kwenye LiveView yako na uweke kijenzi ndani ya fomu yenye `phx-change`.

## Ufikikaji

Eneo la kudondosha pia ni kitufe kwa watumiaji wa kibodi, na makosa yanaandikwa.

## Mifano

### Faili kadhaa, na picha ndogo

Faili kadhaa zenye hakikisho la picha.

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

### Umbo dogo

Toleo dogo kwa mstari wa fomu.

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

### Ndani ya fomu, hutumwa unapowasilisha

Faili zinatumwa fomu inapowasilishwa.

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

### Upakiaji wa polepole unaoshindikana mara moja

Upakiaji wa polepole unaoshindikana mara moja na unaweza kurudiwa.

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

### Faili zinazoingia kwa mwendo

Faili iliyochaguliwa inapanda kwenye orodha, na aikoni inainuka faili ikishikiliwa juu ya eneo.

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

### Kulia kwenda kushoto

Eneo la kudondosha linasomwa kutoka kulia.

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

## Kuhusu

HTML na hook yetu (`.FileUpload`), bila UI SDK. Inaonyesha `allow_upload` ya LiveView yako: faili, saizi, maendeleo, kukataliwa na picha ndogo. Upakiaji ni wa LiveView, kwa hiyo iweke ndani ya fomu yenye `phx-change`, kisha sitisha na utumie faili kama kawaida.

```heex
<form id="docs-form" phx-change="validate" phx-submit="save">
  <.file_upload id="docs" upload={@uploads.docs} on_cancel="cancel" />
</form>
```

Idadi ya faili na zinazokubaliwa zinatoka kwa `allow_upload` (`max_entries`, `accept`, `max_file_size`). Faili kubwa mno, ya aina isiyoruhusiwa au iliyozidi idadi huorodheshwa pamoja na sababu. Faili iliyoshindikana kupakiwa ina kitufe cha kujaribu tena. Kama kivinjari hakina tena faili hiyo, kichagua faili hufunguka. `compact` huonyesha kitufe na orodha tu. Baada ya kuunganishwa upya orodha huwa tupu; kama faili zilikuwa zimeorodheshwa, ujumbe unasema muunganisho ulipotea na zichaguliwe tena.

Ukiweka `animate` faili iliyochaguliwa inapanda kwenye orodha, na aikoni ya eneo inainuka faili ikishikiliwa juu yake. `icon` ni aikoni nyingine ya eneo hilo.

## Marejeo ya API

### `<.file_upload>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho; ni lazima. |
| `upload` (Inahitajika) | `Phoenix.LiveView.UploadConfig` | `—` | upakiaji kutoka `allow_upload`; ni lazima. |
| `on_cancel` (Inahitajika) | `any` | `—` | jina la tukio au `JS`, hutumwa na `phx-value-ref`; ni lazima. |
| `target` | `any` | `nil` | `phx-target` ya `on_cancel`. |
| `label` | `string` | `nil` | maandishi ya kitufe. |
| `description` | `string` | `nil` | mstari unaoeleza kinachoruhusiwa. |
| `compact` | `boolean` | `false` | kitufe na orodha, bila eneo la kuangushia. |
| `preview` | `boolean` | `true` | picha ndogo ya faili ya picha; ikiwa kivinjari hakiwezi kuionyesha, aikoni huonekana badala yake. |
| `icon` | `string` | `"upload"` | aikoni ya eneo la kudondoshea. |
| `animate` | `boolean` | `false` | faili iliyochaguliwa inapanda kwenye orodha, na eneo linajibu faili ikishikiliwa juu yake. |
| `disabled` | `boolean` | `false` | imezimwa. |
| `errors` | `list` | `[]` | ujumbe wako mwenyewe wa hitilafu. |
| `error_text` | `any` | `nil` | kitendakazi kinachogeuza hitilafu ya upakiaji kuwa maandishi. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine za HTML. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. `Tab` hufikia ingizo la faili, kisha vitufe vya kila faili. `Enter` au `Space` kwenye ingizo hufungua kichagua faili. Faili ikiondolewa, kitovu huhamia kwenye kitufe cha faili inayofuata au kurudi kwenye ingizo.
