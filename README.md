<div align="center">

# Crimson for VS Code

**Oxblood almost black, a quiet silver accent; red only where something needs you.**

A dark theme made from the Crimson palette of my desktop ([dotfiles](https://github.com/sami999khan999/dotfiles)): the editor, the terminal and the rest of VS Code in the same colours as the bar, the panels and the terminal around it.

![VS Code](https://img.shields.io/badge/VS_Code-theme-1a1b26?style=for-the-badge&logo=visualstudiocode&logoColor=7dcfff&labelColor=292e42) ![Dark](https://img.shields.io/badge/dark-oxblood-140b0d?style=for-the-badge&labelColor=292e42) ![Version](https://img.shields.io/badge/version-0.1.0-6b8fe0?style=for-the-badge&labelColor=292e42)

[**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**How it works**](#how-it-works) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">Quiet everywhere, so the few warm colours mean something.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Oxblood backgrounds</b><br><sub>Near-black side bars and editor, with 1px borders in a warm grey.</sub></td>
    <td width="33%" align="center" valign="top"><b>Silver-rose accent</b><br><sub>A muted accent for focus, the active tab, buttons and badges.</sub></td>
    <td width="33%" align="center" valign="top"><b>Red that matters</b><br><sub>Kept for errors, deletions and the debugger, so it stands out when it shows.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Desaturated syntax</b><br><sub>Violet keywords, steel-blue functions, sage strings, amber constants, copper numbers.</sub></td>
    <td align="center" valign="top"><b>Matching terminal</b><br><sub>ANSI colours that match the desktop's kitty theme.</sub></td>
    <td align="center" valign="top"><b>Semantic highlighting</b><br><sub>Types, parameters and properties coloured by what they are, not just how they look.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">The packaged theme is committed: install it, then pick it.</p>

```sh
git clone https://github.com/sami999khan999/crimson-vscode-theme.git
code --install-extension crimson-vscode-theme/release/crimson-theme-0.1.0.vsix
# then Ctrl+K Ctrl+T → Crimson
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">How it works</h3>
<p align="center">The palette: every role and its colour.</p>

<p align="center"><img src="https://img.shields.io/badge/side_bars-%230d0809-0d0809?style=for-the-badge&labelColor=292e42" alt="side bars #0d0809"> <img src="https://img.shields.io/badge/editor-%23140b0d-140b0d?style=for-the-badge&labelColor=292e42" alt="editor #140b0d"> <img src="https://img.shields.io/badge/line-%231f1a1b-1f1a1b?style=for-the-badge&labelColor=292e42" alt="line highlight #1f1a1b"> <img src="https://img.shields.io/badge/selection-%232d2526-2d2526?style=for-the-badge&labelColor=292e42" alt="overlay, selection #2d2526"> <img src="https://img.shields.io/badge/borders-%2346393b-46393b?style=for-the-badge&labelColor=292e42" alt="borders #46393b"> <img src="https://img.shields.io/badge/muted-%23796d72-796d72?style=for-the-badge&labelColor=292e42" alt="muted #796d72"></p>
<p align="center"><img src="https://img.shields.io/badge/text-%23d6d6da-d6d6da?style=for-the-badge&labelColor=292e42" alt="text #d6d6da"> <img src="https://img.shields.io/badge/subtext-%23b4b4b8-b4b4b8?style=for-the-badge&labelColor=292e42" alt="subtext #b4b4b8"> <img src="https://img.shields.io/badge/accent-%23a0918f-a0918f?style=for-the-badge&labelColor=292e42" alt="accent #a0918f"> <img src="https://img.shields.io/badge/alert-%23e4656b-e4656b?style=for-the-badge&labelColor=292e42" alt="alert #e4656b"> <img src="https://img.shields.io/badge/green-%238ea482-8ea482?style=for-the-badge&labelColor=292e42" alt="green #8ea482"> <img src="https://img.shields.io/badge/amber-%23c4a46a-c4a46a?style=for-the-badge&labelColor=292e42" alt="amber #c4a46a"></p>
<p align="center"><img src="https://img.shields.io/badge/copper-%23c98a5e-c98a5e?style=for-the-badge&labelColor=292e42" alt="copper #c98a5e"> <img src="https://img.shields.io/badge/blue-%238c9bb0-8c9bb0?style=for-the-badge&labelColor=292e42" alt="blue #8c9bb0"> <img src="https://img.shields.io/badge/violet-%23a3889a-a3889a?style=for-the-badge&labelColor=292e42" alt="violet #a3889a"> <img src="https://img.shields.io/badge/slate-%238fa9ae-8fa9ae?style=for-the-badge&labelColor=292e42" alt="slate #8fa9ae"> <img src="https://img.shields.io/badge/teal-%238bb0aa-8bb0aa?style=for-the-badge&labelColor=292e42" alt="teal #8bb0aa"></p>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">One JSON file; package it and commit the <code>.vsix</code>.</p>

```sh
npm run package      # release/crimson-theme-<version>.vsix (commit it)
code --install-extension release/crimson-theme-*.vsix
```

```
themes/crimson-color-theme.json   the whole theme: workbench, syntax, terminal
release/                          the packaged theme (committed)
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Crimson for VS Code</h3>
<p align="center"><a href="#crimson-for-vs-code">Back to top</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">Changelog</a> &nbsp;·&nbsp; <a href="https://github.com/sami999khan999/dotfiles">The desktop it matches</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a> &nbsp;·&nbsp; <a href="LICENSE">MIT licence</a></sub></p>
