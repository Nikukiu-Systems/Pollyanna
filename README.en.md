[日本語](README.md) | [English](README.en.md)

# Pollyanna (ポリアンナ) — Simple Like-button System

Pollyanna is a lightweight, self-hosted Like button system for websites.<br>
It provides button appearance settings, Like recording and aggregation, an administrative dashboard, and a web installer.

## Contents

- [Download](#download)
- [Screenshots](#screenshots)
- [Main features](#main-features)
- [Requirements and installation](#requirements-and-installation)
- [Official site, demos, and user guide](#official-site-demos-and-user-guide)
- [Background](#background)
- [License](#license)
- [Developer](#developer)

## Download

**Pollyanna Ver.1.0.0**

[Download Pollyanna.zip](https://github.com/Nikukiu-Systems/Pollyanna/releases/latest/download/Pollyanna.zip)

For previous versions and release information, visit [GitHub Releases](https://github.com/Nikukiu-Systems/Pollyanna/releases).

Extract the ZIP and follow the [Japanese installation guide](Simple_Like_Button/README.md) or [English installation guide](Simple_Like_Button/README.en.md).

> The distribution ZIP is for new installations only. Do not use it to overwrite an existing installation or rerun the installer.

## Screenshots

The numbers shown in these examples are test data.

### Display preview in the admin dashboard

Check the background and the button's appearance before and after a Like.<br>
This is an administrative preview, not a button embedded on a live website.

<a href="docs/images/button-preview.png"><img src="docs/images/button-preview.png" alt="Button display preview in the admin dashboard" width="500"></a>

### Dashboard

View total Likes, aggregated and unaggregated counts, and daily, monthly, and hourly statistics.

<a href="docs/images/dashboard.png"><img src="docs/images/dashboard.png" alt="Dashboard showing total Likes and statistics" width="500"></a>

<details>
<summary>Show the public display settings</summary>

Configure the button's symbol and colors, success message, 24-hour Like limit, count display, and refresh interval.<br>
Japanese and English are supported.

<a href="docs/images/display-settings.png"><img src="docs/images/display-settings.png" alt="Public display settings" width="500"></a>

</details>

## Main features

- A Like button embedded in HTML, with Japanese and English display and configurable symbols, colors, and success messages.
- A rolling 24-hour limit per anonymous browser and identifier: 1–5 Likes, default 3.
- Daily, monthly, yearly, and hourly aggregation in the administrative dashboard.
- A password-protected dashboard for display settings, abnormal access detection, and temporary blocking.
- A web installer. Changing the time zone saves aggregated data to CSV and resets the aggregates.

## Requirements and installation

**Official requirements**

- PHP 8.3 or later with PDO MySQL, JSON, and sessions.
- MySQL or MariaDB with InnoDB.
- HTTPS for the production administrative dashboard.
- Check write permissions for settings and archives, administrative session storage, and denial of web access to `config/` and `log/`.

**PHP 8.2 and earlier are not officially supported.** Installer acceptance and recorded test coverage are separate from official support. Use PHP with the necessary security updates applied.

For installation, embedding, operating conditions, and limitations, see the application guides:

- [日本語：機能・必要環境・設置手順](Simple_Like_Button/README.md)
- [English: features, requirements, and installation](Simple_Like_Button/README.en.md)

See also the [current specification](Simple_Like_Button/docs/Specification.md) and [installation, operations, and recovery guide](Simple_Like_Button/docs/Installation.md).

## Official site, demos, and user guide

| Page | Description |
| --- | --- |
| [Application information and Like button demo](https://nsys.studiol.co.uk/software/pollyanna/pollyanna.html) | Learn about the application and try the Like button demo. |
| [Admin dashboard demo](https://nsys.studiol.co.uk/software/pollyanna/pollyanna_demo.html) | Try the administrative dashboard. |
| [User guide](https://nsys.studiol.co.uk/software/pollyanna/pollyanna_help.html) | Find installation, configuration, and button setup instructions. |

## Background

Pollyanna was created as an alternative to the web applause system used on the developer's own site.

- The familiar Like button format lets visitors respond easily.
- Comments were removed so the system can focus on reactions.<br>Validating submissions and dealing with spam is ~~too much trouble~~... ahem, necessary work.
- Reaction timing can be reviewed in the dashboard.<br>It may help when planning site updates, social media posts, and other content.

## License

GPL-3.0-only (GNU General Public License version 3 only).<br>
See the full [LICENSE](Simple_Like_Button/LICENSE).

Copyright (C) 2026 Nikukiu-SYSTEMs

## Developer

[Nikukiu-SYSTEMs / にくきぅSYSTEMs](https://nsys.studiol.co.uk/)
