機能訓練実務ノート - クラウド同期開発版

このフォルダはHTTPS対応の静的ホスティングへ配置するための試験用パッケージです。
index.htmlだけでなく、manifest.webmanifest、sw.js、iconsフォルダも同じ階層構成のまま配置してください。

注意事項
- このパッケージはまだ本番運用版ではありません。Supabaseへの実接続・認証・画像転送・複数端末同期は未検証です。
- 最初のクラウド同期前にはJSONバックアップを保持してください。
- 実名・患者情報・医療情報は接続試験に使用しないでください。
- SupabaseにはProject URLとPublishable keyのみをアプリ内で設定します。Secret key、service_roleキー、DBパスワードは入力しないでください。
- 公開後、Supabase AuthのRedirect URLsに実際のHTTPSアプリURLを登録する必要があります。URLが決まるまでは設定を変更しないでください。
- Service Workerのキャッシュを更新するときは、sw.js内CACHE_NAMEの末尾バージョンを上げてください。
- ローカルHTMLを直接開くfile://ではPWA機能・認証リダイレクトは利用できません。HTTPS配信が必要です。
