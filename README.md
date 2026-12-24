# Blue Design System

[Open the library](https://littleironical.github.io/blue-design-system/) · [Figma source](https://www.figma.com/design/dy2uGFK11NepyuBIBFEChy/Blue-Design-System?node-id=4-6)

Unpack blue.zip for the static site, original web assets and validation scripts. Open dist/index.html to explore the bundled snapshot. Published presets apply supported properties to approximate web examples. Dimensions and source links refer to Figma. New families get a basic box model until a custom renderer is provided. The icon gallery, type specimens, colors and starter kit use the reference exports.

Set FIGMA_READ_TOKEN in GitHub Actions secrets with library_content:read and file_content:read for Blue. The workflow checks published metadata every ten minutes subject to GitHub scheduling delays. A changed publication refreshes the component catalog from the Design System page, validates the build and publishes Pages. The script matches published IDs to current layer measurements. It excludes the icon boards. No Orange credentials, Claude account or Cloudflare dependency is required. Run the Blue workflow manually once after adding the secret to verify access.
