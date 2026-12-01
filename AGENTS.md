<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

- Keep image-group data and SEO derivation in browser-safe data modules so page content, feed, and structured data share one source.
- Generate public gift exports in the Vite build hook and prerender only the public guide so crawlers receive complete HTML without adding runtime APIs.
- Use one stretched product link per gift and a separately layered sponsor control so overlays never nest interactive controls or change layout.
- Load uploaded font faces from asset pointers in the document head so font files remain CDN-managed rather than repository binaries.
- Resolve relative public asset URLs through the browser-safe asset URL module for cross-site embedding; keep development CSS local so preview edits remain visible.
- Shared-photo buy pills sit below prices within each stretched product link; single-photo pills remain on images within the gift link to avoid nested anchors.
- Use in-memory router history on foreign hosts so the guide renders when its markup is embedded in another site's page.
- Ship a router-free embed bundle (public/embed, built in the Vite build hook from src/embed.tsx) for pasting into other sites, because hydrating the full app inside a foreign page fails.
- Scope the embed stylesheet to #gift-guide-root and unwrap cascade layers in the build hook, because unlayered host theme CSS otherwise overrides every Tailwind rule.
- Resolve uploaded presenter logo pointers through absoluteAssetUrl in the shared guide header so the standalone page and WordPress embed use the same CDN-managed branding.
