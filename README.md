> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_hint_plan` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_hint_plan/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_hint_plan — Windows x64

[日本語](README_ja.md) | English

This repository distributes **unofficial Windows x64 binaries** of [pg_hint_plan](https://github.com/ossc-db/pg_hint_plan). provides optimizer hints for PostgreSQL execution plans.

## Download

The maintained Windows build matrix covers PostgreSQL **15–19**. Check the [pgextwin catalog](https://pgextwin.github.io/website/en/) for published packages and select the ZIP for your PostgreSQL major.

PostgreSQL 14 community support ended on November 12, 2026. PostgreSQL 14 packages are available in the [archived Releases](https://github.com/pgextwin/pg_hint_plan/releases).

## Installation

1. Back up your environment and review the [upstream setup guide](https://github.com/ossc-db/pg_hint_plan).
2. Stop PostgreSQL before replacing files. Copy the files in the matching ZIP's lib/ and share/extension/ directories to your PostgreSQL installation, where present.
3. Upstream versions differ by PostgreSQL major. Configure loading of pg_hint_plan according to upstream instructions for the features you use; session and shared preload choices, and whether CREATE EXTENSION is needed, depend on the usage.
4. Start or restart PostgreSQL after applying the configuration. Confirm operation in a test environment.

Use SHA256SUMS.txt attached to the Release to verify your downloaded ZIP. Other available materials may include SPDX SBOMs, vulnerability reports, and signed attestations.

## License

The upstream project documents audit/SQL behavior, settings, and limitations. This is an independent Windows package, not an official upstream distribution. See the included license notices.
