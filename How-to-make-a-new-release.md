### Steps in making a new release

Releases are made by the `Release` workflow ([`.github/workflows/release.yml`](https://github.com/SysBioChalmers/Human-GEM/blob/main/.github/workflows/release.yml)). The release notes are written by hand; everything else is automated. The same steps are described in the [contribution guidelines](https://github.com/SysBioChalmers/Human-GEM/blob/develop/.github/CONTRIBUTING.md#releasing-a-new-version).

  1. **Start the `Release` workflow** from the [Actions tab](https://github.com/SysBioChalmers/Human-GEM/actions/workflows/release.yml) ("Run workflow"), giving the new version, e.g. `2.1.0`. The version must be a major, minor or patch increment of the current release; otherwise the workflow stops before doing anything.

     The workflow then:
     - cuts the branch `release/<version>` from _**develop**_;
     - stamps the version and regenerates `model/Human-GEM.{yml,mat,xml,xlsx,txt}` and `model/dependencies.txt` with `code/io/increaseHumanGEMVersion.py`, writes `version.txt`, and fills in the numbers of reactions, metabolites and genes in `README.md`;
     - opens the release pull request from `release/<version>` into _**main**_.

  2. **Write the release notes in the description of the release pull request**, replacing its placeholder line. The description (without its HTML comments) becomes the text of the GitHub release, and of its Zenodo record. A check keeps the pull request from being merged until the notes are written.

     - Start with a short summary of the themes of the release, listing the pull requests of each theme.
     - Then list the changes per pull request (Feat, Fix, ...) with the issue it resolves, and the identifiers of the reactions, metabolites and genes it changes. Combine similar curations, and for large batches give the scope instead of every identifier.
     - Compare the model with the previous release: list each change once, as it is in the new release.
     - See earlier [releases](https://github.com/SysBioChalmers/Human-GEM/releases) for examples.

  3. **Review the release pull request.** The Model QC workflow comments on it as on any other pull request. Before the release, run the full checks on _develop_ if they are not up to date: comment `/run memote` and `/run gene-essentiality` on a pull request.

  4. **Merge the release pull request** with a merge commit. This:
     - tags `v<version>` and publishes the GitHub release titled `Human <version>`, with the release notes as its text;
     - opens a sync-back pull request from _main_ into _develop_, which keeps the generated model files and `version.txt` off _develop_. Review and merge it.

  5. **After the release**, check the Zenodo archive of the release, update `citation.cff` (version, date and DOI) on _develop_, close the milestone, and close the issues labelled `fixed in develop` with a link to the release.
