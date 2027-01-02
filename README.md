# Bioconductor BioViz

Plot a Newick tree with tip labels and colors drawn from your own tables.

[TAFFISH](https://taffish.com) assembles and maintains the bioconductor-bioviz environment. [Bioconductor](https://bioconductor.org/) and the bundled packages are developed by their respective authors.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `bioconductor-bioviz` · `3.24-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/bioconductor-bioviz/3.24-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/bioconductor-bioviz) and [GHCR](https://github.com/taffish/bioconductor-bioviz/pkgs/container/bioconductor-bioviz).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**R 4.6.2 and Bioconductor 3.24** include the bioviz 0.2.0 helpers. Use `bioviz-tree` for tree plots or `bioviz-runtime-info` for versions. Run your own script with `Rscript` and load packages such as `library(ggtree)`. The `R` console is also available.

| Purpose | Packages and versions |
| --- | --- |
| Trees | `ape 5.8-1` · `treeio 1.38.0` · `ggtree 4.4.0` · `tidytree 0.4.9` |
| Plots and layout | `ggplot2 4.0.4` · `ggrepel 0.9.8` · `patchwork 1.3.2` · `cowplot 1.2.0` · `scales 1.4.0` · `viridis 0.6.5` · `RColorBrewer 1.1-3` |
| Graphics devices | `svglite 2.2.2` · `ragg 1.5.2` |
| Tables and options | `readr 2.2.0` · `data.table 1.18.6.1` · `jsonlite 2.0.0` · `optparse 1.8.2` |

Supply your own tree or table. Local plots need no data download.

**Other installed R packages**

- **A–C** — `aplot 0.3.2`, `askpass 1.2.1`, `base 4.6.2`, `base64enc 0.1-6`, `BiocManager 1.30.27`, `BiocVersion 3.24.0`, `bit 4.6.0`, `bit64 4.8.6`, `boot 1.3-32`, `brew 1.0-10`, `brio 1.1.5`, `bslib 0.12.0`, `cachem 1.1.0`, `callr 3.8.0`, `class 7.3-24`, `cli 3.6.6`, `clipr 0.8.1`, `cluster 2.1.8.3`, `codetools 0.2-20`, `commonmark 2.0.0`, `compiler 4.6.2`, `cpp11 0.5.5`, `crayon 1.5.3`, `credentials 2.0.3`, `curl 8.2.0`.
- **D–H** — `datasets 4.6.2`, `desc 1.4.3`, `devtools 2.5.2`, `diffobj 0.3.10`, `digest 0.6.39`, `docopt 0.7.2`, `downlit 0.4.5`, `dplyr 1.2.1`, `ellipsis 0.3.3`, `evaluate 1.0.5`, `fansi 1.0.7`, `farver 2.1.2`, `fastmap 1.2.0`, `fontawesome 0.5.3`, `fontBitstreamVera 0.1.1`, `fontLiberation 0.1.0`, `fontquiver 0.2.1`, `foreign 0.8-92`, `fs 2.1.0`, `gdtools 0.6.0`, `generics 0.1.4`, `gert 2.5.0`, `ggfun 0.2.2`, `ggiraph 0.9.7`, `ggplotify 0.1.4`, `gh 1.6.1`, `gitcreds 0.1.2`, `glue 1.8.1`, `graphics 4.6.2`, `grDevices 4.6.2`, `grid 4.6.2`, `gridExtra 2.3.1`, `gridGraphics 0.5-1`, `gtable 0.3.6`, `highr 0.12`, `hms 1.1.4`, `htmltools 0.5.9`, `htmlwidgets 1.6.4`, `httpuv 1.6.17`, `httr2 1.3.0`.
- **I–P** — `ini 0.3.1`, `isoband 0.3.0`, `jquerylib 0.1.4`, `KernSmooth 2.23-27`, `knitr 1.52`, `labeling 0.4.3`, `later 1.4.8`, `lattice 0.23-1`, `lazyeval 0.2.3`, `lifecycle 1.0.5`, `littler 0.3.24`, `magrittr 2.0.5`, `MASS 7.3-66`, `Matrix 1.7-6`, `memoise 2.0.1`, `methods 4.6.2`, `mgcv 1.9-5`, `mime 0.13`, `miniUI 0.1.2`, `nlme 3.1-172`, `nnet 7.3-21`, `openssl 2.6.0`, `otel 0.3.0`, `pak 0.11.2`, `parallel 4.6.2`, `pillar 1.11.1`, `pkgbuild 1.4.8`, `pkgconfig 2.0.3`, `pkgdown 2.2.1`, `pkgload 1.5.3`, `praise 1.0.0`, `preprocessCore 1.76.0`, `prettyunits 1.2.0`, `processx 3.10.0`, `profvis 0.4.0`, `progress 1.2.3`, `promises 1.5.0`, `ps 1.9.3`, `purrr 1.2.2`.
- **Q–S** — `R6 2.6.1`, `rappdirs 0.3.4`, `rcmdcheck 1.4.0`, `Rcpp 1.1.2`, `rdtools 0.1.0`, `rlang 1.3.0`, `rmarkdown 2.32`, `roxygen2 8.1.1`, `rpart 4.1.27`, `rprojroot 2.1.1`, `rstudioapi 0.19.0`, `rversions 3.0.0`, `S7 1.0.0`, `sass 0.5.0`, `sessioninfo 1.2.4`, `shiny 1.15.0`, `sourcetools 0.1.7-2`, `spatial 7.3-19`, `splines 4.6.2`, `stats 4.6.2`, `stats4 4.6.2`, `stringi 1.8.9`, `stringr 1.6.0`, `survival 3.8-13`, `sys 3.4.3`, `systemfonts 1.3.4`.
- **T–Z** — `tcltk 4.6.2`, `testthat 3.3.2`, `textshaping 1.1.0`, `tibble 3.3.1`, `tidyr 1.3.2`, `tidyselect 1.2.1`, `tinytex 0.61`, `tools 4.6.2`, `treelayout 0.1.0`, `tzdb 0.5.0`, `urlchecker 2.0.0`, `usethis 3.2.2`, `utf8 1.2.6`, `utils 4.6.2`, `vctrs 0.7.3`, `viridisLite 0.4.3`, `vroom 1.7.1`, `waldo 0.6.2`, `watcher 0.2.2`, `whisker 0.4.1`, `withr 3.0.3`, `xfun 0.62`, `xml2 1.6.0`, `xopen 1.0.1`, `xtable 1.8-8`, `yaml 2.3.12`, `yulab.utils 0.2.7`, `zip 3.0.2`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install bioconductor-bioviz 3.24-r1
```

## Quick Start

Place `tree.nwk`, `metadata.tsv` and `labels.tsv` in a writable directory. Key both tables by the original tip IDs, include a `group` column in the metadata and use a new or empty `plots/` directory.

```sh
taf-bioconductor-bioviz-v3.24-r1 bioviz-tree --tree tree.nwk \
  --metadata metadata.tsv --label-map labels.tsv --color-by group \
  --layout rectangular --formats pdf,png,svg --outdir plots
```

Open `plots/tree.pdf` and check `plots/tree_tip_annotations.tsv` for unmatched tips or missing metadata. PNG and SVG copies are also available.

## Usage

Use `bioviz-tree` for a single tree or `Rscript` for a custom plotting script.

### Plot a tree

```sh
taf-bioconductor-bioviz bioviz-tree --tree tree.nwk \
  --metadata metadata.tsv --label-map labels.tsv --color-by group \
  --layout rectangular --formats pdf,png,svg --outdir plots
```

Inputs:

- `--tree`: one Newick tree, read with `ape::read.tree`; input is not modified.
- `--metadata`: optional TSV/CSV keyed by original tip labels. The ID column
  is inferred from `sample`, `sample_id`, `id`, `sequence_id`, `tip`,
  `tip_label` or `label`; override with `--metadata-id-column`.
- `--label-map`: optional table mapping original IDs to display labels. Source
  candidates are `sequence_id`, `id`, `tip`, `tip_label`, `old_id`, `from`;
  target candidates are `label`, `display_label`, `name`, `sample`,
  `new_id`, `to`. Override with `--label-map-from` and `--label-map-to`.
  Without a recognized name, the first/second column is used respectively.
- Duplicate metadata/map IDs are rejected. Unmatched labels keep their original
  ID; metadata matches and missing values are recorded in the output.

Defaults are `--layout rectangular --style journal --formats pdf,png,svg`,
`--label-align none --label-transform none --scale-bar auto`.
Other layouts are `circular` and `fan`; other styles are `classic` and
`minimal`. A numeric `--color-by` field uses a continuous color scale;
categorical fields use group colors. Without metadata there are no default
tip dots in journal style.

`--label-align guide` adds dotted guides. `--label-transform pretty` replaces
underscores/pipes only in display labels. The rectangular scale bar represents
branch-length units, not support or time. Use `--scale-bar none` to suppress it.
`--width`, `--height` (inches), `--dpi`, `--tip-label-size`,
`--label-offset` and `--right-padding` override automatic sizing.
Run `taf-bioconductor-bioviz bioviz-tree --help` for the complete options.

### Paths, custom R and quoting

Run in a writable working directory. TAFFISH compiles arguments into shell
code; preserve literal shell quotes around a path/title that contains spaces:

```sh
taf-bioconductor-bioviz Rscript '"my plot.R"'
taf-bioconductor-bioviz bioviz-tree --tree '"input tree.nwk"' \
  --title '"Example tree"' --outdir '"tree plots"'
```

The outer single quotes are consumed by the host shell; the inner double quotes
reach the generated command. For complicated expressions, put R code in a file
and invoke explicit `Rscript`, rather than embedding several levels of `-e`
quoting. Treat scripts and shell arguments as trusted code, not untrusted input.

### TAFFISH help

```sh
taf-bioconductor-bioviz-v3.24-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/bioconductor-bioviz/3.24-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Outputs, overwrite and retry

The requested formats create `tree.pdf`, `tree.png`, `tree.svg`. Each run
also writes `tree_plot_summary.tsv`, `tree_tip_annotations.tsv`,
`versions.tsv`, `run.manifest.json` and `sessionInfo.txt`.
The summary preserves the existing phylogeny Flow field names, including
`tip_count`, `layout`, `formats`, `style`, `label_align`,
`label_transform`, `metadata_matched_tips` and output paths.
These are technical plot/provenance records, not scientific validation of a tree.

A nonempty output directory is refused unless `--force` is explicit.
`--force` overwrites named helper outputs, not unrelated files; avoid using it
in directories containing important results. Rendering is not transactional:
an error or Ctrl-C can leave partial outputs, and an old manifest is not a
completion marker for a failed overwrite. Retry in a fresh directory and check
the exit status. There is no resume or automatic deletion facility.

## Technical Details

Release: [v3.24-r1](https://github.com/taffish/bioconductor-bioviz/tree/v3.24-r1) · [Package manifest](https://github.com/taffish/bioconductor-bioviz/blob/daa66553bbd30ffb092f4975038707664a6543c8/taffish.toml) · Image: `ghcr.io/taffish/bioconductor-bioviz:3.24-r1`

<details>
<summary>Package overview</summary>

A curated R/Bioconductor environment for static biological figures, with
`bioviz-tree` for Newick trees. This is not the complete Bioconductor catalog
or a tree-inference pipeline.

</details>

<details>
<summary>Identity and installation</summary>

- App: `bioconductor-bioviz 3.24-r1`; command: `taf-bioconductor-bioviz`.
- Image: `ghcr.io/taffish/bioconductor-bioviz:3.24-r1`.
- Runtime: Bioconductor `3.24`, R `4.6.2`; helper CLI `0.2.0`.
- Platforms: native `linux/amd64` and `linux/arm64`.
- Required host software: TAFFISH and a configured Docker, Podman or Apptainer
  backend. No host R installation is required.

```sh
taf install bioconductor-bioviz
taf-bioconductor-bioviz --help
taf-bioconductor-bioviz --version
taf-bioconductor-bioviz Rscript --version
taf-bioconductor-bioviz bioviz-runtime-info
```

The wrapper version describes the app. `bioviz-runtime-info` prints the actual
R, Bioconductor and main package versions. The wrapper supports command mode:
always use `Rscript script.R`, not a bare script filename. `--compile` prints
the generated command without executing it.

</details>

<details>
<summary>Resources and backends</summary>

The image includes `ape`, `treeio`, `ggtree`, `tidytree`, `ggplot2`,
`svglite`, `ragg`, `ggrepel`, `patchwork`, `cowplot`, `scales`,
`viridis`, `RColorBrewer`, `optparse`, `jsonlite`, `readr` and
`data.table`, plus the official base's system/font dependencies.
It does not require a downloadable database/model. Newick, annotations and
project assets are user-supplied inputs; normal helper runs are offline.
There is no resource discovery/downloader or automatic package installation.
Custom scripts may deliberately access networks or install packages; that is
outside the offline helper contract.

Choose the backend without changing the command:

```sh
TAFFISH_CONTAINER_BACKEND=docker taf-bioconductor-bioviz bioviz-runtime-info
TAFFISH_CONTAINER_BACKEND=podman taf-bioconductor-bioviz bioviz-runtime-info
TAFFISH_CONTAINER_BACKEND=apptainer taf-bioconductor-bioviz bioviz-runtime-info
```

For personal inputs, place readable files under your working directory. For
shared inputs, an administrator prepares the files once in a site directory
(for example `/srv/bioviz-inputs`, directories 0755, data files 0644), and users
mount it read-only. No app-specific install command is needed; the administrator
remains responsible for the source and license of those project inputs.

```sh
TAFFISH_CONTAINER_BACKEND=docker \
TAFFISH_DOCKER_RUN_ARGS='-v /srv/bioviz-inputs:/inputs:ro' \
taf-bioconductor-bioviz bioviz-tree --tree /inputs/tree.nwk --outdir plots-docker

TAFFISH_CONTAINER_BACKEND=podman \
TAFFISH_PODMAN_RUN_ARGS='-v /srv/bioviz-inputs:/inputs:ro' \
taf-bioconductor-bioviz bioviz-tree --tree /inputs/tree.nwk --outdir plots-podman

TAFFISH_CONTAINER_BACKEND=apptainer \
TAFFISH_APPTAINER_RUN_ARGS='--bind /srv/bioviz-inputs:/inputs:ro' \
taf-bioconductor-bioviz bioviz-tree --tree /inputs/tree.nwk --outdir plots-apptainer
```

On macOS, the selected VM must be permitted to share the actual host path.
SELinux sites must arrange a suitable read-only label; do not disable isolation
or recursively relabel shared data as a workaround. Output belongs in the
user's writable working directory, not the image library or shared input root.

</details>

<details>
<summary>Figures and service boundary</summary>

Open PDF/PNG/SVG on the host. There is no HTML dashboard, browser port or GUI
launcher. The official base contains RStudio/Shiny-related components, but this
app does not start or promise those independent services; its default container
command is Rscript help, not the base's service initializer.
No Cytoscape, noVNC, Jupyter or unrelated viewer is added.

Font coverage and rendering depend on the device and available fonts. Inspect
the final figure, especially long labels and non-ASCII text, before publication.
Base R PDF devices have more limited Unicode handling than PNG/SVG; custom R
scripts can select an appropriate font and device. A successful exit alone does
not prove every glyph is displayed correctly.

</details>

<details>
<summary>Build and reproducibility</summary>

The Dockerfile uses the official `RELEASE_3_24` multi-platform digest
`sha256:4d674c1916aecfe940d95a8135fa67f2529aa431364fb3b7ff2d23a52a8ed363`.
The base is fixed, but upstream Bioconductor/CRAN repositories are not a complete
time-frozen snapshot: patch versions and archive availability may change.
Installed R and system inventories are retained under
`/opt/bioconductor-bioviz/` as `installed-packages.tsv`,
`runtime-versions.tsv` and `system-packages.tsv`.
Inventories document what was built; they are not a repository lock or a promise
of bit-identical future rebuilds. Changed dependencies require a new validated
TAFFISH app release, not replacement of a published image.

Build checks are lightweight version/import checks. Runtime acceptance covers
actual tree figures, annotations, output semantics, negative cases and the
generated wrapper. The inherited official base is large; deleting its files in
a later layer would not reclaim its lower-layer size.
The locally built images occupy 5,137,563,056 bytes on ARM64 and 5,228,287,712
bytes on amd64 (uncompressed engine sizes, not download sizes). Most of this is
the official base; the amd64 base alone occupies 5,073,141,875 bytes. The added
R plotting packages and small helpers account for about 155 MB on that platform.
Keeping the established official-base route preserves its tested R/system
integration; this app does not claim a minimal R-only distribution.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Multiple open-source licenses across Bioconductor, CRAN, R, and system packages.

### Upstream, citation and licenses

- [Bioconductor 3.24 release](https://bioconductor.org/news/bioc_3_24_release/)
- [Installation](https://bioconductor.org/install/)
- [Official Docker documentation](https://bioconductor.org/help/docker/)
- Use `citation("ggtree")`, `citation("treeio")`, `citation("ape")` or the
  relevant package name in an R script for package-specific citations.

TAFFISH wrapper/helper code is Apache-2.0. R, CRAN, Bioconductor, Ubuntu and
inherited components retain their own licenses, recorded in the image inventory
and installed package metadata. No wrapper license supersedes them. Users must
check separately the permissions for their trees, annotations, fonts and other
input assets.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
