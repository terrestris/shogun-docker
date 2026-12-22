# Migrating to MapFish Print 4

This guide describes how to update an existing `shogun-docker` installation from MapFish Print 3.33 to MapFish
Print 4.0.13. It covers the changes made in this repository for the upgrade (commit `feat: upgrade to MF Print 4`)
and how to migrate your own print templates.

## Overview

MapFish Print 4 uses JasperReports 7, which reads report templates (`.jrxml`) in a new XML format only. Templates
created with JasperReports or Jaspersoft Studio 6.x must be converted. The MapFish Print configuration
(`config.yaml`) and the print requests sent by the SHOGun clients stay the same.

| Area             | MapFish Print 3.33                       | MapFish Print 4.0.13                      |
|------------------|------------------------------------------|-------------------------------------------|
| Docker image     | `camptocamp/mapfish_print:3.33.18`       | `camptocamp/mapfish_print:4.0.13`         |
| Template format  | JasperReports 6 (`.jrxml`)               | JasperReports 7 (`.jrxml`, new format)    |
| Editor           | Jaspersoft Studio 6.x                    | Jaspersoft Studio 7.x                     |
| `config.yaml`    | unchanged                                | unchanged                                 |

## 1. Back up

```bash
tar czf print-apps_3.33.tar.gz -C shogun-print print-apps
```

## 2. Update the Docker image

In [common-services.yml](../common-services.yml), service `shogun-print`:

```diff
-    image: camptocamp/mapfish_print:3.33.18
+    image: camptocamp/mapfish_print:4.0.13
```

If you only use the default templates from this repository, they are already converted. Continue with step 4.

## 3. Convert your templates with Jaspersoft Studio

Convert every `.jrxml` file in your print apps, including subreports such as the legend templates
(`a4_portrait_legend.jrxml`, `a4_landscape_legend.jrxml`).

1. Install [Jaspersoft Studio Community Edition](https://community.jaspersoft.com/download-jaspersoft/community-edition/)
   7.x. Version 7 is required; version 6 can neither read nor write the new format.
2. Open your print app directory (e.g. `shogun-print/print-apps/default`) as a project or import the `.jrxml` files.
3. Open each template. Jaspersoft Studio 7 reads the old format and converts it in the editor.
4. Check the layout in the *Design* view. Pay special attention to text fields with HTML or styled markup,
   `textAdjust="ScaleFont"` and subreports.
5. Save the template. Jaspersoft Studio writes it in the new format.
6. Delete any compiled `.jasper` files next to the templates, so MapFish Print compiles the converted templates
   anew.

Do not edit the templates by hand. The format change touches almost every element, and Jaspersoft Studio also
renames attributes and moves styles.

### What changes in the files

For a review of the converted templates, these are the typical changes (examples from `a4_portrait.jrxml`):

| JasperReports 6                                                                 | JasperReports 7                                                   |
|---------------------------------------------------------------------------------|-------------------------------------------------------------------|
| `<?xml ...?>`, `xmlns`/`xsi:schemaLocation` on `<jasperReport>`                 | removed; `language="java"` added                                  |
| `<title><band height="814">...</band></title>`                                  | `<title height="814">...</title>`                                 |
| `<textField>`, `<image>`, `<line>`, `<rectangle>`, `<subreport>`                | `<element kind="textField">`, `kind="image"`, ...                 |
| `<reportElement x="..." uuid="..."/>` as child element                          | `x`, `y`, `width`, `height`, `uuid` as attributes of `<element>`  |
| `<textFieldExpression>`, `<imageExpression>`, `<subreportExpression>`           | `<expression>`                                                    |
| `<textElement textAlignment="Center"><font size="14"/></textElement>`           | `hTextAlign="Center" fontSize="14.0"` on `<element>`              |
| `<graphicElement><pen .../></graphicElement>`                                   | `<pen .../>` directly in `<element>`                              |
| `isRemoveLineWhenBlank`, `isBlankWhenNull`, `isPrintWhenDetailOverflows`        | `removeLineWhenBlank`, `blankWhenNull`, `printWhenDetailOverflows`|
| `<groupExpression>`                                                             | `<expression>`                                                    |
| `<parameterDescription>`                                                        | `<description>`                                                   |

Java expressions (e.g. `$P{mapContext}.getRoundedScaleDenominator()`), parameters, fields and the subreport
references used by MapFish Print do not change.

## 4. Start and verify

```bash
docker compose up -d --force-recreate shogun-print
docker compose logs -f shogun-print
```

Create a test print with the sample request in `print-apps/default/requestData.json`:

```bash
curl -k -X POST -H "Content-Type: application/json" \
  --data @shogun-print/print-apps/default/requestData.json \
  -o test.pdf \
  https://localhost/print/default/buildreport.pdf
```

Check that:

1. `test.pdf` is created and the log shows no template compilation errors.
2. Every layout in `config.yaml` (default: *A4 Hochformat*, *A4 Querformat*) prints correctly, with and without
   legend (`printLegend`).
3. Title, date, scale, comment, attributions, scalebar and logo are positioned as before. Compare with a print from
   the old version.
4. Printing from the SHOGun GIS client works.

## Troubleshooting

- **`Unable to parse template` or XML parse errors on print:** a template (often a subreport) is still in the old
  format. Convert it as described in step 3.
- **Old layout is printed after the conversion:** stale `.jasper` files are still present. Delete them and restart
  `shogun-print`.
- **Text is cut off or font sizes differ:** check text fields with `textAdjust="ScaleFont"` and markup in Jaspersoft
  Studio and adjust their size.

## Rollback

```bash
docker compose stop shogun-print
rm -rf shogun-print/print-apps
tar xzf print-apps_3.33.tar.gz -C shogun-print
# set the image in common-services.yml back to camptocamp/mapfish_print:3.33.18
docker compose up -d shogun-print
```
