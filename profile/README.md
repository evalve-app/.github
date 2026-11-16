<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="evalve. Improving AI Agents through Automated Replay-based Evals." src="assets/banner-light.svg" width="100%">
</picture>

</div>

## Welcome

Evalve helps a team improve an AI agent one change at a time. It runs one shared Kitaru server on AWS. Teammates connect their agents to it, then use the Evalve dashboard and loop skills to replay a fixed cohort of sessions after each change.

Each repo's README has its setup steps. Start with the row for the part you work on.

## Repositories

<table>
  <tr>
    <th align="left">Repo</th>
    <th align="left">What it is</th>
    <th align="left">Start here</th>
  </tr>
  <tr>
    <td><a href="https://github.com/evalve-app/evalve-ui"><code>evalve-ui</code></a></td>
    <td>The Evalve dashboard. A React app that uses the Kitaru API and replaces Kitaru's bundled UI.</td>
    <td><a href="https://github.com/evalve-app/evalve-ui/blob/main/HANDOFF.md"><code>HANDOFF.md</code></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/evalve-app/evalve-backend"><code>evalve-backend</code></a></td>
    <td>Stores loop data. Callers sign in with their Kitaru credential. It has no accounts of its own.</td>
    <td><a href="https://github.com/evalve-app/evalve-backend#readme"><code>README.md</code></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/evalve-app/design-system"><code>design-system</code></a></td>
    <td>Design tokens and the rules for using them. Figma is the source of truth.</td>
    <td><a href="https://github.com/evalve-app/design-system/blob/main/DESIGN.md"><code>DESIGN.md</code></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/evalve-app/loop-skills"><code>loop-skills</code></a></td>
    <td>Claude Code skills that iterate an agent against a fixed Kitaru cohort, one change at a time.</td>
    <td><a href="https://github.com/evalve-app/loop-skills#readme"><code>README.md</code></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/evalve-app/kitaru-deployment-test"><code>kitaru-deployment-test</code></a></td>
    <td>The Evalve CLI. It deploys one shared Kitaru server to AWS.</td>
    <td><a href="https://github.com/evalve-app/kitaru-deployment-test/blob/main/docs/team-quickstart.md"><code>team-quickstart.md</code></a></td>
  </tr>
</table>

## Team

<table>
  <tr>
    <td align="center" width="25%">
      <a href="https://github.com/alyssa43"><img src="https://github.com/alyssa43.png?size=128" width="64" height="64" alt="Alyssa Easter"><br><b>Alyssa Easter</b></a><br><sub>@alyssa43</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/jackouni"><img src="https://github.com/jackouni.png?size=128" width="64" height="64" alt="Jack Sebben"><br><b>Jack Sebben</b></a><br><sub>@jackouni</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/vyvu73"><img src="https://github.com/vyvu73.png?size=128" width="64" height="64" alt="Vy Vu"><br><b>Vy Vu</b></a><br><sub>@vyvu73</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/ztfes"><img src="https://github.com/ztfes.png?size=128" width="64" height="64" alt="Zach Fester"><br><b>Zach Fester</b></a><br><sub>@ztfes</sub>
    </td>
  </tr>
</table>

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/evalve-icon-dark.svg">
  <img alt="evalve icon" src="assets/evalve-icon-color.svg" width="32">
</picture>

<sub>Built with care by the evalve team · <a href="https://github.com/orgs/evalve-app/repositories">All repositories</a></sub>

</div>
