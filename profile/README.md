# jvh-lab – projektialusta

Juha Väyrysen projektialusta: uusi projekti syntyy yhdellä komennolla agenttivalmiina, ja pohjan parannukset leviävät jo luotuihin projekteihin `copier update` -PR:inä. Repot ovat yksityisiä; tämä sivu on julkinen hakemisto.

## Katalogi

| Repo | Tarkoitus | Kerros | Julkaisut | Käyttöönotto |
|---|---|---|---|---|
| [project-template](https://github.com/jvh-lab/project-template) | Copier-pohja projekteille. Profiilit `software`, `research` ja `module`. | projekti | [Tagit](https://github.com/jvh-lab/project-template/tags) | [Pohjan pikakäyttö](https://github.com/jvh-lab/project-template#pikakäyttö) |
| [agent-pipeline](https://github.com/jvh-lab/agent-pipeline) | Tiketin toimitus erillisen työpuun, testien ja katselmoinnin kautta PR:ksi. | ajo | [Tagit](https://github.com/jvh-lab/agent-pipeline/tags) | [Moottorin käyttö](https://github.com/jvh-lab/agent-pipeline#käyttö) |
| [agent-foundation](https://github.com/jvh-lab/agent-foundation) | Koneen asennusperusta sekä taito- ja toimintatietokirjasto. | kone | [Tagit](https://github.com/jvh-lab/agent-foundation/tags) | [Asennus ja tarkistus](https://github.com/jvh-lab/agent-foundation#readme) |

Arkistoitu: [work-method](https://github.com/jvh-lab/work-method) ja [agent-baseline](https://github.com/jvh-lab/agent-baseline) (yhdistetty project-templateen 17.10.2026).

Topicit: `template`, `copier-template`, `agent-ready`, `agent-pipeline`, `agent-skills`.

## Säännöt

- Jokaisessa repossa README, AGENTS.md, CHANGELOG (Keep a Changelog) ja SemVer-tagit `vX.Y.Z`.
- Pohjaa ei päivitetä projektissa käsin: korjaus tehdään project-templateen ja tuodaan `copier update` -PR:nä (`bin\update-projects.ps1`).
- Projekti puhuu moottorille vain sopimustiedostoilla: `scripts/verify.ps1`, `leaf.config.json`, `docs/work/<ID>.md`, `.reviews/`, `docs/gates.md`.
- Salaisuuksia ei ole missään repossa. Ne ovat 1Passwordissa ja luetaan ajonaikaisesti.
