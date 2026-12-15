# Ateliers AI Model Context Protocol (MCP) Core Library

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![.NET](https://img.shields.io/badge/.NET-10.0-purple.svg)](https://dotnet.microsoft.com/)

C#で[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)実装を構築するためのコアライブラリです。

## インストール

このパッケージは Ateliers の R2 NuGet フィードで公開しています。利用環境で `FEED_PUBLIC_BASE_URI` を設定し、このリポジトリの `NuGet.Config` と同じフィード設定を使用してください。

```bash
dotnet add package Ateliers.Ai.Mcp.Core --version 0.3.1-alpha.2
```

## 機能

- .NET 10.0 サポート
- `IAteliersMcpInfo` によるインターフェース駆動設計
- アセンブリメタデータの自動化
- 依存性注入に対応

## Ateliers AI MCP エコシステム

- **Core** (このパッケージ) - 基本インターフェースとユーティリティ
- **Services** - サービス層の抽象化
- **Tools** - MCP ツール実装
- **Servers** - MCP サーバー実装

## ドキュメント

完全なドキュメント、使用例、ガイドについては **[ateliers.dev](https://ateliers.dev)** をご覧ください。

## ステータス

⚠️ **開発版 (v0.x.x)** - API は変更される可能性があります。安定版 v1.0.0 は近日リリース予定です。

## ライセンス

MIT License - 詳細は [LICENSE](LICENSE) ファイルをご覧ください。

---

**[ateliers.dev](https://ateliers.dev)** | **[GitHub](https://github.com/Ateliers-Dev/ateliers-ai-mcp-core)** | **[NuGet](https://www.nuget.org/packages/Ateliers.Ai.Mcp.Core/)**
