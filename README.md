# modelfusion

Connecting AI models to a TypeScript application means handling provider APIs, streamed responses, and model output validation. modelfusion provides a shared API for these tasks across supported providers, including OpenAI, Ollama, and llama.cpp.

## Features

- Generate text or consume streamed output with `generateText` and `streamText`.
- Generate structured objects with TypeScript type inference and response validation.
- Work with image generation, vision, speech, and embedding models through supported integrations.
- Inspect model calls through observability hooks and logging.
- Handle transient failures and request limits with automatic retries and throttling.

## Installation

Install the library in your JavaScript or TypeScript project:

```sh
npm install modelfusion
```

To run the TypeScript example below, install the development tools:

```sh
npm install --save-dev typescript tsx @types/node
```

## Usage

Set an API key for the provider you want to use. This example uses OpenAI:

```sh
export OPENAI_API_KEY="your-api-key"
```

**Keep API keys on the server.** Do not commit them or include them in browser code.

Save this as `example.ts`:

```ts
import { generateText, openai } from "modelfusion";

async function main() {
  const prompt =
    process.argv[2] ?? "Write a short story about a robot learning to love.";

  const text = await generateText({
    model: openai.CompletionTextGenerator({
      model: "gpt-3.5-turbo-instruct",
    }),
    prompt,
  });

  console.log(text);
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

Run it with a prompt:

```sh
npx tsx example.ts "Explain TypeScript generics with a short example."
```

The example uses the completion model shown in the upstream project. Check that your provider account still supports it before running; model availability and API charges depend on the provider. Other model families may require a different model constructor or prompt format.

## License

MIT. This project is based on [vercel/modelfusion](https://github.com/vercel/modelfusion), which is also licensed under MIT. Retain the original copyright and permission notices when distributing copies or substantial portions of the upstream code.
