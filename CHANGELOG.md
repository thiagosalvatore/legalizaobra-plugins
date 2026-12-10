# Changelog

## 0.5.2

- The Anthropic directory refused 0.5.1 because it added an image that the live
  version (0.3.5) does not have. Its automated review cannot check images or fonts,
  so a version must bundle exactly the ones the live version has.
- The Claude manifest's `icon` is back on the icon in `assets/`, and the copy in
  `.claude-plugin/` is gone. A test fails if the plugin bundles any image or font
  other than the live set.

## 0.5.1

- The Anthropic directory refused 0.5.0 because the plugin `README.md` wrote the
  icon's file paths in backticks. Its policy holds any bundled image whose path
  appears in a command, a script, or backticks or a code block. The README now
  describes the icon without naming the file. A test fails if any Markdown file in
  the plugin names a bundled image.
- The Claude manifest's `icon` is now `./.claude-plugin/icon.png`, where the
  directory looks for it. It is a copy of the OpenAI icon in `assets/`. When the
  icon changes, render the SVG to both files.

## 0.5.0

- Match the skills to backend PRs #101, #110, #111 and #139. The MCP server still
  lists 57 tools.
- `gerar-guia-darf`: show whether the Receita found the DARF payment
  (`darf_paid_at`, `darf_payment_checked_at`, and `unpaid_darf_periods` in
  `list_obras`). An overdue unpaid DARF is reissued with **Gerar nova guia** in the app.
- `simular-inss-e-orcamento`: quotes can be created and edited without a subscription.
  Sending a contract for signature needs one.
- `cadastrar-obra`: `create_obra_from_quote` needs a subscription and a client with
  CPF/CNPJ, e-mail and telefone. The plan's obra limit error is now in Portuguese.
- `visao-geral`: without a subscription, the user can also make quotes.

## 0.4.0

- Match the skills to the backend PR that adds the Mapa de obras and CRM tools. The
  MCP server now lists 57 tools.
- New skill `prospectar-obras`: search the Mapa de obras, add an obra to the CRM and
  follow the client there. Only company accounts with an active plan can use it.
- `visao-geral`: point to `prospectar-obras`, and confirm before taking a client off
  the CRM.
- CPF and CNPJ still never go through the chat.

## 0.3.5

- The icon is now 1024×1024. The Anthropic directory needs at least 512px, and the
  old 176px icon did not show in the listing.
- `assets/legalizaobra.svg` is the source of the icon. Render the PNG with
  `rsvg-convert -w 1024 -h 1024 assets/legalizaobra.svg -o assets/legalizaobra.png`.

## 0.3.4

- Match the skills to backend PRs #86 and #87. The MCP server now lists 47 tools.
- `get_billing_portal_link` is gone. The skills send the user to the app to
  subscribe or change plan.
- `get_obra` and `list_employees` return each pedreiro's name and ids, not their
  personal data. When the eSocial rejects a pedreiro, `enviar-obra-ao-esocial` shows
  the reason from the message and asks the user for the correct value.
- `docs/releasing.md`: update the review risks.

## 0.3.3

- Add the demo video for the OpenAI review as `review.demo_recording_url` in the root
  `plugin.json`. OpenAI requires it for an MCP review. A test checks that it is an
  HTTPS URL.

## 0.3.2

- Update the listing text to match 0.3.1. New pedreiros are registered in the app,
  and CPF and CNPJ never go through the chat.
- The `description` in all three manifests and in `.claude-plugin/marketplace.json`
  is now one sentence about what the plugin does. A test keeps the Claude marketplace
  `description` equal to the Claude manifest.
- Rewrite the plugin `README.md`. The Anthropic directory shows it as the listing
  description.
- Update the OpenAI `shortDescription`, `longDescription` and the pt-BR
  `description`.

## 0.3.1

- Match the skills to the MCP server after it stopped taking and returning CPF and
  CNPJ. The server now lists 48 tools.
- `gerenciar-pedreiros`: `add_new_employee_to_obra` and `create_employee` are gone.
  A new pedreiro is registered in the app, then added with
  `add_existing_employee_to_obra`.
- `cadastrar-obra` and `simular-inss-e-orcamento`: clients are found by name, and
  `create_client` and `create_quote_from_simulation` no longer take a `document`. The
  user enters the client's CPF/CNPJ in the app.
- `delete_document` is now `cancel_contract_signature`. `get_document` no longer
  returns the contract PDF; use `get_contract_preview_link`.
- `enviar-obra-ao-esocial`: the procuração step no longer reads
  `authorized_document`, and rejected pedreiros are shown without their CPF.
- `visao-geral`: the skills never ask the user for a CPF or a CNPJ.

## 0.3.0

- Add the Claude plugin. `plugins/legalizaobra` now has `.claude-plugin/plugin.json`,
  and the repository root has `.claude-plugin/marketplace.json`. Claude Code uses the
  same skills, `.mcp.json` and icon as Codex.
- Add the Anthropic directory listing fields (`icon`, `supportUrl`,
  `privacyPolicyUrl`, `termsOfServiceUrl`) and an MIT `LICENSE` for the package files.
- Add `repository` and `license` to all manifests. The tests keep the shared identity
  fields equal in all three manifests.
- Verified in Claude Code 2.1.287: install from the local marketplace, OAuth login,
  50 tools listed, and a read-only `get_my_account` call.
- Move the MCP endpoint in `mcp.json` and `.mcp.json` to
  `https://api.legalizaobra.com/mcp`.
- Add the OpenAI directory submission metadata to the root `plugin.json`: listing
  URLs, capabilities, three default prompts, `brandColor` `#146971`, the onboarding
  skill, review test cases, and publication settings for Brazil with a pt-BR
  translation. The Codex manifest repeats the listing fields.

## 0.2.0

- Add seven pt-BR workflow skills: `visao-geral`, `cadastrar-obra`,
  `simular-inss-e-orcamento`, `gerenciar-pedreiros`, `enviar-obra-ao-esocial`,
  `gerar-guia-darf`, `encerrar-obra`. They name the MCP server's real tools and say
  which calls file with the government and need the user's confirmation.
- Bundle the app icon (`assets/legalizaobra.png`) as `logo` and `composerIcon`.
- Declare `skills` in the Codex compatibility manifest and update the long description.
- Document the Codex 401 after login: Supabase could not sign the `openid` ID token
  with an HS256 key. Fixed by moving the project to ES256 signing keys.

## 0.1.1 — prepared source release

- Import the existing portable plugin and saved compatibility files into a
  multi-plugin repository layout, preserving the stable name and MCP endpoint.
- Align the Codex compatibility `.mcp.json` transport with the documented `http`
  spelling; retain `streamable-http` in portable `mcp.json`.
- Add a repository marketplace that requests authentication on installation.
- Add offline regression tests, packaging steps, OAuth diagnostics and branding
  instructions. No skills or Claude plugins are bundled yet.
- The original website icon is still missing. Live OAuth, MCP discovery, host
  loading and server behavior remain unverified. This source version is not
  automatically an uploaded private-plugin release or a public listing.

## 0.1.0

- Initial MCP-only LegalizaObra package, saved as a private personal plugin.
