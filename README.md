# Claude Code

![](https://img.shields.io/badge/Node.js-18%2B-brightgreen?style=flat-square) [![npm]](https://www.npmjs.com/package/@anthropic-ai/claude-code)

[npm]: https://img.shields.io/npm/v/@anthropic-ai/claude-code.svg?style=flat-square

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows -- all through natural language commands. Use it in your terminal, IDE, or tag @claude on Github.

**Learn more in the [official documentation](https://code.claude.com/docs/en/overview)**.

<img src="./demo.gif" />

## Get started
> [!NOTE]
> Installation via npm is deprecated. Use one of the recommended methods below.

For more installation options, uninstall steps, and troubleshooting, see the [setup documentation](https://code.claude.com/docs/en/setup).

1. Install Claude Code:

    **MacOS/Linux (Recommended):**
    ```bash
    curl -fsSL https://claude.ai/install.sh | bash
    ```

    **Homebrew (MacOS/Linux):**
    ```bash
    brew install --cask claude-code
    ```

    **Windows (Recommended):**
    ```powershell
    irm https://claude.ai/install.ps1 | iex
    ```

    **WinGet (Windows):**
    ```powershell
    winget install Anthropic.ClaudeCode
    ```

    **NPM (Deprecated):**
    ```bash
    npm install -g @anthropic-ai/claude-code
    ```

2. Navigate to your project directory and run `claude`.

## Plugins

This repository includes several Claude Code plugins that extend functionality with custom commands and agents. See the [plugins directory](./plugins/README.md) for detailed documentation on available plugins.

## Reporting Bugs

We welcome your feedback. Use the `/bug` command to report issues directly within Claude Code, or file a [GitHub issue](https://github.com/anthropics/claude-code/issues).

## Connect on Discord

Join the [Claude Developers Discord](https://anthropic.com/discord) to connect with other developers using Claude Code. Get help, share feedback, and discuss your projects with the community.

## Data collection, usage, and retention

When you use Claude Code, we collect feedback, which includes usage data (such as code acceptance or rejections), associated conversation data, and user feedback submitted via the `/bug` command.

### How we use your data

See our [data usage policies](https://code.claude.com/docs/en/data-usage).

### Privacy safeguards

We have implemented several safeguards to protect your data, including limited retention periods for sensitive information, restricted access to user session data, and clear policies against using feedback for model training.

For full details, please review our [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms) and [Privacy Policy](https://www.anthropic.com/legal/privacy).

## 📊 Kod İstatistikleri

<!-- ceran-loc:start -->
> Kaynak: `ceran-loc v1.3.0` · git (.gitignore uygulandı) · 2026-08-23
> Hariç: ceran-loc

| Dosya | Kod | Yorum | Boş | Toplam |
|---:|---:|---:|---:|---:|
| 190 | **27.318** | 904 | 7.920 | 36.142 |

| Uzantı | Kod | Yorum | Boş | Dosya | Pay |
|---|---:|---:|---:|---:|---:|
| `.md` | 22.598 | 297 | 7.100 | 101 | %82 |
| `.sh` | 1.426 | 245 | 293 | 18 | %5 |
| `.yml` | 1.069 | 9 | 138 | 17 | %3 |
| `.py` | 732 | 298 | 200 | 12 | %2 |
| `.ts` | 593 | 24 | 132 | 5 | %2 |
| `.json` | 555 | 0 | 2 | 27 | %2 |
| `.ps1` | 140 | 13 | 27 | 2 | %0 |
| `dockerfile` | 61 | 12 | 18 | 1 | %0 |
| `.mobileconfig` | 56 | 0 | 0 | 1 | %0 |
| `.admx` | 28 | 0 | 0 | 1 | %0 |
| _diğer (4)_ | 60 | 6 | 10 | 5 | %0 |
<!-- ceran-loc:end -->
