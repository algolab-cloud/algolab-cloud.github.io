# Test Results

Majaribio yaliyoendeshwa, kwa faili na kwa jaribio, pamoja na ujumbe wa kila lililoshindwa.

```elixir
defmodule MyAppWeb.TestResultsDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Trace

  @failure "Assertion with == failed\nleft:  1500\nright: 1350\n\ntest/orders_test.exs:42"

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :failure, @failure)

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.trace>
        <.trace_step
          id={"#{@id}-run"}
          icon="flask-conical"
          status="error"
          title="6 tests: 4 passed, 1 failed, 1 skipped"
          open
        >
          <.trace>
            <.trace_step
              id={"#{@id}-stock"}
              icon="file-code"
              title={gettext("%{file}, 2 tests", file: "stock_test.exs")}
            >
              <.trace>
                <.trace_step title="counts what was sold" />
                <.trace_step title="never goes below zero" />
              </.trace>
            </.trace_step>
            <.trace_step
              id={"#{@id}-orders"}
              icon="file-code"
              status="error"
              title={gettext("%{file}, 4 tests", file: "orders_test.exs")}
              open
            >
              <.trace>
                <.trace_step title="adds up the lines" />
                <.trace_step title="an empty order is refused" />
                <.trace_step
                  id={"#{@id}-failure"}
                  status="error"
                  title="takes the discount off"
                  open
                >
                  <.code_block id={"#{@id}-message"} code={@failure} variant="destructive" wrap />
                </.trace_step>
                <.trace_step status="skipped" title="prints the receipt" />
              </.trace>
            </.trace_step>
          </.trace>
        </.trace_step>
      </.trace>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add trace code_block
```

## Matumizi

```heex
<.trace>
  <.trace_step id="tests" status="error" title="Majaribio 3: 1 limefaulu, 1 limeshindwa, 1 limerukwa" open>
    <.trace>
      <.trace_step title="hujumlisha mistari" />
      <.trace_step id="failure" status="error" title="huondoa punguzo" open>
        <.code_block id="failure-message" code={@failure} variant="destructive" />
      </.trace_step>
      <.trace_step status="skipped" title="huchapisha risiti" />
    </.trace>
  </.trace_step>
</.trace>
```

Fungua njia ya kuelekea kila lililoshindwa na uache mengine yamefungwa. Idadi ziko kwenye kichwa, kwa hiyo huonekana bila kufungua chochote.

## Muundo

```text
trace
└── trace_step (uendeshaji)
    └── trace
        └── trace_step (moja kwa kila faili)
            └── trace
                └── trace_step (moja kwa kila jaribio)
                    └── code_block (kushindwa)
```

## Ufikikaji

Yaliyofaulu, yaliyoshindwa na yaliyorukwa hutofautiana kwa ikoni na kwa neno la visoma skrini, si kwa rangi tu.

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `trace` na `code_block`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
