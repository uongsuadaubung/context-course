---
name: doc-builder-github-pages
description: Publish a multilingual Hugging Face doc-builder course as a self-contained GitHub Pages site, including layout, navigation, styling, and deployment checks.
---

# doc-builder to GitHub Pages

Use this skill when a course built with `huggingface/doc-builder` needs its own public static documentation site, especially when the course currently relies on Hugging Face's shared docs frontend.

## First inspect the course

1. Read the repository instructions and identify the package name, source directories, languages, and `_toctree.yml` files.
2. Inspect existing GitHub workflows. Keep upstream Hugging Face workflows only when the course still needs Hugging Face's build or preview service and has the required secrets. For an independent Pages deployment, replace workflows that require Hugging Face tokens with a repository-owned workflow.
3. Check whether the docs build produces complete HTML documents or HTML fragments. Do not assume `--html` includes a site shell or a usable stylesheet.
4. Confirm the repository name and whether Pages will use a project path such as `/<repo>/` or a root/custom domain. Asset and link paths must match that base path.

## Build and deploy

Use GitHub Actions to install a pinned revision of `huggingface/doc-builder`, set up Python and Node.js, then build each language. A typical command is:

```bash
doc-builder build "$PACKAGE" "units/$LANGUAGE" \
  --build_dir build \
  --not_python_module \
  --html \
  --language "$LANGUAGE" \
  --repo_owner "$OWNER" \
  --repo_name "$REPOSITORY"
```

For the doc-builder course layout used here, the output is under `build/<package>/main/<language>`. Check that path against the actual builder revision before copying it into `_site/<language>`.

Use the standard Pages artifact flow:

- `actions/configure-pages`
- `actions/upload-pages-artifact`
- `actions/deploy-pages`
- workflow permissions: `contents: read`, `pages: write`, and `id-token: write`

Pages must be enabled once in repository Settings → Pages with Source set to GitHub Actions. The `configure-pages` action's `enablement: true` option cannot enable a repository with the default `GITHUB_TOKEN`; it needs a separate token with the documented elevated permissions. Keep the workflow on `push` to the deployment branch and add `workflow_dispatch` for manual runs.

## Make builder output work as a standalone site

Doc-builder pages can be fragments that depend on Hugging Face's shared frontend. A successful build and an HTTP 200 do not prove the page is styled or usable.

1. Assemble a root `index.html` that redirects to the default language with a relative URL, so project Pages paths work.
2. If a generated page is a fragment, wrap it in a document shell with a viewport meta tag, a real stylesheet link, a header, and a main content container. Leave Svelte scripts and module preload links intact.
3. Inspect generated HTML and JS for builder paths such as `/docs/<package>/main/<language>/...`. Rewrite those references in generated text files to the deployed base, for example `/<repository>/<language>/...`. Do this before uploading the Pages artifact.
4. Add and copy a standalone stylesheet. Tailwind utility class names in generated HTML do nothing unless the matching CSS is also shipped. Define styles for the actual generated markup rather than assuming the Hugging Face docs CSS is available.
5. Generate navigation from each language's `_toctree.yml`. Preserve the section associated with each lesson, escape titles when inserting them into HTML, mark the current lesson with `aria-current="page"`, and add previous/next links from the same ordered list.
6. Keep the left navigation sticky on wide screens and independently scrollable. Use a compact, bounded version on small screens.
7. If adding a theme toggle, put the theme on `html[data-theme]`, initialize it before rendering, and persist the user's choice in `localStorage`. Respect the system preference when there is no saved choice. Add dark colors for the sidebar, content, links, tables, code, callouts, quiz controls, and buttons, not just the page background.

## Audit components before calling the site done

Inspect representative pages, not only the introduction:

- a page with code blocks and copy buttons
- a page with language or agent selectors
- a quiz with checkboxes and submit/result controls
- pages with tables, notes, tips, warnings, images, and iframes
- both the first and last lessons for navigation edge cases
- every supported language

Builder markup often includes state classes like `opacity-0` and `opacity-100`. Without their CSS, tooltips such as “Copied” can remain visible all the time. Inspect the component's generated HTML and JavaScript before styling its success state. Make copy controls visible and keyboard-focusable, but keep their success tooltip hidden until the component sets its success class.

Style tab-like agent selectors as a group with a distinct selected state. Check quiz labels, checkbox spacing, disabled submit buttons, and feedback after submitting. Make embedded frames responsive with `max-width: 100%`.

## Verify a deployment

1. Inspect the GitHub Actions run for the exact pushed commit. Confirm the build, site assembly, Pages configuration, artifact upload, and deployment jobs all succeeded.
2. Fetch the root page, one lesson, one quiz, and one lesson near the end of the table of contents. Confirm they return 200 and contain the expected page shell and navigation.
3. Extract CSS and JS URLs from a deployed lesson and fetch them. Confirm they return 200 **and non-empty content**. GitHub Pages can serve a zero-byte CSS file with status 200.
4. Check generated links include the repository base path. A URL such as `/vi/...` points to the domain root and breaks a project site mounted at `/<repo>/vi/...`.
5. Open the site in a browser at desktop and mobile widths. Verify sidebar scrolling, quiz interaction, copy tooltip timing, selector state, theme toggle persistence, and contrast. HTTP checks cannot verify the visual result or client-side interaction.
6. If the public site looks stale, fetch with a cache-busting query and perform a hard refresh in the browser after deployment.

## Common failures and fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `configure-pages` reports Pages site not found | Pages has not been enabled for the repository | Enable Pages in Settings → Pages and select GitHub Actions, then rerun the workflow |
| Pages deploys but asset requests 404 | Generated absolute URLs still target Hugging Face paths or omit the project base path | Rewrite generated asset and internal URLs before uploading the artifact |
| CSS request returns 200 but the page is unstyled | The CSS file is empty, the HTML only preloads it instead of using a stylesheet, or shared frontend CSS was never built | Check response size and HTML `<link>` relation; provide a real standalone stylesheet and document shell |
| “Copied” is always visible | The generated tooltip's opacity utility classes have no CSS | Hide the tooltip by default; reveal it only when the component applies its success class |
| Agent choices look like plain text | Generated Tailwind classes are not backed by a stylesheet | Style the choice group and visibly distinguish selected and unselected items |
| Quiz checkboxes and Submit look raw | Quiz form utility classes are present but their CSS is absent | Style labels, inputs, hover/focus, and disabled/active button states |
| Lessons have no quick navigation | The static output does not include the hosted docs sidebar | Build a sidebar and previous/next links from `_toctree.yml` |

