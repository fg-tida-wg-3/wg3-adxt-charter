# FG-TIDA WG3: Agent Discovery and Cross-Border Trust (ADXT)

Draft charter, version **0.2**, dated **16 November 2026**, based on the supplied WG3 draft. The working name, co-chairs and charter remain provisional, subject to approval by FG-TIDA. Co-chairs, editors and the moderated mailing list are not yet confirmed.

The proposed group addresses agent discovery, discovery evidence and cross-border recognition, without defining wire protocols or depending on a single registry. Its inputs include FG-TIDA themes #45 and #2 and submitted use cases.

- **Charter source:** [src/doc/index.rst](src/doc/index.rst)
- **Read online:** https://fg-tida-wg-3.github.io/wg3-adxt-charter/ (available after GitHub Pages deployment)
- **PDF:** https://fg-tida-wg-3.github.io/wg3-adxt-charter/wg-charter.pdf (available after deployment)
- **Discussion:** [Issues](https://github.com/fg-tida-wg-3/wg3-adxt-charter/issues)
- **Propose an edit:** open a pull request against `main`; see [CONTRIBUTING.md](CONTRIBUTING.md).
- **Parent:** [FG-TIDA](https://github.com/FG-TIDA), an ITU-T Focus Group under SG17.

The charter retains all eleven sections and the 0.1/0.2 revision history of the supplied Markdown. Changes in this repository's initial edition are editorial: WG3 designation, repository links and conversion to reStructuredText. No approval or new technical revision is implied.

## Build and publish

```shell
python -m venv .venv
# Activate .venv, then:
python -m pip install -r requirements.txt
sphinx-build -W --keep-going -b html src/doc target/html
sphinx-build -W --keep-going -b latex src/doc target/latex
make -C target/latex LATEXMKOPTS="-interaction=nonstopmode -halt-on-error"
```

For PDF builds, install LaTeX packages listed in `.github/workflows/docs.yml`. On Windows, `preview.ps1` provides a live HTML preview using the virtual environment.

In repository Settings > Pages, choose **GitHub Actions** as the source. The workflow builds HTML and PDF on `main` and validates pull requests. Only the deployment job receives Pages deployment permissions. Publishing this draft does not approve the charter or modify Datatracker.

## Acknowledgement

The Sphinx layout, FG-TIDA branding and PDF build are adapted from [the WG2 IBEA charter](https://github.com/fg-tida-wg2/wg2-ibea-charter), under its MIT license, retained in [LICENSE](LICENSE).
