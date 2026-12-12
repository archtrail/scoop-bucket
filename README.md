# archtrail Scoop bucket

[archtrail](https://github.com/archtrail/archtrail) for Windows, with Node.js inside: nothing else needed.

```powershell
scoop bucket add archtrail https://github.com/archtrail/scoop-bucket
scoop install archtrail/archtrail
archtrail --version
```

Mermaid, D2, Structurizr and draw.io diagrams need nothing else. To render PlantUML on your machine, also `scoop install plantuml` and set `PLANTUML_JAR` to its `plantuml.jar`, or use a Kroki server you run ([rendering guide](https://archtrail.github.io/archtrail/p/guides-rendering.html)).

## How the manifest is kept current

The [Update](.github/workflows/update.yml) workflow runs Scoop's `checkver` every six hours: it moves [`bucket/archtrail.json`](bucket/archtrail.json) to the latest archtrail release, with the checksum from the release's `SHA256SUMS`, installs it to test it, and commits it. Run it by hand from the Actions tab to package a release right away.
